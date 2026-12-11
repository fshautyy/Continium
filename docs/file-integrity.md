# File integrity and recovery

Continium distinguishes complete byte coverage, durable local data and trusted checksum verification.

| Status | Meaning |
| --- | --- |
| Hash calculated | A local fingerprint exists; it has not necessarily been compared with a trusted expected hash. |
| Checksum verified | A trusted expected checksum matched the final file. |
| Verification failed | The expected checksum did not match. Do not treat the file as verified. |

A server can change content without changing its URL, size or validator. Without a trusted expected checksum, such silent changes cannot always be detected. Disk or hardware failures can also defeat recovery guarantees. Do not use the application as a substitute for backups or malware scanning.

For an important file, obtain its SHA-256 independently from the original publisher and compare the final file. If verification fails, do not execute or use the file; re-download from a trusted source. Weak or absent validators may require a fresh download rather than an unsafe resume.
