# T-Sync Specification — v1

## 1. Overview

A T-Sync backup store consists of two parts:

1. **A metadata file** (`.tsync`) — a single protobuf-serialized `BackupMetadata`
   message describing all versions, all unique file blobs, and encryption keys.

2. **File-part objects** — one encrypted binary object per unique compound file key,
   stored in any object store (S3, GCS, local disk, etc.). Each object contains:
   ```
   [ Local File Header (LFH) | compressed+encrypted content | Data Descriptor ]
   ```
   The LFH and Data Descriptor are **not** encrypted. Only the content is.

A conforming implementation can reconstruct any versioned ZIP archive from just
these two inputs plus the private key corresponding to the stored public key.

---

## 2. Content identity and compound key

T-Sync uses a compound file key derived from the **CRC32** and the **uncompressed size** of the raw (pre-compression, pre-encryption) file content as the primary content identifier.

- Compound key format: `<crc32_hex>_<uncompressed_size>` (e.g. `"1a2b3c4d_12345"`).
  - `<crc32_hex>`: 8-character lowercase hexadecimal representation of the 32-bit CRC32 checksum, zero-padded if necessary.
  - `<uncompressed_size>`: Decimal representation of the uncompressed file size in bytes.
- Encoding in proto map keys: String representation of the compound key (e.g. `"1a2b3c4d_12345"`).
- Encoding in `FileRecord.crc32`: `fixed32` binary (representing the raw CRC32 value).
- The CRC32 checksum covers **file content only** — not filename, timestamps, or any metadata.
- CRC32 is already computed and stored in every standard ZIP file header/descriptor, removing the need for a separate custom hashing pass. Combining CRC32 with the uncompressed size practically eliminates the risk of collisions.

---

## 3. Version resolution

Every `Version` resolves to a complete `path → file_key` map.

### FULL version
`path_to_file_key` is the complete map. No further resolution needed.

### DELTA version
Resolved in a single hop against its parent (which must be FULL):

```
resolved_map = copy(parent.path_to_file_key)
for path, file_key in version.delta_changes:
    resolved_map[path] = file_key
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

Each unique file blob is compressed and then encrypted using ZipCrypto. The ZipCrypto password (which acts as the symmetric key) is itself encrypted using **NaCl Box** (Curve25519 ECDH + XSalsa20-Poly1305).

```
plaintext content
    → compress (deflate or stored)
    → encrypt with ZipCrypto using password
    → store as file-part object

ZipCrypto password
    → encrypt with NaCl Box (ephemeral Curve25519 keypair + VM public key)
    → store as FileRecord.encrypted_zip_password
```

Decryption is derived via ECDH using the VM's private key and the stored `FileRecord.ephemeral_public_key`.

The VM public key is stored in `BackupMetadata.public_keys`, keyed by `key_id`.
The `FileRecord` references this key via `key_id`.

**Key rotation**: To rotate keys, decrypt each affected `encrypted_zip_password` with the old private key, re-encrypt with the new public key (using a fresh ephemeral keypair), update `FileRecord.encrypted_zip_password`, `FileRecord.ephemeral_public_key`, and `FileRecord.key_id`, and add the new public key to `BackupMetadata.public_keys`. The file-part objects themselves do not change.

---

## 5. ZIP reconstruction

To reconstruct a ZIP for version V:

1. Resolve V to a complete `path → file_key` map (see §3).
2. For each `(path, file_key)` pair:
   a. Look up `FileRecord` in `BackupMetadata.files[file_key]`.
   b. Decrypt `FileRecord.encrypted_zip_password` using the private key for `FileRecord.key_id` and the `FileRecord.ephemeral_public_key`.
   c. Fetch the file-part object for `file_key` from the object store.
   d. Decrypt and decompress the content using the decrypted ZIP password.
   e. The LFH and Data Descriptor in the file-part object are already well-formed
      ZIP structures. Use them directly.
3. Build the ZIP Central Directory:
   - For each file, write a Central Directory Header using:
     - File path from the resolved map key
     - `compressed_size`, `uncompressed_size` from `FileRecord` (or Data Descriptor)
     - `last_modified` from `FileRecord` → convert to DOS time/date
     - CRC-32 from `FileRecord.crc32` (or the Data Descriptor in the file-part object)
     - `relative_offset_of_local_header` → computed from sequential byte offsets
       as file-part objects are written
4. Write End of Central Directory record.

---

## 6. GC — removing a version

To delete version V:

1. If any version D has `D.parent_id == V.snowflake_id` (i.e. D is a DELTA
   against V):
   - Resolve D to its complete map (§3).
   - Overwrite D as a FULL version: set `D.kind = VERSION_KIND_FULL`, `D.path_to_file_key =
     resolved_map`, clear `parent_id`, `delta_changes`, `delta_deleted`.
2. Remove V from `BackupMetadata.versions`.
3. GC orphaned `FileRecord`s:
   ```
   live_keys = union of all values across all path_to_file_key maps
   for file_key in BackupMetadata.files:
       if file_key not in live_keys:
           delete BackupMetadata.files[file_key]
           delete file-part object from object store
   ```

---

## 7. File-part object naming

File-part objects in the object store should be named by their compound file key:

```
<store_root>/<key[0:2]>/<key>
```

For example, if the key is `1a2b3c4d_12345`, the sharded path would be `<store_root>/1a/1a2b3c4d_12345`.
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
- Correctly identify files using the compound file key (`<crc32_hex>_<uncompressed_size>`)

Test vectors are in `conformance/testdata/`. See that directory's README for
the format.
