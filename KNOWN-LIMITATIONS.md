# Continium 1.0.0 — Known limitations

## Not supported in 1.0

| Capability | What happens instead |
|---|---|
| Digest, NTLM and Negotiate/Kerberos authentication | The download waits for sign-in; only Basic and Bearer are supported. |
| POST-only downloads (forms) | They stay in the browser; the extension does not take them over. |
| FTP / FTPS | `ftp://` links are rejected. |
| HTTP/3 (QUIC) | HTTP/1.1 is used (HTTP/2 optional). |
| Downloading one file from several mirrors at once | Mirrors are used one at a time for failover. |
| Subtitles in HLS/DASH downloads | Not downloaded or merged. |
| DRM-protected media (Widevine, PlayReady, FairPlay), HLS SAMPLE-AES, other key formats | Refused with a clear message. Continium does not bypass any protection. |
| Encrypted HLS segments addressed by byte range | Refused (fail closed) rather than guessed. |

## Platform and distribution

- Windows x64 only. Verified on Windows 11 (build 26200); Windows 10 22H2 is a supported target but was not verified for
  this release.
- `Continium.exe` is not code-signed; SmartScreen may warn on first run.
- The Firefox extension is unsigned in this release; regular Firefox loads it only temporarily (see INSTALL).
- FFmpeg is not included. Without it only single-track HLS streams can be saved (as `.ts`); see INSTALL.
- Browser integration must be re-enabled in Settings → Browser after moving the Continium folder.

## Behaviour worth knowing

- Cookies handed over by the browser are kept in memory only. After restarting Continium, a download that needed the
  browser's sign-in cookies may ask you to open the page again (Update address → Open page).
- On servers that send no ETag or Last-Modified, a change of content that keeps the same size cannot be detected; give an
  expected SHA-256 for important files and Continium will verify it before publishing.
- The maximum number of connections of a download is chosen when it is added and cannot be changed afterwards.
- After a restart, downloads that were waiting for disk space or for the network resume when the queue restarts them or
  when you press Resume.
- Media downloads report "structure validated", never "verified": there is no trusted checksum for a stream.
