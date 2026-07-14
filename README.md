# Town Crier development fixtures

This public repository distributes versioned, sanitized fixture archives used by Town Crier local development environments, coding agents, and Amp orbs. The fixture data contains public West Orange meeting materials plus clearly identified generated summaries. Generated summaries are non-official development material.

The application repository pins an exact release URL, storage schema, byte size, and SHA-256 checksum in `fixtures/fast-e2e.lock.json`. Consumers must verify that checksum before extraction.

## Publication policy

- Publish a new versioned release instead of replacing an existing asset.
- Run the application repository’s `task fixture:audit` gate before upload.
- Exclude resident accounts, credentials, auth secrets, tokens, OAuth clients, subscriptions, operational job history, environment files, database sidecars, and recordings.
- Include the sanitized manifest beside every fixture archive.
- Treat these archives as development fixtures, never production backups.
