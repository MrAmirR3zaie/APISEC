# Tools and Platform Notes

This repository distinguishes tools named by the source manual from additional MacPorts workstation packages. Tool support and versions must be verified before deployment.

## Verified MacPorts Packages

The following package names were verified against the active MacPorts catalog:

```bash
sudo port selfupdate
sudo port install curl openssl caddy py311-aioquic
```

- `curl`: URL transfer and HTTP testing
- `openssl`: certificate and PKI diagnostics
- `caddy`: Caddy server package
- `py311-aioquic`: Python 3.11 aioquic library

Package availability can change. Confirm the installed build:

```bash
curl --version
openssl version
caddy version
python3.11 -c "import aioquic; print(aioquic.__version__)"
```

HTTP/3 support is not guaranteed by every curl build. Require the `HTTP3` feature and test `--http3-only`. Do not treat an HTTP/3 package install as proof that the endpoint is reachable.

## Source Manual Tools

| Tool | Purpose |
| --- | --- |
| Caddy | Public gateway, TLS/mTLS termination, reverse proxy |
| FastAPI/Uvicorn | Private API and JWT authorization example |
| Docker/Compose | Ubuntu container deployment layout |
| OpenSSL | Internal PKI and certificate verification |
| curl/aioquic | HTTP/3 client validation |
| Wireshark | Authorized network capture and QUIC diagnostics |
| Chrony | Host time synchronization |

## Not Primary Source Evidence

Third-party Caddy modules, Python dependencies, container base images, curl builds, and operating-system packages require release-specific verification. Pin source commits, image digests, dependency hashes, licenses, SBOMs, provenance, and vulnerability findings before production.

The source manual explicitly notes that Caddy's rate-limit handler is a third-party module and does not describe it as an official Caddy project component.
