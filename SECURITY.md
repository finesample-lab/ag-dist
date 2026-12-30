# Security and data handling

## Report a concern privately

Email [bot@finesample.com](mailto:bot@finesample.com) with the release, platform, affected operation and a minimal reproduction using fictional data. Exclude keys, real customer identifiers and raw session records. Keep security details out of public issues and pull requests.

## Protect your deployment

- Verify the [archive checksum](SHA256SUMS) before loading the image. The checksum detects a changed download. It is not an independent publisher signature.
- Use the [local setup](INSTALL.md) on an isolated machine. Keep the HTTP endpoint on loopback. For a networked pilot, restrict access to authorized backends and use TLS.
- Keep credentials in a secret manager. Never put an administrator, scoring or operations key in a browser or mobile application.
- Use opaque identifiers and the smallest useful event payload. Keep passwords, verification codes, card numbers and free-text customer records out of events and notes.
- Treat device hints and client observations as untrusted. The backend owns identity, action, resource, permissions and ordering. A familiar pattern alone cannot establish identity.
- Keep recommendations, reviewer records and administrator operations behind your backend. Decision responses omit raw measurements, model details and policy names. Protect the database separately because it retains evidence for learning and review. Return only the customer-facing next step and any required SDK handoff.
- Restrict access to database volumes, backups and review records. Define retention and deletion responsibilities before sending real traffic. Stopping the containers retains the data.
- Keep existing controls in charge during shadow mode. A timeout or missing observation provides no positive assurance.

For deployment planning or a data-handling review, contact [hello@finesample.com](mailto:hello@finesample.com).
