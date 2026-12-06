<p align="center">
  <a href="https://byghost.tr/">
    <img src="./assets/banner.svg" alt="ByGh00st — High-Tech Solutions Architect and Cyber Security Specialist" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://byghost.tr/"><img src="https://img.shields.io/badge/PORTAL-byghost.tr-0d1526?style=flat-square&logo=googlechrome&logoColor=22d3ee&labelColor=080e1a" alt="Portal" /></a>
  <a href="https://byghost.tr/cve/"><img src="https://img.shields.io/badge/CVE_ARCHIVE-CVE--2026--115905-0d1526?style=flat-square&logo=kalilinux&logoColor=f87171&labelColor=080e1a" alt="CVE Archive" /></a>
  <a href="https://byghost.tr/Projects/"><img src="https://img.shields.io/badge/PROJECTS-architecture-0d1526?style=flat-square&logo=gnubash&logoColor=22d3ee&labelColor=080e1a" alt="Projects" /></a>
  <a href="https://byghost.tr/Projects/c2-ndr/"><img src="https://img.shields.io/badge/PUBLICATION-zenodo_doi-0d1526?style=flat-square&logo=zenodo&logoColor=818cf8&labelColor=080e1a" alt="Publication" /></a>
  <a href="https://www.linkedin.com/in/byghost-tr/"><img src="https://img.shields.io/badge/LINKEDIN-byghost--tr-0d1526?style=flat-square&logo=linkedin&logoColor=38bdf8&labelColor=080e1a" alt="LinkedIn" /></a>
  <a href="https://github.com/sponsors/ByGh00st"><img src="https://img.shields.io/badge/SPONSOR-research-0d1526?style=flat-square&logo=githubsponsors&logoColor=f472b6&labelColor=080e1a" alt="Sponsor" /></a>
  <a href="mailto:cybersecurity@byghost.tr"><img src="https://img.shields.io/badge/COMMS-security-0d1526?style=flat-square&logo=protonmail&logoColor=34d399&labelColor=080e1a" alt="Security Comms" /></a>
</p>

<p align="center">
  <a href="https://byghost.tr/cve/">
    <img src="./assets/impact.svg" alt="CVE-2026-115905, 14 Upstream GHSA Advisories, Zenodo DOI Research" width="100%" />
  </a>
</p>

---

### Core Architecture & Research Matrix

<p align="center">
  <img src="./assets/domains.svg" alt="High-Assurance Cyber Architecture Matrix" width="100%" />
</p>

---

### High-Assurance Stack & Tactical Toolchain

<p align="center">
  <img src="https://img.shields.io/badge/Kali_Linux-0d1526?style=flat-square&logo=kalilinux&logoColor=22d3ee" alt="Kali Linux" />
  <img src="https://img.shields.io/badge/Linux_Kernel-0d1526?style=flat-square&logo=linux&logoColor=e2e8f0" alt="Linux Kernel" />
  <img src="https://img.shields.io/badge/Intel_VT--x_%2F_KVM-0d1526?style=flat-square&logo=intel&logoColor=38bdf8" alt="Intel VT-x / KVM" />
  <img src="https://img.shields.io/badge/eBPF_%2F_XDP_%2F_LSM-0d1526?style=flat-square&logo=ebpf&logoColor=22d3ee" alt="eBPF / XDP / LSM" />
  <img src="https://img.shields.io/badge/Rust-0d1526?style=flat-square&logo=rust&logoColor=fb923c" alt="Rust" />
  <img src="https://img.shields.io/badge/C_%2F_C++20-0d1526?style=flat-square&logo=cplusplus&logoColor=38bdf8" alt="C / C++20" />
  <img src="https://img.shields.io/badge/x86__64_%2F_ARM64-0d1526?style=flat-square&logo=assemblyscript&logoColor=e2e8f0" alt="x86_64 / ARM64" />
  <img src="https://img.shields.io/badge/Go-0d1526?style=flat-square&logo=go&logoColor=22d3ee" alt="Go" />
  <img src="https://img.shields.io/badge/Python-0d1526?style=flat-square&logo=python&logoColor=60a5fa" alt="Python" />
  <br/>
  <img src="https://img.shields.io/badge/Ghidra_%2F_IDA_Pro-0d1526?style=flat-square&logo=ghostery&logoColor=f87171" alt="Ghidra / IDA Pro" />
  <img src="https://img.shields.io/badge/Unicorn_%2F_Capstone-0d1526?style=flat-square&logo=gnubash&logoColor=fb923c" alt="Unicorn / Capstone" />
  <img src="https://img.shields.io/badge/YARA--X-0d1526?style=flat-square&logo=virustotal&logoColor=f87171" alt="YARA-X" />
  <img src="https://img.shields.io/badge/Wireshark-0d1526?style=flat-square&logo=wireshark&logoColor=38bdf8" alt="Wireshark" />
  <img src="https://img.shields.io/badge/Burp_Suite-0d1526?style=flat-square&logo=burpsuite&logoColor=fb923c" alt="Burp Suite" />
  <img src="https://img.shields.io/badge/Metasploit-0d1526?style=flat-square&logo=metasploit&logoColor=38bdf8" alt="Metasploit" />
  <img src="https://img.shields.io/badge/WireGuard-0d1526?style=flat-square&logo=wireguard&logoColor=f87171" alt="WireGuard" />
  <img src="https://img.shields.io/badge/Tor_TransProxy-0d1526?style=flat-square&logo=torproject&logoColor=c084fc" alt="Tor" />
  <img src="https://img.shields.io/badge/Windows_ETW--TI-0d1526?style=flat-square&logo=windows&logoColor=38bdf8" alt="Windows ETW-TI" />
</p>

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
