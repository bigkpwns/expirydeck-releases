# ExpiryDeck Releases

Official binary releases, SHA-256 checksums, CycloneDX 1.5 SBOMs, and in-toto SLSA v1.0 build provenance for **[ExpiryDeck](https://expirydeck.com)** — a local-first, single-binary Rust certificate, PKI, and secret expiration radar for in-house Windows and hybrid IT teams.

## Latest Release: `v0.4.1-preview` (Windows x64 & Linux x64)

Download from the **[Releases](https://github.com/bigkpwns/expirydeck-releases/releases/latest)** page (`~7.3 MB` self-contained single binary, zero runtime dependencies):

| Platform | Archive | CycloneDX 1.5 SBOM | SLSA v1.0 Provenance |
|---|---|---|---|
| **Windows x86_64** | `expirydeck-windows-x86_64.zip` | `expirydeck-x86_64-pc-windows-msvc.cdx.json` | `expirydeck-x86_64-pc-windows-msvc.slsa-provenance.json` |
| **Linux x86_64** | `expirydeck-linux-x86_64.tar.gz` | `expirydeck-x86_64-unknown-linux-gnu.cdx.json` | `expirydeck-x86_64-unknown-linux-gnu.slsa-provenance.json` |

Each archive bundles the `expirydeck` binary, `expirydeck.toml.example`, `LICENSE.txt`, `THIRD-PARTY-NOTICES.txt`, and its platform CycloneDX 1.5 SBOM (`*.cdx.json`).

### Verify Checksums

Compare against `SHA256SUMS.txt` attached to the release:

```powershell
# Windows (PowerShell)
Get-FileHash .\expirydeck-windows-x86_64.zip -Algorithm SHA256
```

```bash
# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## 2-Minute Local Audit Quickstart

```powershell
# 1. Inspect local Windows Machine cert stores + UEFI Secure Boot 2023 CA posture (pure Win32, zero PowerShell)
.\expirydeck.exe win-local --store My --db audit.db

# 2. Probe internal LDAPS, IIS, RDP (3389), SQL Server TDS (1433), WinRM, SNI vhosts & CRLs
.\expirydeck.exe scan dc01.corp.local sql01.corp.local:1433 vpn.company.com --ports 443,636,1433,3389,5986 --check-crls --db audit.db

# 3. Audit Windows ADCS issued certs + bounded HTTP CRL freshness
.\expirydeck.exe adcs --ca-config "CA01\Corp-Issuing-CA" --crl-url http://pki.corp.local/CertEnroll/Corp.crl --db audit.db

# 4. Audit Entra ID App Registration secrets, SAML signing certs & optional Intune MDM/VPP/ADE/NDES tokens
.\expirydeck.exe entra --tenant <tenant-id> --client-id <app-id> --include-intune --db audit.db

# 5. Track public domain expiry via zero-key RDAP or import offline/Kubernetes PKI files
.\expirydeck.exe domains company.com --db audit.db
.\expirydeck.exe import --path /etc/kubernetes/pki --db audit.db

# 6. Export a branded 90-day Executive PKI Hygiene & 47-Day Readiness Scorecard PDF
.\expirydeck.exe export --db audit.db --format pdf --scorecard --out audit-report.pdf

# 7. Launch local triage UI & optional background scheduler (binds strictly to 127.0.0.1:8443 by default)
.\expirydeck.exe serve --db audit.db
```

For DMZs and branch offices with no inbound firewall ports, ship HMAC-SHA256 signed snapshots outbound over HTTPS:

```powershell
.\expirydeck.exe push --db branch.db --url https://expirydeck.corp.local:8443 --workspace branch-01
```

## Security & Supply-Chain Posture

- **100% local & read-only:** SQLite WAL database, zero cloud backend, zero telemetry. Probes never modify Windows cert stores, IIS bindings, ADCS, SQL Server, or Entra ID.
- **Memory safety:** All 6 pure-Rust crates enforce `#![forbid(unsafe_code)]`; Win32 FFI is isolated strictly to read-only local store and DPAPI modules.
- **Fail-closed web console:** `expirydeck serve` binds to `127.0.0.1` by default, refuses non-loopback binds without `EXPIRYDECK_AUTH_TOKEN` (constant-time verification), and sets strict CSP, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Cache-Control: no-store` headers.
- **Verifiable builds (NIST SSDF aligned):** Compiled with `--locked` under CodeQL (Rust + JS), RustSec/OSV, `cargo-deny`, and Gitleaks CI gates. Every release ships `SHA256SUMS.txt`, CycloneDX 1.5 SBOMs, and in-toto SLSA v1.0 build provenance.
- **Code signing:** Preview builds are unsigned; GA `v1.0` releases will be Authenticode-signed via Microsoft Azure Artifact Signing.
- **Preview evaluation:** `v0.4.1-preview` ships fully unlocked so teams can evaluate the full workflow locally before GA `v1.0` Ed25519 license gating activates (one-shot CLI discovery remains free forever).

## Links
- Website, live sample Audit PDF & Founding Team ($199/yr locked): [https://expirydeck.com](https://expirydeck.com)
- Support & security reports: `support@expirydeck.com`