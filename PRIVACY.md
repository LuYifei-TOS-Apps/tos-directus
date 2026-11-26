# Directus on TOS privacy policy

The NAS administrator operates this installation and controls its users, collection access, data retention, logs, and backups.

## Local data

Directus stores user profiles, password hashes, access policies, content schemas, records, and file metadata in SQLite in the database volume. User files are kept in the uploads volume, and installed extensions are kept in their own volume. The initial administrator password and instance token-signing key are generated at startup and kept in permission-restricted files in the database volume. Container logs can record client IP addresses, request paths, time and errors.

## External services

The upstream Core tier sends project usage statistics to `https://telemetry.directus.com` after startup and every six hours. The reports include the project identifier, configured public URL, version, database vendor and sizes, aggregate counts and enabled-feature flags. A paid license with the necessary entitlement supports opting out. The package sets the documented `PROJECT_OWNER_ENABLED=false` option for the separate owner registration. License activation, SMTP, webhooks, flows, external storage, or marketplace activity configured by an administrator can contact the relevant services and share data according to that configuration. TOS installation and updates can contact the TOS platform, GitHub Releases, and Docker Hub for packages and images.

[Directus telemetry details](https://directus.com/docs/licensing/telemetry) · [Directus privacy policy](https://directus.com/privacy)

## Retention, data requests, and security

Use the Studio or API to manage the instance's records and users. The NAS administrator handles access, correction, deletion requests, and retention of database volumes, logs and backups. Protect backups, change the bootstrap administrator password and use TLS when accessing the service remotely. Before uninstalling, review the TOS data removal options and separately handle any retained copies.

For package issues, use the repository's issue tracker and omit private data, tokens and unredacted logs.
