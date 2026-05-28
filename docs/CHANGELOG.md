# T-Sync Changelog

All notable changes to the T-Sync schema are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased]

---

## [1.0.0] — Initial release

### Added

**`t_sync.proto`**
- `BackupMetadata.versions` — map of all backup versions keyed by snowflake_id (decimal string)
- `BackupMetadata.files` — content-addressable file records keyed by compound file key (`<crc32_hex>_<uncompressed_size>`)
- `BackupMetadata.public_keys` — VM long-lived public keys keyed by key_id
- `BackupMetadata.schema_version` — always `1` for v1 messages
- `BackupMetadata.store_label` — optional human-readable store name
- `BackupMetadata.last_updated` — timestamp of last metadata write

**`metadata.proto`**
- `VersionKind` enum: `VERSION_KIND_UNSPECIFIED (0)`, `VERSION_KIND_FULL (1)`, `VERSION_KIND_DELTA (2)`
- `Version.snowflake_id` — fixed64 unique version identifier
- `Version.backup_timestamp` — wall-clock time of snapshot
- `Version.kind` — VERSION_KIND_FULL or VERSION_KIND_DELTA
- `Version.path_to_file_key` — complete path→file_key map (VERSION_KIND_FULL only)
- `Version.parent_id` — parent snowflake_id (VERSION_KIND_DELTA only)
- `Version.delta_changes` — added/modified files (VERSION_KIND_DELTA only)
- `Version.delta_deleted` — deleted file paths (VERSION_KIND_DELTA only)
- `Version.label` — optional human-readable version label
- `FileRecord.ephemeral_public_key` — ephemeral public key used to encrypt ZIP password
- `FileRecord.encrypted_zip_password` — encrypted ZIP password
- `FileRecord.key_id` — reference to BackupMetadata.public_keys
- `FileRecord.crc32` — fixed32 content CRC32 checksum
- `FileRecord.compressed_size` — int64, bytes after compression
- `FileRecord.uncompressed_size` — int64, bytes before compression
- `FileRecord.last_modified` — source file modification time

---

<!-- versions below this line are future -->
<!-- [1.1.0] ... -->
<!-- [2.0.0] ... -->
