# Privacy

This describes the intended privacy behavior of Continium. The final release must be checked against this policy before publication.

Continium is designed to run locally without a mandatory account, advertising, telemetry, analytics, or automatic diagnostic uploads. Download requests, resource probes, refresh requests and optional user-initiated update checks contact the relevant network services. Those services, including GitHub and browser extension stores, have their own privacy policies.

The application may store download history, settings, partial files, recovery metadata and local logs. Sensitive URLs and credentials requiring persistence are designed to use Windows DPAPI protection for the current user. Browser integration is optional; authorized session data is intended to be scoped to the relevant download and origin. Clipboard monitoring is off by default and should be opt-in.

Diagnostic reports are generated locally for review before sharing. Even redacted reports may contain identifying context: inspect them before uploading. Public issues are public records. Do not share tokens, cookies, personal paths or private files.

Application data may remain after deleting the executable. See [Getting started](docs/getting-started.md) for removal guidance. This policy does not cover third-party download destinations or websites.
