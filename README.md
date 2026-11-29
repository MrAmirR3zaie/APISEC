# APISEC

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Documentation](https://img.shields.io/badge/docs-GitHub%20Pages-0969da.svg)](docs/README.md)
[![Protocol](https://img.shields.io/badge/protocol-HTTP%2F3%20%7C%20QUIC-purple.svg)](docs/production-deployment-manual.md)
[![TLS](https://img.shields.io/badge/TLS-1.3-green.svg)](docs/architecture.md)
[![Authorization](https://img.shields.io/badge/auth-mTLS%20%2B%20OAuth2-orange.svg)](docs/production-deployment-manual.md)

**A professional knowledge repository for deploying and operating a MitM-resistant, HTTP/3 API with TLS 1.3, mutual TLS, private PKI, OAuth 2.0 authorization, network segmentation, and incident-ready operations.**

> **Canonical source:** [Production Deployment Manual](docs/production-deployment-manual.md)
>
> The repository follows the source document's Ubuntu Linux and Docker baseline. It does not replace organization-specific threat modeling, PKI policy, legal review, or release qualification.

## Project Overview

APISEC documents a high-assurance API deployment model in which:

- Caddy serves a dedicated API endpoint over **QUIC/HTTP/3 on UDP 443**
- TLS 1.3 and public certificate/hostname validation authenticate the gateway
- mTLS restricts public client identities
- Caddy performs a separately authenticated TLS/mTLS hop to a private FastAPI backend
- FastAPI independently validates OAuth 2.0 access-token issuer, audience, expiry, and scopes
- Application authorization is enforced on operations and protected objects
- Public TCP 443 and HTTP listeners are excluded in the strict baseline

The full manual also covers PKI hierarchy and issuance, Caddy and container configuration, replay and downgrade resistance, firewalling, DNS and certificate validation, authorized testing, monitoring, incident response, troubleshooting, and deployment approval.

## Documentation Objectives

- Preserve the complete source knowledge without silently changing technical meaning
- Separate source material from verified explanatory additions
- Provide repeatable architecture, testing, and operational procedures
- Use OWASP API Security terminology where the source content applies
- Make security assumptions and residual risks explicit
- Keep unsafe or production-impacting operations outside unowned systems

## What You Will Learn

- How HTTP/3, QUIC, TLS 1.3, PKI, and mTLS differ and interact
- How to authenticate a public endpoint and workload identity separately
- How to design short-lived certificate and revocation boundaries
- How to validate OAuth/JWT issuer, audience, expiry, algorithm, and scope
- How to enforce object-level authorization beyond a valid token
- How to prevent HTTP downgrade in an H3-only deployment
- How to isolate a private backend and test it defensively
- How to test certificate, transport, authorization, replay, and revocation controls
- How to prepare monitoring, incident response, backup, renewal, and recovery

## Learning Roadmap

```mermaid
flowchart LR
  F[1. Protocol and threat foundations] --> P[2. PKI and certificate profiles]
  P --> D[3. Gateway and backend deployment]
  D --> A[4. Authentication and authorization]
  A --> N[5. Network segmentation and DNS]
  N --> T[6. Authorized security testing]
  T --> O[7. Monitoring and incident response]
  O --> R[8. Release approval and operations]
```

## Table of Contents

- [Documentation home](docs/README.md)
- [Full production deployment manual](docs/production-deployment-manual.md)
- [Architecture and trust boundaries](docs/architecture.md)
- [Authorized security testing](docs/security-testing.md)
- [Tools and MacPorts notes](docs/tools.md)
- [References](docs/references.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)

## Core Security Topics

| Area | Topics covered in the source |
| --- | --- |
| Transport security | HTTP/3, QUIC, TLS 1.3, ALPN, 0-RTT, certificate and hostname validation |
| Mutual authentication | Public client mTLS, gateway/backend mTLS, private issuing CAs, leaf and issuer rotation |
| Authorization | OAuth 2.0 access tokens, JWT validation, scopes, RBAC/ABAC, object-level authorization |
| PKI operations | Root/intermediate profiles, issuance, renewal, CRL/OCSP limitations, revocation boundaries |
| Network security | Provider and host firewalls, IPv4/IPv6, DNS, CAA, DNSSEC, backend isolation |
| Resilience | Downgrade protection, replay/idempotency controls, rate limiting, health checks |
| Operations | Container hardening, monitoring, certificate lifecycle, incident response, restore and rollback |
| Assurance | Authorized negative tests, configuration validation, test evidence, deployment approval |

## OWASP API Security Top 10 Context

The source is primarily a deployment and transport-security manual. It includes directly relevant control patterns for the OWASP API Security Top 10 (2023), but is not itself an OWASP-authored assessment:

| OWASP 2023 terminology | Relevant source coverage |
| --- | --- |
| API1: Broken Object Level Authorization | Backend example warns that scope does not authorize every order; object/tenant checks must be added |
| API2: Broken Authentication | mTLS and OAuth token validation, issuer/audience/expiry, key storage, revocation |
| API3: Broken Object Property Level Authorization | Not implemented in the example; deployment must add business-property filtering |
| API4: Unrestricted Resource Consumption | Caddy and application rate limiting, body/time bounds, capacity, and DoS monitoring |
| API5: Broken Function Level Authorization | Administrative separation, scoped operations, deny-by-default authorization |
| API6: Unrestricted Access to Sensitive Business Flows | Idempotency and replay review for side-effect operations |
| API7: Server Side Request Forgery | The source does not provide an SSRF implementation or finding |
| API8: Security Misconfiguration | Caddy/TLS/container/firewall/DNS/configuration validation and hardening |
| API9: Improper Inventory Management | Client onboarding/offboarding, certificate identity inventory, and API inventory implied |
| API10: Unsafe Consumption of APIs | No third-party API-consumption implementation is described |

OWASP terminology is used descriptively. The repository makes no claim that the example satisfies OWASP compliance or passes a formal security assessment.

## High-Level Architecture

```mermaid
flowchart LR
  C[API client\nTLS validation + client certificate + OAuth token]
  U((Untrusted network))
  G[Caddy gateway\nQUIC/HTTP/3\nTLS 1.3\nmTLS\nrequest controls]
  B[Private FastAPI backend\ninternal TLS/mTLS\nJWT and scope checks]
  D[(Private data services)]
  C -->|UDP 443| U
  U --> G
  G -->|Private TCP 8443| B
  B --> D
```

## Repository Structure

```text
APISEC/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── docs/
│   ├── README.md
│   ├── production-deployment-manual.md
│   ├── architecture.md
│   ├── security-testing.md
│   ├── tools.md
│   └── references.md
└── assets/
    ├── diagrams/
    └── images/
```

The full manual is the source of truth. Summaries and focused guides point back to the relevant sections rather than duplicating operational commands.

## macOS and MacPorts

The production host commands in the source target Ubuntu 24.04 LTS. macOS workstation tools can be installed with MacPorts where available:

```bash
sudo port selfupdate
sudo port install curl openssl caddy py311-aioquic
```

The MacPorts names above were verified in the active MacPorts catalog. Caddy and aioquic versions must still be checked for compatibility with the pinned deployment design. Docker, OpenSSL/PKI workflows, packet capture, and production deployment should follow approved platform tooling and host-specific change control.

Do not use Homebrew as the primary package installation method for this repository.

## Practical Learning Resources

1. Review the [architecture and trust boundaries](docs/architecture.md)
2. Read threat assumptions in the [full manual](docs/production-deployment-manual.md#2-threat-model-and-security-analysis)
3. Study certificate profiles and issuance
4. Inspect the Caddy and FastAPI examples
5. Build an isolated lab rather than testing production
6. Validate positive and negative transport and authorization behavior
7. Rehearse renewal, revocation, rollback, and incident response

## Recommended Tools

| Tool | Repository relevance |
| --- | --- |
| Caddy | HTTP/3 gateway and TLS/mTLS termination |
| FastAPI/Uvicorn | Backend HTTPS/mTLS example |
| Python aioquic | Strict HTTP/3 client example |
| curl | HTTP/3 and negative validation where a compatible build is available |
| OpenSSL | PKI, certificates, chain and hostname verification |
| Docker/Compose | Reproducible deployment layout |
| Wireshark | Authorized QUIC and network-flow inspection |
| Prometheus/Caddy metrics | Operational telemetry, not included as a deployment implementation |

## References

- [OWASP API Security Top 10 — 2023](https://owasp.org/API-Security/)
- [RFC 9114 — HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
- [RFC 9000 — QUIC](https://www.rfc-editor.org/rfc/rfc9000)
- [RFC 9001 — Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [Caddy documentation](https://caddyserver.com/docs/)
- [FastAPI documentation](https://fastapi.tiangolo.com/)

See [references.md](docs/references.md) for source-to-reference distinctions and external limitations.

## Contribution Guidelines

Contributions should improve technical accuracy, documentation clarity, diagrams, test procedures, or source preservation. Do not add secrets, production certificates, private keys, misleading benchmarks, or claims of security certification.

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Disclaimer

This repository is educational and engineering guidance. It is not a substitute for authorized penetration testing, a threat model, PKI policy, legal review, incident response planning, or compliance review. Only test systems you own or where you have explicit written authorization.

MitM testing must be isolated, controlled, and performed with lab identities. The source and repository do not guarantee protection from compromised endpoints, certificate authorities, DNS registrars, trusted clients, insider threats, cryptographic failures, or availability attacks.

## Author

Maintained by [MrAmirR3zaie](https://github.com/MrAmirR3zaie).

Repository: [https://github.com/MrAmirR3zaie/APISEC](https://github.com/MrAmirR3zaie/APISEC)
