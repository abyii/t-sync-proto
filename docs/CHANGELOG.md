# T-Sync Changelog

All notable changes to the T-Sync schema are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased]

---

## [1.0.0] — Initial release

### Added

**`t-sync.proto`**
- `BackupMetadata.versions` — map of all backup versions keyed by snowflake_id (decimal string)
- `BackupMetadata.files` — content-addressable file records keyed by xxh3-64 hex hash
- `BackupMetadata.public_keys` — asymmetric public keys keyed by key_id (DER-encoded SPKI)
- `BackupMetadata.schema_version` — always `1` for v1 messages
- `BackupMetadata.store_label` — optional human-readable store name
- `BackupMetadata.last_updated` — timestamp of last metadata write

**`metadata.proto`**
- `VersionKind` enum: `VERSION_KIND_UNSPECIFIED (0)`, `FULL (1)`, `DELTA (2)`
- `Version.snowflake_id` — fixed64 unique version identifier
- `Version.backup_timestamp` — wall-clock time of snapshot
- `Version.kind` — FULL or DELTA
- `Version.path_to_hash` — complete path→hash map (FULL only)
- `Version.parent_id` — parent snowflake_id (DELTA only)
- `Version.delta_changes` — added/modified files (DELTA only)
- `Version.delta_deleted` — deleted file paths (DELTA only)
- `Version.label` — optional human-readable version label
- `FileRecord.key_id` — reference to BackupMetadata.public_keys
- `FileRecord.encrypted_dek` — asymmetrically-encrypted Data Encryption Key
- `FileRecord.xxh3_64` — fixed64 content hash
- `FileRecord.compressed_size` — int64, bytes after compression
- `FileRecord.uncompressed_size` — int64, bytes before compression
- `FileRecord.last_modified` — source file modification time

---

<!-- versions below this line are future -->
<!-- [1.1.0] ... -->
<!-- [2.0.0] ... -->
