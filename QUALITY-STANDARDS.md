# Build Quality Standards

## Required baseline
- Clear README with purpose, supported platforms, install/use instructions, limitations, and license.
- Reproducible build or setup path.
- Tests appropriate to the project's risk and purpose.
- Dependency and configuration documentation.
- No committed secrets or personal data.
- Versioned releases with change notes when releases are offered.
- Maintainer contact and responsible vulnerability-reporting route.

## CI policy
Use Linux and Windows runners for supported automated checks. Do not add macOS runners unless the owner explicitly changes this policy. A green workflow is evidence only of the checks it actually ran; it is not a security audit or proof of correctness.

## Quality claims
Do not claim production-ready, secure, audited, enterprise-grade, or fully tested without a defined standard and evidence. Document unsupported platforms and known failures.
