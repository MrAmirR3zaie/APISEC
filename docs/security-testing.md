# Authorized Security Testing

Run tests only against systems you own or are explicitly authorized to test. Record versions, network path, date, expected result, and evidence.

## Test Categories

| Category | Positive control | Negative control |
| --- | --- | --- |
| Transport | HTTP/3 negotiation on UDP 443; TLS 1.3 | TCP, HTTP/1.1, HTTP/2, and plaintext must not reach strict endpoint |
| Certificate | Correct chain, SAN, EKU, lifetime | Wrong CA, wrong hostname, expired or mismatched certificate |
| Client identity | Authorized unique client certificate | Missing, untrusted, wrong-purpose, or revoked client identity |
| Backend | Caddy gateway certificate accepted by backend | Direct access and missing gateway certificate rejected |
| Authorization | Valid audience/issuer/scope and permitted object | Invalid token, insufficient scope, cross-tenant and cross-object access denied |
| Replay | Duplicate key yields at most one side effect | Replay tests limited to lab and authorized test data |
| Availability | UDP/TCP/IPv4/IPv6 path tested | UDP failure produces an explicit strict-mode failure, not insecure fallback |

## Assessment Workflow

```mermaid
flowchart LR
  A[Define authorized scope] --> B[Record baseline and versions]
  B --> C[Run positive controls]
  C --> D[Run controlled negative fixtures]
  D --> E[Capture logs and packet metadata]
  E --> F[Verify revocation and rollback]
  F --> G[Document evidence and residual risk]
  G --> H[Approve or block release]
```

## Required Negative Checks

- Wrong public CA bundle
- Wrong hostname
- Expired or untrusted client certificate
- Missing client certificate
- Revoked/dedicated-issuer removal
- Direct backend reachability
- Backend mTLS with no gateway certificate
- Plaintext HTTP and disabled TCP fallback
- Invalid JWT signature, issuer, audience, expiry, or scope
- Duplicate state-changing request under an idempotency key

## Evidence Guidance

Use curl verbose output, Caddy JSON logs, backend logs, firewall counters, and packet metadata. Do not enable TLS key logging on production credentials. Do not store bearer tokens, private keys, authorization headers, or captured user payloads in test reports.

For revocation, test the deployed verifier. Caddy's standard trust pool does not automatically consult a CRL or OCSP database; successful `openssl verify -CRL_check` does not prove Caddy enforces the same policy.

See [the full testing section](production-deployment-manual.md#15-security-testing-and-verification) and [the authorized MitM lab](production-deployment-manual.md#16-authorized-mitm-test-lab).
