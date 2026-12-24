# Changelog

Crab S3 follows [semantic versioning](https://semver.org). Before 1.0, a minor version may break what an application writes; the entry says what to change.

## 0.2.4 — 2026-12-25

- **Folders are not listed as files:** `files()` leaves out the empty objects whose key ends with `/`, which S3's console and other tools make for a folder. They came as files with a path that every other method refuses.
- **Moving a file onto itself does nothing**, as on a local disk, and throws `FileNotFound` when there is none. S3 refuses such a copy, so it used to fail.

## 0.2.3 — 2026-12-24

- **A request that S3 never answers is given up sooner:** a write, a look at a file and a delete get 10 seconds, and one more for each megabyte sent, for their first two tries, and the whole `timeout` after that. R2 leaves a request without an answer now and then, and a small file used to wait the whole minute and then fail. Reads, listings and copies, whose time cannot be known, are given the whole `timeout` as before. A `S3Disk` made by hand takes it as its last argument, and no longer from its client.

## 0.2.2 — 2026-12-24

- **A failure that passes is tried again:** what S3 answers with 408, 429, 500, 502, 503 or 504, or does not answer at all, is tried up to three more times within a minute, as Amazon's own library does. S3 and R2 answer a request now and then with "internal error, please try again"; it used to fail the write or the read. While it waits the worker serves others.

## 0.2.1 — 2026-12-22

- **An upload URL can name the file's SHA-256:** `temporaryUploadUrl($path, $expires, sha256: $hash)` signs `x-amz-checksum-sha256`, so the service refuses any other bytes.
- **Files can carry a `Cache-Control`:** the disk's `cache_control` setting, such as `max-age=604800`, is kept with each file it writes and sent to whoever downloads it.

## 0.2.0 — 2026-11-12

- Requires `crabphp/framework` ^0.7, for its 0.7.0 release.

## 0.1.1 — 2026-11-07

- **S3 responses are checked before a move removes its source:** namespaced or unconfirmed copy responses, malformed listings and invalid file metadata now become storage failures.
- **Endpoint paths are preserved:** an S3 service behind a reverse proxy may include a path in `endpoint`; schemes, hosts and default ports are normalized before signing.
- **Timeouts from environment variables work as numbers:** finite numeric strings are accepted, while zero, `NAN` and `INF` are refused.
- **The test dependency avoids a PHPUnit code-execution advisory:** development installs require PHPUnit 13.4.4 or newer.

## 0.1.0 — 2026-11-05

- **First release,** for `crabphp/framework` 0.6: s3 for the Crab framework: a disk on Amazon S3, Cloudflare R2, MinIO or any service that speaks S3's API, that waits without holding a worker.
