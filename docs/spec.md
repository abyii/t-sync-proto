# T-Sync Specification — v1

## 1. Overview

A T-Sync backup store consists of two parts:

1. **A metadata file** (`.tsync`) — a single protobuf-serialized `BackupMetadata`
   message describing all versions, all unique file blobs, and encryption keys.

2. **File-part objects** — one encrypted binary object per unique content hash,
   stored in any object store (S3, GCS, local disk, etc.). Each object contains:
   ```
   [ Local File Header (LFH) | compressed+encrypted content | Data Descriptor ]
   ```
   The LFH and Data Descriptor are **not** encrypted. Only the content is.

A conforming implementation can reconstruct any versioned ZIP archive from just
these two inputs plus the private key corresponding to the stored public key.

---

## 2. Content hashing

The **xxh3-64** hash of the raw (pre-compression, pre-encryption) file content
is the primary content identifier throughout T-Sync.

- Encoding in proto map keys: 16-character lowercase hex string (e.g. `"3d2cf48ab17e4c1a"`)
- Encoding in `FileRecord.xxh3_64`: `fixed64` (same bits, binary)
- The hash covers **file content only** — not filename, timestamps, or any metadata
- This is analogous to CRC-32 in the ZIP Central Directory, with stronger
  collision resistance

---

## 3. Version resolution

Every `Version` resolves to a complete `path → hash` map.

### FULL version
`path_to_hash` is the complete map. No further resolution needed.

### DELTA version
Resolved in a single hop against its parent (which must be FULL):

```
resolved_map = copy(parent.path_to_hash)
for path, hash in version.delta_changes:
    resolved_map[path] = hash
for path in version.delta_deleted:
    delete resolved_map[path]
```

**Invariant**: a DELTA's `parent_id` must reference a FULL version. Delta chains
(DELTA → DELTA → FULL) are forbidden. Readers must reject them.

### Writer heuristic — when to emit FULL vs DELTA

```
delta_cost    = len(delta_changes) + len(delta_deleted)
full_cost     = len(surviving files)  # = parent_size - deletions + additions

emit DELTA if delta_cost < full_cost, else emit FULL
```

This naturally handles the mass-deletion case: if 600 of 1000 files are deleted,
`full_cost = 400` and `delta_cost = 600`, so the writer emits a FULL with 400
entries instead of 600 tombstones.

---

## 4. Encryption model

Each unique file blob is encrypted with a symmetric **Data Encryption Key (DEK)**.
The DEK is then wrapped (encrypted) with an asymmetric public key.

```
plaintext content
    → compress (deflate or stored)
    → encrypt with DEK (symmetric)
    → store as file-part object

DEK
    → encrypt with public_key (asymmetric)
    → store as FileRecord.encrypted_dek
```

The public key is stored in `BackupMetadata.public_keys`, keyed by `key_id`.
The `FileRecord` references only the `key_id`, not the key bytes directly.

**Key rotation**: to rotate keys, decrypt each affected DEK with the old private
key, re-encrypt with the new public key, update `FileRecord.encrypted_dek` and
`FileRecord.key_id`, and add the new public key to `BackupMetadata.public_keys`.
The file-part objects themselves do not change.

The specific asymmetric algorithm (RSA-OAEP, ECIES, X25519+AES-GCM wrap, etc.)
is an implementation choice not encoded in v1. A future `key_algorithm` enum
field may be added in a minor version.

---

## 5. ZIP reconstruction

To reconstruct a ZIP for version V:

1. Resolve V to a complete `path → hash` map (see §3).
2. For each `(path, hash)` pair:
   a. Look up `FileRecord` in `BackupMetadata.files[hash]`.
   b. Decrypt `FileRecord.encrypted_dek` using the private key for `FileRecord.key_id`.
   c. Fetch the file-part object for `hash` from the object store.
   d. Decrypt and decompress the content.
   e. The LFH and Data Descriptor in the file-part object are already well-formed
      ZIP structures. Use them directly.
3. Build the ZIP Central Directory:
   - For each file, write a Central Directory Header using:
     - File path from the resolved map key
     - `compressed_size`, `uncompressed_size` from `FileRecord` (or Data Descriptor)
     - `last_modified` from `FileRecord` → convert to DOS time/date
     - CRC-32 from the Data Descriptor in the file-part object
     - xxh3-64 from `FileRecord.xxh3_64` → embed in CD extra field (tag TBD)
     - `relative_offset_of_local_header` → computed from sequential byte offsets
       as file-part objects are written
4. Write End of Central Directory record.

---

## 6. GC — removing a version

To delete version V:

1. If any version D has `D.parent_id == V.snowflake_id` (i.e. D is a DELTA
   against V):
   - Resolve D to its complete map (§3).
   - Overwrite D as a FULL version: set `D.kind = VERSION_KIND_FULL`, `D.path_to_hash =
     resolved_map`, clear `parent_id`, `delta_changes`, `delta_deleted`.
2. Remove V from `BackupMetadata.versions`.
3. GC orphaned `FileRecord`s:
   ```
   live_hashes = union of all values across all path_to_hash maps
   for hash in BackupMetadata.files:
       if hash not in live_hashes:
           delete BackupMetadata.files[hash]
           delete file-part object from object store
   ```

---

## 7. File-part object naming

File-part objects in the object store should be named by their content hash:

```
<store_root>/<hash[0:2]>/<hash>
```

The two-character prefix sharding avoids filesystem/object-store hot spots when
there are many files (same convention as Git's object store).

---

## 8. Conformance

A conforming implementation must:

- Reject any `BackupMetadata` with `schema_version != 1`
- Reject any `Version` with `kind == VERSION_KIND_UNSPECIFIED`
- Reject any DELTA version whose parent is not VERSION_KIND_FULL (no chains)
- Correctly implement the DELTA resolution algorithm in §3
- Correctly derive DOS time/date from `FileRecord.last_modified` for CD entries
- Embed the xxh3-64 hash in the ZIP Central Directory extra field

Test vectors are in `conformance/testdata/`. See that directory's README for
the format.
