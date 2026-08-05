# Town Crier development fixtures

No Town Crier fixture is currently published. The prior fixture release was
withdrawn and must not be used as evidence of current-schema compatibility,
redistribution rights, privacy review, or publication approval.

Town Crier now creates project-authored synthetic development storage locally
without downloading a fixture. This repository remains available for a future
independently reviewed fixture publication.

## Requirements for any future publication

Before publishing a new fixture, the exact candidate must:

- use the Town Crier application's current storage schema;
- pass the current fail-closed fixture sanitizer and publication audit;
- receive an independent privacy review;
- include a provenance manifest and complete retained-file inventory; and
- receive exact-byte, size, and cryptographic-digest review for the archive,
  embedded manifest, external manifest, checksum sidecar, SQLite database, and
  every retained file.

Future fixtures must exclude resident accounts, credentials, auth secrets,
tokens, OAuth clients, subscriptions, operational job history, environment
files, database sidecars, and recordings. Publication requires a new versioned
release; prior withdrawn assets must not be restored or reused.
