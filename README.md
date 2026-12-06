<p align="center">
  <a href="https://byghost.tr/">
    <img src="./assets/banner.svg" alt="ByGh00st — Systems and Kernel Security Researcher" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://byghost.tr/"><strong>Portal</strong></a> &nbsp;·&nbsp;
  <a href="https://byghost.tr/cve/"><strong>CVE &amp; GHSA Archive</strong></a> &nbsp;·&nbsp;
  <a href="https://byghost.tr/Projects/"><strong>Projects</strong></a> &nbsp;·&nbsp;
  <a href="https://byghost.tr/Projects/c2-ndr/"><strong>C2/NDR Publication</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/byghost-tr/"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/sponsors/ByGh00st"><strong>Sponsor</strong></a> &nbsp;·&nbsp;
  <a href="mailto:cybersecurity@byghost.tr"><strong>Security Comms</strong></a>
</p>

<p align="center">
  <a href="https://byghost.tr/cve/">
    <img src="./assets/impact.svg" alt="CVE-2026-115905, 14 Upstream GHSA Advisories, Zenodo DOI Research" width="100%" />
  </a>
</p>

---

## Core Engineering & Research Domains

| Layer | Architecture & Security Focus | Core Technologies |
| :--- | :--- | :--- |
| **Ring -1 · Hypervisor** | Intel VT-x / AMD-V bare-metal execution, EPT memory integrity, Linux KVM micro-VM sandboxing (`<5ms` ephemeral quarantine), IOMMU isolation | `Intel VT-x`, `AMD-V`, `Linux KVM`, `x86_64 ASM` |
| **Ring 0 · Kernel & eBPF** | Synchronous LSM process interception, line-rate NIC packet mitigation (`eBPF/XDP`, zero-copy ring buffers), CPU PMU LBR hardware telemetry | `Rust`, `C`, `eBPF (XDP/TC/LSM)`, `Netlink` |
| **Forensics & Emulation** | PE / ELF / Mach-O structural parsing, CPU-level emulation, Windows ETW / ETW-TI telemetry correlation into MITRE ATT&CK, memory scanning | `Unicorn`, `Capstone`, `YARA-X`, `IDA Pro`, `Ghidra` |
| **Network & Cryptography** | Zero-allocation raw sockets (L2–L7), TLS JA3/JA4 synthesis & RFC 8701 GREASE, constant-time crypto audits, AD / Kerberos / DNSSEC boundaries | `Raw Sockets`, `TLS 1.3`, `WireGuard`, `AES-GCM` |
| **Native Mobile & RASP** | Android NDK (C++20) HAL controls, zero-GC native memory safety, anti-debugging, runtime integrity & hook detection | `C++20`, `Android NDK`, `ARM64 ASM` |

---

## Selected Open-Source Systems

| Project | Domain | Summary | Link |
| :--- | :--- | :--- | :---: |
| **[ghost-shield](https://github.com/ByGh00st/ghost-shield)** | `Rust` · `eBPF/XDP` | Ring 0 L2/L3/L4 DDoS mitigation & IPS engine with sub-microsecond NIC-layer filtering and ARP spoofing guard | [Portal](https://byghost.tr/Projects/) |
| **[PassVault](https://github.com/ByGh00st/PassVault)** | `TypeScript` · `Crypto` | Zero-knowledge vault with AES-256-GCM, Argon2id, `VirtualLock` RAM pinning, and Windows Hello / TPM 2.0 integration | [Portal](https://byghost.tr/Projects/) |
| **[c2-timing-ndr-blindspots](https://github.com/ByGh00st/c2-timing-ndr-blindspots)** | `Research` · `Blue Team` | Bilingual technical report (TR/EN) on C2 timing dynamics, NDR blind spots, and T1–T20 cross-layer detection catalog | [DOI ↗](https://doi.org/10.5281/zenodo.23141650) |
| **[Sentinel-WAF](https://github.com/ByGh00st/Sentinel-WAF)** | `TypeScript` · `AppSec` | Adaptive Web Application Firewall and request inspection engine | [Repo](https://github.com/ByGh00st/Sentinel-WAF) |

---

## Security Advisories (CVE & GHSA) & Publications

Complete verification ledger, CWE mapping, and release notes: **[byghost.tr/cve/](https://byghost.tr/cve/)**

| Advisory | CVSS | Target | Vulnerability Class & Upstream Fix | Fixed In |
| :--- | :---: | :--- | :--- | :---: |
| **[CVE-2026-115905](https://www.cve.org/CVERecord?id=CVE-2026-115905)** · [`GHSA-m665-v7pm-7grj`](https://github.com/zip-rs/zip2/security/advisories/GHSA-m665-v7pm-7grj) | `10.0` Critical | `zip-rs/zip2` | Parser Differential / Dual-Header Zip Cloaking (`CWE-436`) + `8.x`/`7.x`/`5.x` backports | `v9.0.5` |
| [`GHSA-gfq6-89vx-q4j7`](https://github.com/zip-rs/zip2/security/advisories/GHSA-gfq6-89vx-q4j7) | `9.3` Critical | `zip-rs/zip2` | Hardlink Traversal & Arbitrary File Overwrite in `create_outfile` | `v9.2.2` |
| [`GHSA-cm63-4mhh-887h`](https://github.com/zip-rs/zip2/security/advisories/GHSA-cm63-4mhh-887h) | `9.2` Critical | `zip-rs/zip2` | AES HMAC Authentication Bypass via `ZipFileReader::read_exact` | `v9.2.2` |
| [`GHSA-8p9w-4prr-vvqh`](https://github.com/zip-rs/zip2/security/advisories/GHSA-8p9w-4prr-vvqh) | `8.8` High | `zip-rs/zip2` | O(N²) Quadratic Complexity & Overlapping Files Filter Bypass | `v9.0.3` |
| [`GHSA-9gvv-6cg2-w8vv`](https://github.com/zip-rs/zip2/security/advisories/GHSA-9gvv-6cg2-w8vv) | `8.5` High | `zip-rs/zip2` | Path Traversal, Symlink Escapes & Windows NTFS ADS Bypasses | `v9.4.2` |
| [`GHSA-9fw6-6jvx-cj63`](https://github.com/zip-rs/zip2/security/advisories/GHSA-9fw6-6jvx-cj63) | `8.2` High | `zip-rs/zip2` | Legacy Decoders Eager Allocation & `Read::take` Limit Bypass | `v9.0.4` |
| [`GHSA-2fwm-pm8w-697g`](https://github.com/zip-rs/zip2/security/advisories/GHSA-2fwm-pm8w-697g) | `7.5` High | `zip-rs/zip2` | ZIP64 Extended Information Field Desynchronization | `v9.0.5` |
| [`GHSA-v59p-pxfc-8xvf`](https://github.com/zip-rs/zip2/security/advisories/GHSA-v59p-pxfc-8xvf) | `7.5` High | `zip-rs/zip2` | AES Password Verification Timing Side-Channel | `v9.0.5` |
| [`GHSA-7r34-rm5p-4wjv`](https://github.com/zip-rs/zip2/security/advisories/GHSA-7r34-rm5p-4wjv) | `7.5` High | `zip-rs/zip2` | Windows NTFS ADS Injection & Mark-of-the-Web (MotW) Bypass | `v9.1.0` |
| [`GHSA-w2w4-j3wm-rrpp`](https://github.com/zip-rs/zip2/security/advisories/GHSA-w2w4-j3wm-rrpp) | `7.5` High | `zip-rs/zip2` | EOCD64 Integer Underflow DoS & Multi-Disk Inconsistency | `v9.1.0` |
| [`GHSA-66qv-gmq4-qcqj`](https://github.com/zip-rs/zip2/security/advisories/GHSA-66qv-gmq4-qcqj) | `7.5` High | `zip-rs/zip2` | Uncontrolled Recursion in Shrink (LZW) Decoder Stack Overflow | `v9.1.3` |
| [`GHSA-4963-ggxm-v64x`](https://github.com/zip-rs/zip2/security/advisories/GHSA-4963-ggxm-v64x) | `6.9` Medium | `zip-rs/zip2` | Zero-Initialized ZipCrypto Header Keystream Leakage | `v9.2.1` |
| [`GHSA-96h7-q4w5-j25w`](https://github.com/zip-rs/zip2/security/advisories/GHSA-96h7-q4w5-j25w) | `6.9` Medium | `zip-rs/zip2` | AES-CTR Keystream Reuse & ZipCrypto Timing Leak | `v9.4.2` |
| [`GHSA-fpwh-q2m5-vfm2`](https://github.com/zip-rs/zip2/security/advisories/GHSA-fpwh-q2m5-vfm2) | `6.5` Medium | `zip-rs/zip2` | Unicode Path (`0x7075`) Extra Field Verification Bypass | `v9.2.3` |

### Technical Publication
- **The Evolution of Command-and-Control (C2) Traffic and NDR Blind Spots: Advanced Blue Team Tactics Against Shaped Timing Dynamics**
  - Publication: [byghost.tr/Projects/c2-ndr/](https://byghost.tr/Projects/c2-ndr/) · Zenodo DOI: [10.5281/zenodo.23141650](https://doi.org/10.5281/zenodo.23141650) · Repository: [c2-timing-ndr-blindspots](https://github.com/ByGh00st/c2-timing-ndr-blindspots)

### Coordinated Vulnerability Disclosure
- Security Policy: [byghost.tr/.well-known/security.txt](https://byghost.tr/.well-known/security.txt) · Direct Comms: `cybersecurity@byghost.tr` · Proton: `byghost@proton.me`

---

<p align="center">
  <sub><i>"In code we trust, in kernel we reign." — ByGhost Security Architecture</i></sub>
</p>
