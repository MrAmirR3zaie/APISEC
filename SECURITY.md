# Security Policy

## Reporting a Vulnerability

Please do not publish sensitive repository or deployment vulnerabilities in a public issue.

Report privately through GitHub Security Advisories for this repository when available. Include:

- affected file or configuration
- impact and prerequisites
- reproduction steps limited to a local or authorized environment
- proposed remediation, if known
- whether credentials or real customer data are involved

Do not submit production secrets, private keys, tokens, certificates, or sensitive logs.

## Scope

This repository contains educational deployment documentation and example code. It does not operate a public service. A valid report should identify an actionable documentation, configuration, or example-code flaw.

Examples for PKI, mTLS, OAuth/JWT, Docker, Caddy, FastAPI, replay, or MitM testing must not be used against third-party systems without explicit authorization.

## Safe Documentation Expectations

- Certificate examples must use placeholders or isolated lab identities
- Secrets must not be embedded in source or logs
- Testing claims must include prerequisites and limitations
- Security recommendations must not present unverified revocation or fallback behavior as guaranteed
