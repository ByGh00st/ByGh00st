<p align="center">
  <a href="https://byghost.tr/">
    <img src="./assets/header-v3.svg" alt="ByGh00st — High-Tech Solutions Architect and Cyber Security Specialist" width="100%" />
  </a>
</p>

<!-- Interactive Contact Badges -->
<p align="center">
  <a href="https://byghost.tr/"><img src="https://img.shields.io/badge/OFFICIAL_PORTAL-byghost.tr-00f0ff?style=for-the-badge&logo=googlechrome&logoColor=00f0ff&labelColor=0d1117" alt="Official Portal" /></a>
  <a href="https://byghost.tr/cve/"><img src="https://img.shields.io/badge/CVE_ARCHIVE-CVE--2026--115905-ef4444?style=for-the-badge&logo=kalilinux&logoColor=ef4444&labelColor=0d1117" alt="CVE Archive" /></a>
  <a href="https://www.linkedin.com/in/byghost-tr/"><img src="https://img.shields.io/badge/LINKEDIN-byghost--tr-0077b5?style=for-the-badge&logo=linkedin&logoColor=38bdf8&labelColor=0d1117" alt="LinkedIn" /></a>
  <a href="https://github.com/sponsors/ByGh00st"><img src="https://img.shields.io/badge/SPONSOR_RESEARCH-github_sponsors-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=ea4aaa&labelColor=0d1117" alt="Sponsor Research" /></a>
  <a href="mailto:byghost@proton.me"><img src="https://img.shields.io/badge/PROTON_MAIL-byghost%40proton.me-6d4aff?style=for-the-badge&logo=protonmail&logoColor=a78bfa&labelColor=0d1117" alt="Proton Mail" /></a>
  <a href="mailto:cybersecurity@byghost.tr"><img src="https://img.shields.io/badge/SECURITY_COMMS-cybersecurity%40byghost.tr-00ff88?style=for-the-badge&logo=gmail&logoColor=00ff88&labelColor=0d1117" alt="Security Comms" /></a>
</p>

<!-- 3 Individually Clickable Impact Cards -->
<p align="center">
  <a href="https://www.cve.org/CVERecord?id=CVE-2026-115905"><img src="./assets/card-cve.svg" alt="CVE-2026-115905 (CVSS 10.0)" width="32%" /></a>
  <a href="https://byghost.tr/cve/"><img src="./assets/card-ghsa-v2.svg" alt="15 GHSA Advisories" width="32%" /></a>
  <a href="https://byghost.tr/Projects/c2-ndr/"><img src="./assets/card-zenodo.svg" alt="Zenodo DOI v1.0 Publication" width="32%" /></a>
</p>

---

## CORE ARCHITECTURE & SECURITY DOMAINS

<p>
  <img src="https://img.shields.io/badge/RING_-1-0d1117?style=flat-square&logo=intel&logoColor=22d3ee" alt="Ring -1" />
  <img src="https://img.shields.io/badge/HYPERVISOR_%26_VIRTUALIZATION-0071C5?style=flat-square" alt="Hypervisor and Virtualization" />
  <img src="https://img.shields.io/badge/VT--x_%7C_AMD--V_%7C_KVM-162235?style=flat-square" alt="VT-x AMD-V KVM" />
</p>

- **Bare-Metal Execution & EPT:** `Intel VT-x` / `AMD-V` VMX Root Mode, Extended Page Table (EPT) memory page integrity verification, and nested page table escape analysis.
- **Micro-VM Sandboxing:** Direct `Linux KVM` API lifecycle orchestration, hardware `IOMMU` isolation, and `<5ms` warm-VM ephemeral quarantine.
- **Low-Level Introspection:** OS scheduler `DKOM` tracking, `LSTAR MSR` proxying for direct syscall interception, and `RDTSC` clock synchronization.

<br/>

<p>
  <img src="https://img.shields.io/badge/RING_0-0d1117?style=flat-square&logo=linux&logoColor=22d3ee" alt="Ring 0" />
  <img src="https://img.shields.io/badge/KERNEL_%26_eBPF_DEFENSE-0891b2?style=flat-square" alt="Kernel and eBPF Defense" />
  <img src="https://img.shields.io/badge/XDP_%7C_TC_%7C_LSM_%7C_LBR-162235?style=flat-square" alt="XDP TC LSM LBR" />
</p>

- **Kernel Interception (LSM):** Synchronous process execution control via `Linux Security Modules` and tamper-resistant `eBPF` security hooks (`TC`, `XDP`, `LSM`).
- **Line-Rate Mitigation:** Sub-microsecond L2/L3/L4 packet filtering at the NIC driver layer (`eBPF/XDP`) backed by zero-copy BPF ring buffers.
- **Hardware Execution Telemetry:** CPU PMU 32-slot `LBR` (Last Branch Record) pipelines for hardware-level `ROP/JOP` exploitation detection.

<br/>

<p>
  <img src="https://img.shields.io/badge/OFFENSIVE-0d1117?style=flat-square&logo=kalilinux&logoColor=ef4444" alt="Offensive" />
  <img src="https://img.shields.io/badge/VULNERABILITY_RESEARCH_%26_RED_TEAM-b91c1c?style=flat-square" alt="Vulnerability Research and Red Team" />
  <img src="https://img.shields.io/badge/CVE--2026--115905_%7C_15_GHSA-162235?style=flat-square" alt="CVE-2026-115905" />
</p>

- **Vulnerability Discovery & Remediation:** Parser differentials, cryptographic verification flaws, memory corruption auditing, and upstream core patch engineering (`zip-rs/zip2`).
- **Adversary Simulation:** Full-scope `Red Teaming`, enterprise `VAPT`, security control bypass analysis, and coordinated disclosure (`RFC 9116`).

<br/>

<p>
  <img src="https://img.shields.io/badge/FORENSICS-0d1117?style=flat-square&logo=gnubash&logoColor=a78bfa" alt="Forensics" />
  <img src="https://img.shields.io/badge/BINARY_ANALYSIS_%26_EMULATION-6d28d9?style=flat-square" alt="Binary Analysis and Emulation" />
  <img src="https://img.shields.io/badge/Unicorn_%7C_Capstone_%7C_YARA--X_%7C_ETW--TI-162235?style=flat-square" alt="Unicorn Capstone YARA-X ETW-TI" />
</p>

- **Binary Parsing & Emulation:** Structural analysis of `PE`, `ELF`, and `Mach-O` binaries with CPU-level emulation via `Unicorn Engine` and `Capstone`.
- **Kernel Telemetry & Memory Scanning:** Real-time Windows `ETW` / `ETW-TI` kernel event correlation into `MITRE ATT&CK` alongside `YARA-X` live memory inspection.

<br/>

<p>
  <img src="https://img.shields.io/badge/PROTOCOLS-0d1117?style=flat-square&logo=wireshark&logoColor=38bdf8" alt="Protocols" />
  <img src="https://img.shields.io/badge/CRYPTOGRAPHY_%26_NETWORK_NDR-0369a1?style=flat-square" alt="Cryptography and Network NDR" />
  <img src="https://img.shields.io/badge/Raw_Sockets_%7C_JA3%2FJA4_%7C_Kerberos-162235?style=flat-square" alt="Raw Sockets JA3 JA4 Kerberos" />
</p>

- **Zero-Allocation Raw Sockets:** L2–L7 packet crafting engines with manual TCP checksum/sequence verification and strict state-machine auditing.
- **TLS Synthesis & C2/NDR Modeling:** `JA3/JA3S/JA4` fingerprint synthesis, `RFC 8701 GREASE`, C2 timing dynamics & NDR blind-spot research (`Zenodo DOI`).
- **Identity Boundaries:** Enterprise authentication auditing across `Active Directory`, `Kerberos`, `NTLM`, and `DNSSEC`.

<br/>

<p>
  <img src="https://img.shields.io/badge/HARDENING-0d1117?style=flat-square&logo=android&logoColor=34d399" alt="Hardening" />
  <img src="https://img.shields.io/badge/ENTERPRISE_SYSTEMS_%26_NATIVE_RASP-047857?style=flat-square" alt="Enterprise Systems and Native RASP" />
  <img src="https://img.shields.io/badge/DevSecOps_%7C_NDK_C++20_%7C_TPM_2.0-162235?style=flat-square" alt="DevSecOps NDK TPM 2.0" />
</p>

- **High-Tech Solutions Architecture:** Resilient, scalable enterprise infrastructure engineered under strict `DevSecOps` and zero-trust doctrines.
- **Native Mobile & Hardware Protection:** `Android NDK (C++20)` HAL security controls, zero-GC memory safety, anti-debugging, hook detection, RAM pinning, and `TPM 2.0` integration.

---

## 🛠️ TECHNICAL ARSENAL

<div align="center">

### 💻 Systems & Low-Level Languages
<p>
  <img src="https://img.shields.io/badge/Rust_(Async_Tokio)-black?style=for-the-badge&logo=rust&logoColor=orange" alt="Rust" />
  <img src="https://img.shields.io/badge/Modern_C++_(C++20)-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="Modern C++" />
  <img src="https://img.shields.io/badge/C_(Low--Level)-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/x86__64_%2F_ARM64_Assembly-333333?style=for-the-badge&logo=assemblyscript&logoColor=white" alt="Assembly" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
</p>

### ⚙️ Kernel, Virtualization & Hypervisor
<p>
  <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Kali Linux" />
  <img src="https://img.shields.io/badge/Intel_VT--x_%2F_AMD--V-0071C5?style=for-the-badge&logo=intel&logoColor=white" alt="Intel VT-x / AMD-V" />
  <img src="https://img.shields.io/badge/Linux_KVM_API-E95420?style=for-the-badge&logo=linux&logoColor=white" alt="Linux KVM API" />
  <img src="https://img.shields.io/badge/eBPF_(TC%20%2F%20XDP%20%2F%20LSM)-black?style=for-the-badge&logo=linux&logoColor=00f0ff" alt="eBPF" />
  <img src="https://img.shields.io/badge/Linux_Kernel_Internals-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux Kernel Internals" />
  <img src="https://img.shields.io/badge/Netlink_FIB_Sockets-0f172a?style=for-the-badge&logo=gnubash&logoColor=00f0ff" alt="Netlink FIB Sockets" />
  <img src="https://img.shields.io/badge/Windows_Internals_(ETWTI)-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Internals" />
</p>

### 🔬 Forensics, Reverse Engineering & Binary Analysis
<p>
  <img src="https://img.shields.io/badge/Unicorn_Engine-FF6600?style=for-the-badge&logoColor=white" alt="Unicorn Engine" />
  <img src="https://img.shields.io/badge/Capstone_Disassembly-000000?style=for-the-badge&logoColor=white" alt="Capstone Disassembly" />
  <img src="https://img.shields.io/badge/YARA--X-880000?style=for-the-badge&logoColor=white" alt="YARA-X" />
  <img src="https://img.shields.io/badge/IDA_Pro-005577?style=for-the-badge&logoColor=white" alt="IDA Pro" />
  <img src="https://img.shields.io/badge/Ghidra_RE-333333?style=for-the-badge&logo=ghostery&logoColor=ff0055" alt="Ghidra RE" />
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" alt="Wireshark" />
</p>

### 📡 Network Security, Cryptography & Protocols
<p>
  <img src="https://img.shields.io/badge/Raw_Sockets_(L2--L7)-0f172a?style=for-the-badge&logoColor=00f0ff" alt="Raw Sockets" />
  <img src="https://img.shields.io/badge/TLS_JA3_%2F_JA4_Camo-7D4698?style=for-the-badge&logo=torproject&logoColor=white" alt="TLS JA3 / JA4" />
  <img src="https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white" alt="WireGuard" />
  <img src="https://img.shields.io/badge/Tor_TransProxy-7D4698?style=for-the-badge&logo=torproject&logoColor=white" alt="Tor TransProxy" />
  <img src="https://img.shields.io/badge/Kerberos_%2F_NTLM-00599C?style=for-the-badge&logoColor=white" alt="Kerberos / NTLM" />
  <img src="https://img.shields.io/badge/DNSSEC_%2F_EDNS0-008080?style=for-the-badge&logoColor=white" alt="DNSSEC / EDNS0" />
</p>

</div>

---

## 🛡️ SECURITY ADVISORIES (CVE & GHSA) & PUBLICATIONS

Complete verification ledger, CWE mapping, and release notes: **[byghost.tr/cve/](https://byghost.tr/cve/)**

| Advisory | CVSS | Target | Vulnerability Class & Upstream Fix | Fixed In |
| :--- | :---: | :--- | :--- | :---: |
| **[CVE-2026-115905](https://www.cve.org/CVERecord?id=CVE-2026-115905)** · [`GHSA-m665-v7pm-7grj`](https://github.com/zip-rs/zip2/security/advisories/GHSA-m665-v7pm-7grj) | `10.0` Critical | `zip-rs/zip2` | Parser Differential / Dual-Header Zip Cloaking (`CWE-436`) + `8.x`/`7.x`/`5.x` backports | `v9.0.5` |
| [`GHSA-gfq6-89vx-q4j7`](https://github.com/zip-rs/zip2/security/advisories/GHSA-gfq6-89vx-q4j7) | `9.3` Critical | `zip-rs/zip2` | Hardlink Traversal & Arbitrary File Overwrite in `create_outfile` | `v9.2.2` |
| [`GHSA-cm63-4mhh-887h`](https://github.com/zip-rs/zip2/security/advisories/GHSA-cm63-4mhh-887h) | `9.2` Critical | `zip-rs/zip2` | AES HMAC Authentication Bypass via `ZipFileReader::read_exact` | `v9.2.2` |
| [`GHSA-8p9w-4prr-vvqh`](https://github.com/zip-rs/zip2/security/advisories/GHSA-8p9w-4prr-vvqh) | `8.8` High | `zip-rs/zip2` | O(N²) Quadratic Complexity & Overlapping Files Filter Bypass | `v9.0.3` |
| [`GHSA-x8fh-wpvh-5g8w`](https://github.com/zip-rs/zip2/security/advisories/GHSA-x8fh-wpvh-5g8w) | `8.7` High | `zip-rs/zip2` | Duplicate & Stale Extra Fields (`0x7075` / `0x0001`) Header Consistency & Rename Bypass (`CWE-345`, `CWE-436`) | `v9.9.0` |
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

### 📄 Technical Publication
- **The Evolution of Command-and-Control (C2) Traffic and NDR Blind Spots: Advanced Blue Team Tactics Against Shaped Timing Dynamics**
  - Publication: [byghost.tr/Projects/c2-ndr/](https://byghost.tr/Projects/c2-ndr/) · Zenodo DOI: [10.5281/zenodo.23141650](https://doi.org/10.5281/zenodo.23141650) · Repository: [c2-timing-ndr-blindspots](https://github.com/ByGh00st/c2-timing-ndr-blindspots)

### 🔒 Coordinated Vulnerability Disclosure
- Security Policy: [byghost.tr/.well-known/security.txt](https://byghost.tr/.well-known/security.txt) · Direct Comms: `cybersecurity@byghost.tr` · Proton: `byghost@proton.me`

---

<p align="center">
  <sub><i>"In code we trust, in kernel we reign." — ByGhost Security Architecture</i></sub>
</p>
