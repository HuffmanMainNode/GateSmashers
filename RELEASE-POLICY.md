# Release Policy

## Release requirements
- Confirm source commit and tag.
- Run documented tests on supported Linux and Windows environments.
- Review dependencies and generated artifacts.
- Provide version-specific asset names and checksums where practical.
- Include changes, known limitations, upgrade notes, and compatibility.
- Verify download URLs and assets after publication.

## Versioning
Use semantic versioning where the project exposes a stable public API; otherwise document the chosen version convention. Do not publish a release solely to create activity or inflate project metrics.

## Incident response
If an artifact is defective or compromised, publish a clear advisory, identify affected versions and hashes, provide a safe upgrade or withdrawal path, and preserve a record of the incident. Do not silently replace artifacts without documenting the change.
