# Architecture and Trust Boundaries

This architecture is taken from the source production deployment manual. It describes the documented baseline; it does not assert that every control is enabled in a particular environment.

## Request Lifecycle

```mermaid
sequenceDiagram
  participant C as Client
  participant DNS as DNS
  participant G as Caddy
  participant B as FastAPI backend
  participant D as Private data service

  C->>DNS: Resolve api.example.com
  DNS-->>C: A/AAAA records
  C->>G: QUIC Initial over UDP 443; ALPN h3
  G-->>C: Public TLS 1.3 server certificate
  C->>G: Validated client certificate and proof of key possession
  C->>G: Authenticated HTTP/3 request
  G->>B: New HTTPS request over private TLS/mTLS
  B->>B: Validate gateway certificate
  B->>B: Validate OAuth issuer, audience, expiry, and scope
  B->>D: Enforce object/tenant authorization and perform data operation
  D-->>B: Result
  B-->>G: Authenticated backend response
  G---->>C: HTTP/3 response
```

## Trust Boundaries

```mermaid
flowchart TD
  subgraph InternetZone[Internet-facing zone]
    C[API client]
    G[Caddy gateway]
  end

  subgraph PrivateZone[Private backend zone]
    B[FastAPI]
    D[(Data services)]
  end

  C -->|Public chain, hostname, mTLS, H3| G
  G -->|Gateway mTLS; private trust pool| B
  B -->|OAuth claims and application authorization| D

  style InternetZone fill:#111827,stroke:#60a5fa,color:#f9fafb
  style PrivateZone fill:#111827,stroke:#34d399,color:#f9fafb
```

## Identity Layers

| Layer | Purpose | Key decision |
| --- | --- | --- |
| Public TLS | Authenticate `api.example.com` | Client validates CA chain, SAN, lifetime, and purpose |
| Client mTLS | Authenticate a workload/device | Caddy validates chain and private-key possession |
| Gateway-to-backend mTLS | Authenticate Caddy to the private backend | Backend validates gateway CA, SAN, EKU, and expiry |
| OAuth/JWT | Authorize API operations | Backend validates issuer, audience, expiry, algorithm, and scopes |
| Application authorization | Authorize object and business operations | Add tenant, owner, state, property, and function checks |

The source manual is explicit that mTLS proves possession of a private key and does not decide API permissions. Bearer tokens remain bearer credentials and require independently enforced application authorization.

## Strict H3-Only Policy

```mermaid
flowchart TD
  C[Client request] --> H{UDP 443 + QUIC/HTTP3 available?}
  H -->|Yes| V[Validate public certificate and hostname]
  V --> M{Client certificate valid?}
  M -->|Yes| R[Forward through gateway mTLS]
  M -->|No| X[Reject handshake]
  R --> A[Backend JWT and authorization checks]
  H -->|No| F[Fail closed]
  V -->|Invalid| X
```

This H3-only baseline does not open public TCP 443 or plaintext HTTP. It is an explicit availability tradeoff: UDP blocking causes failure rather than secure or insecure fallback.

## Residual Risk

The gateway necessarily sees plaintext after client TLS termination. End-to-end encryption through Caddy would require application-layer payload protection. The design also does not defend against compromised endpoints, trusted CAs, DNS registrar compromise, stolen live credentials, malicious authorized clients, or application-layer flaws.
