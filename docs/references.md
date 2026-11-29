# References and Verification Notes

## Standards and Official Documentation

- [OWASP API Security Top 10 — 2023](https://owasp.org/API-Security/)
- [RFC 9114 — HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
- [RFC 9000 — QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000)
- [RFC 9001 — Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001)
- [RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [Caddy documentation](https://caddyserver.com/docs/)
- [Docker documentation](https://docs.docker.com/)
- [FastAPI documentation](https://fastapi.tiangolo.com/)
- [Python aioquic documentation](https://github.com/aiortc/aioquic)
- [MacPorts ports guide](https://ports.macports.org/)

## Source Attribution

The canonical [production deployment manual](production-deployment-manual.md) is the project's original technical source. It covers protocol foundations, PKI, Caddy, FastAPI, OAuth/JWT, replay controls, network segmentation, containers, testing, operations, and troubleshooting.

This repository does not falsely claim OWASP authorship or OWASP certification for the source manual. OWASP terminology is used where it describes source concepts.

## Verification Caveats

Standards, package behavior, Caddy modules, container tags, curl builds, and dependency compatibility change over time. Before release:

- verify current documentation for the exact deployed versions;
- test Caddy module compatibility and binary features;
- verify package/image provenance and digests;
- review dependency and vulnerability findings;
- revalidate firewall, DNS, PKI, revocation, and renewal behavior;
- document organization-specific deviations and residual risk.
