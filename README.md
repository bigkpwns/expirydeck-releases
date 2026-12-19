# ExpiryDeck Releases

Official binary releases and SHA-256 checksums for **[ExpiryDeck](https://expirydeck.com)**, a local-first single-binary Rust certificate, PKI, and secret expiration radar for in-house Windows and hybrid IT teams.

## Latest Release: `v0.3.0-preview` (Windows x86_64)

Download from the **[Releases](https://github.com/bigkpwns/expirydeck-releases/releases)** tab (`6.0 MB` self-contained single binary, zero runtime dependencies).

### Verify Checksum (PowerShell)

```powershell
Get-FileHash .\expirydeck-0.3.0-preview-windows-x86_64.zip -Algorithm SHA256
```

Compare against `SHA256SUMS.txt` attached to the release.

## 2-Minute Local Audit Quickstart

```powershell
# 1. Inspect local Windows Machine cert store + UEFI Secure Boot 2023 CA posture
.\expirydeck.exe win-local --store My --db audit.db

# 2. Probe internal LDAPS, IIS, WinRM, RDP, or public HTTPS endpoints
.\expirydeck.exe scan dc01.corp.local vpn.company.com --ports 443,636,3389,5986 --db audit.db

# 3. Audit Windows ADCS issued certs + HTTP CRL freshness
.\expirydeck.exe adcs --ca-config "CA01\Corp-Issuing-CA" --crl-url http://pki.corp.local/CertEnroll/Corp.crl --db audit.db

# 4. Audit Entra ID App Registration secrets & SAML signing certs (reads ENTRA_CLIENT_SECRET env var)
.\expirydeck.exe entra --tenant <tenant-id> --client-id <app-id> --db audit.db

# 5. Launch local triage UI (binds strictly to 127.0.0.1:8443 by default)
.\expirydeck.exe serve --db audit.db
```

## Security Posture
- **100% local:** SQLite WAL database, zero cloud backend, zero telemetry.
- **Read-only probes:** Never modifies Windows cert stores, IIS bindings, ADCS, or Entra ID.
- **Fail-closed web UI:** Binds strictly to `127.0.0.1` by default and refuses non-loopback binds without `EXPIRYDECK_AUTH_TOKEN`.
- **Code signing:** Preview builds are unsigned; GA `v1.0` releases will be Authenticode-signed via Microsoft Azure Artifact Signing.

## Links
- Website & Founding Team ($199/yr locked): [https://expirydeck.com](https://expirydeck.com)
- Support & feedback: `support@expirydeck.com`
