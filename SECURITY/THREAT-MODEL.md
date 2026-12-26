# GateSmashers Threat Model

## Assets
- Movement and repository integrity.
- Participating project source, releases, and contributor accounts.
- Official community links and moderator accounts.
- Any future token configuration and custody wallets.
- Contributor privacy and vulnerability reports.

## Threats
- Fake repositories, maintainers, releases, and token contracts.
- Phishing, wallet-drainer links, fake support, and impersonation.
- Malicious dependencies, workflow changes, or release artifacts.
- Supply-chain compromise and typosquatted packages.
- Secret leakage and accidental exposure of vulnerability details.
- Confusion between movement membership and project ownership.

## Controls
- Verify repository ownership, tags, and release hashes.
- Use least-privilege access and review permission changes.
- Require documented licenses and provenance.
- Review workflows and dependencies before releases.
- Keep secrets out of Git; rotate exposed credentials immediately.
- Verify channels before listing as official.
- Use separate wallets and documented controls if any treasury is created.

## Limitations
This is a threat model, not a completed security audit. Each participating build needs its own security assessment appropriate to its risk.
