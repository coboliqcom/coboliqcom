<!-- =========================================================================
     C HARDENING & BUG HUNTING — COURTESY OF COBOL.IQ / DECODE.IQ IT TEAM
     GitHub Profile : https://github.com/coboliqcom
     LinkedIn       : https://www.linkedin.com/in/coboliq/
     Website        : https://coboliq.com
     AWS Decode.IQ  : https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls
     AWS Cobol.IQ   : https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4
     ========================================================================= -->

<div align="center">

<a href="https://coboliq.com">
  <img src="assets/decodeiq_logo.png" alt="Decode.IQ & Cobol.IQ — Deterministic CodeTruth Engine" width="360" />
</a>

### Stop Migrating Blindly. Start Understanding.

**Deterministic `CodeTruth` Engine for Legacy C/C++ Hardening, EU CRA Compliance, Safe Rust/Go Recompilation, IBM Mainframe COBOL & IBM i RPG Modernization**

*100% Air-Gapped • Zero-LLM • Sub-Second Analysis • `$0` Runtime Royalties*

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kris_.C._(Cobol.IQ_%2F_Decode.IQ)-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/coboliq/)
[![AWS Decode.IQ](https://img.shields.io/badge/AWS_Marketplace-Decode.IQ_($1k%2Fmo)-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls)
[![AWS Cobol.IQ](https://img.shields.io/badge/AWS_Marketplace-Cobol.IQ_($1k%2Fmo)-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4)
[![Website](https://img.shields.io/badge/Portfolio-coboliq.com-009688?style=for-the-badge&logo=googlechrome&logoColor=white)](https://coboliq.com)

</div>

---

> **LIVE on AWS Marketplace — Flat `$1,000/mo` per Air-Gapped Container (Zero Sales Calls, Zero Per-Seat Tax, 100% Output Ownership):**  
> Deploy [Decode.IQ](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) or [Cobol.IQ](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) directly inside your own VPC or air-gapped workstation. Ship, modify, or sell every hardened C/C++ file, Safe Rust crate, Pure Go binary, or Spring Boot module with **$0 runtime royalties** and zero vendor lock-in.  
> **All AWS Marketplace Listings:** [Seller Profile](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok) | **Direct Engineering Contact:** [LinkedIn — Kris .C.](https://www.linkedin.com/in/coboliq/)

---

## Why Engineering Leaders & AppSec Teams Use Decode.IQ / Cobol.IQ

| Enterprise Reality | Deterministic `CodeTruth` Advantage |
|---|---|
| **EU Cyber Resilience Act (CRA) & DORA deadlines** | Automated 35-rule CERT-C / MISRA-C:2023 / CWE audit + **SARIF 2.1.0**, **CycloneDX 1.5 SBOM**, and **EU CRA Annex I** evidence packs in seconds. |
| **Strict Air-Gap / IP Sovereignty** | **Zero-LLM, zero cloud egress.** Runs 100% locally in a single container at **~300,000 LOC/s** across multi-million-line codebases. |
| **Multi-year rewrite risk vs. immediate defense** | **Two paths, one engine:** harden legacy C/C++ **in-place** (100% binary drop-in) OR recompile deterministically into **`#![forbid(unsafe_code)]` Safe Rust** / **Pure Safe Go**. |
| **Mainframe COBOL & IBM i RPG paralysis** | Exact fixed-point arithmetic (`COMP-3` / `PACKED`, zero IEEE-754 drift), bare-metal IBM COBOL 6.5 parity gates (`--strict`), and zero "JOBOL" runtime lock-in. |
| **Supply-chain backdoor & zero-day triage** | Family 6 `CWE-506` implant forensics (**0 false positives across 38.18M LOC of full mainline Linux**) + 3-pass layered triage (`--critical-found`, **99.981% noise cut**) + **CodeTruth Synaptic Topology** outlier radar. |

---

## Live Verified Proof Portfolio (Zero Slideware — Code & Benchmarks Only)

### 1. Linux Kernel & Live CVE Security Research

| Repository | Verified Proof & Benchmarks |
|---|---|
| **[`linux-kernel-38m-loc-full-codetruth-benchmark`](https://github.com/coboliqcom/linux-kernel-38m-loc-full-codetruth-benchmark)** | **100% of Mainline Linux — 38,175,157 LOC** (`64,924` `.c`/`.h` files, `torvalds/linux@5dff0c81`) scanned in **3m 01s** (**210,900 LOC/s**, `0` crashes, `0` LLM tokens, **0** `CWE-506` backdoor FPs). Built-in 3-pass `--critical-found` funnel compressed `398,380` raw findings -> **`75` Layer-3 pure bugs** (**99.981% noise cut** in `0.82s`; redacted benchmark). |
| **[`linux-kernel-9m-loc-codetruth-audit`](https://github.com/coboliqcom/linux-kernel-9m-loc-codetruth-audit)** | **9,480,912 LOC** (`11,635` files) open **Proof of Precision** (`31.67s`, **299,385 LOC/s**): verified live bugs in Intel `i40e` (`CWE-467`, `git apply` patch) & Hirschmann `hellcreek_ptp` (`CWE-134`), plus **5/5** zero-signature outlier hits on historical `CVE-2021-22555` Netfilter `x_tables.c`. |
| **[`linux-kernel-7.3.9-codetruth-patches`](https://github.com/coboliqcom/linux-kernel-7.3.9-codetruth-patches)** | Linux 7.3.9 & mainline HEAD fixes (Intel `i40e` `CWE-467`, `mac80211` `CWE-457`, `hellcreek` `CWE-134`), C99 reproducer & `#![forbid(unsafe_code)]` Safe Rust immunity proofs. |
| **[`cve-2026-111182-orjson-safe-rust`](https://github.com/coboliqcom/cve-2026-111182-orjson-safe-rust)** | Zero-Unsafe (`#![forbid(unsafe_code)]`) Safe Rust JSON engine & deterministic CVE regression suite mitigating **CVE-2026-111182** & **CVE-2026-111186** (`orjson <= 3.13.0`). |
| **[`cve-2026-139281-ipv6-conntrack-safe-rust`](https://github.com/coboliqcom/cve-2026-139281-ipv6-conntrack-safe-rust)** | **CVE-2026-139281 (CVSS 9.1)** — 21-year-old Linux IPv6 `nf_conntrack` stateful firewall bypass: RFC 8200 byte-level PoC, CERT-C `INT31-C` hardened C, and `#![forbid(unsafe_code)]` Safe Rust immunity proof. |
| **[`cve-2026-145930-dirty-wrap-ktls-safe-rust`](https://github.com/coboliqcom/cve-2026-145930-dirty-wrap-ktls-safe-rust)** | **CVE-2026-145930 (Dirty Wrap, CVSS 7.8, Linux kTLS)** — minimal C99 reproduction, `net/tls` audit (`9` files / `7,249` LOC in `104 ms`), and `#![forbid(unsafe_code)]` Safe Rust typestate immunity proof. |
| **[`cve-2026-85091-zlib-safe-rust`](https://github.com/coboliqcom/cve-2026-85091-zlib-safe-rust)** | **CVE-2026-85091** (`zlib <= 1.3.2` `gz_write` heap overflow) — minimal C99 reproduction, hardened C output & `#![forbid(unsafe_code)]` Safe Rust immunity proof. |
| **[`cve-2026-123158-sshole-safe-rust`](https://github.com/coboliqcom/cve-2026-123158-sshole-safe-rust)** | Deterministic `#![forbid(unsafe_code)]` Safe Rust remediation and verification proof for **CVE-2026-123158**. |

### 2. Drop-In Hardened Legacy C / C++ Libraries (In-Place Hardening)

| Repository | Verified Hardening Outcome |
|---|---|
| **[`zlib-hardened-c`](https://github.com/coboliqcom/zlib-hardened-c)** | Drop-in, ABI-compatible hardened C99 fork of `zlib 1.4` — preserves `CVE-2026-85091` fix & adds CERT-C `MEM35`/`MEM34`/`MEM30`/`FIO30`/`EXP33`, UBSan pass + SARIF 2.1.0 + CycloneDX 1.5 SBOM. |
| **[`bzip2-hardened-c`](https://github.com/coboliqcom/bzip2-hardened-c)** | Drop-in, ABI-compatible hardened C99 fork of `bzip2 1.0.8` — eliminates CERT-C `MEM35`, `STR31`, signed shift UB, dangling `free()` & uninitialized stack vars (**6/6** bit-exact tests + SARIF/SBOM). |
| **[`libyaml-hardened-c`](https://github.com/coboliqcom/libyaml-hardened-c)** | Drop-in, ABI-compatible hardened C99 fork of `libyaml 0.2.5` — eliminates DSE-vulnerable token zeroing, UTF-16 shift UB & **84** uninitialized stack vars + ASan/UBSan CI + SARIF/SBOM. |
| **[`cJSON-hardened`](https://github.com/coboliqcom/cJSON-hardened)** | 40,000+ star ANSI C JSON parser — 100% binary drop-in (`v1.7.18-hardened`), eliminated `MEM30` Use-After-Free, `STR31` overflows & `EXP33` stack leaks. **12/12 green CI** (Linux & macOS, ASan/UBSan/Valgrind). |
| **[`lodepng-hardened`](https://github.com/coboliqcom/lodepng-hardened)** | Fixes **CVE-2026-112020** Heap Out-of-Bounds Read + eliminates **156** `EXP33` uninitialized stack variables; 100% tests & fuzz vectors passing. |
| **[`tinycrypt-hardened-c`](https://github.com/coboliqcom/tinycrypt-hardened-c)** | Maintained hardened fork of Intel's archived TinyCrypt — eliminates ISO C99 signed shift UB & uninitialized stack leaks; **9/9 NIST KAT executables passing**. |
| **[`safestringlib-hardened-c`](https://github.com/coboliqcom/safestringlib-hardened-c)** | Maintained hardened fork of Intel's archived Safe String Library — eliminates **86** `CERT-C EXP33` uninitialized stack variables. |
| **[`crypto-algorithms-hardened`](https://github.com/coboliqcom/crypto-algorithms-hardened)** | Hardened fork of B-Con `crypto-algorithms` — fixes 10-year AES-CCM Two-Time Pad flaw + **67** CERT-C memory/UB hazards. |
| **[`tinyxml2-hardened`](https://github.com/coboliqcom/tinyxml2-hardened)** & **[`picojson-hardened`](https://github.com/coboliqcom/picojson-hardened)** | Modern memory-safe C++17/20 drop-in replacements (`std::variant` RAII, `0` manual `new/delete`, **528/528** and **113/113** tests passing). |

### 3. Automated C / C++ -> Safe Rust (`#![forbid(unsafe_code)]`) & Pure Safe Go

| Repository | Target & Verification |
|---|---|
| **[`darpa-tractor`](https://github.com/coboliqcom/darpa-tractor)** | MIT Lincoln Laboratory DARPA TRACTOR corpus — **100% vector parity**, **0 core `unsafe`**, **0 Clippy warnings**. |
| **`apache13-safe-rust`** *(Coming soon)* | Apache 1.3.42 core C-to-Safe-Rust corpus lift — **30/30 modules compiling**, final runtime parity vectors in progress. |
| **[`tinycrypt-safe-rust`](https://github.com/coboliqcom/tinycrypt-safe-rust)** • **[`lodepng-safe-rust`](https://github.com/coboliqcom/lodepng-safe-rust)** • **[`tinyxml2-safe-rust`](https://github.com/coboliqcom/tinyxml2-safe-rust)** • **[`picojson-safe-rust`](https://github.com/coboliqcom/picojson-safe-rust)** | Deterministic Safe Rust (`no_std` / `#![forbid(unsafe_code)]`) ports synthesized from legacy C/C++. |
| **[`smaz-pure-safe-go`](https://github.com/coboliqcom/smaz-pure-safe-go)** & **[`tinyxml2-pure-safe-go`](https://github.com/coboliqcom/tinyxml2-pure-safe-go)** | **100% Pure Safe Go** — Zero CGo, Zero `unsafe`, **`0 B/op`, `0 allocs/op`**. |

### 4. Mainframe COBOL, IBM z/OS & Enterprise Modernization

| Repository | Enterprise Proof |
|---|---|
| **[`nist-ccvs85-modernization-benchmark`](https://github.com/coboliqcom/nist-ccvs85-modernization-benchmark)** | **459 NIST CCVS85** COBOL benchmark programs lifted into Clean Spring Boot 3 & Safe Rust — **100% behavioral parity, 0 stubs, zero JOBOL**. |
| **[`esrd-pricer-cobol65-verified`](https://github.com/coboliqcom/esrd-pricer-cobol65-verified)** | CMS Medicare ESRD PPS Pricer compiled bare-metal on **IBM Enterprise COBOL 6.5.0** with full forensic anatomy. |
| **[`studio`](https://github.com/coboliqcom/studio)** | CobolIQ Spreadsheet Studio (Tauri / WASM) — high-speed in-memory multi-sheet mainframe `CodeTruth` grid. |
| **`sovereign-sap-mock`** *(Private preview)* | Sovereign SAP BAPI & RAP Gateway synthesized in FastAPI + Pydantic V2. |
| **[`king-cobol-nuke-the-cloud`](https://github.com/coboliqcom/king-cobol-nuke-the-cloud)** | [Play Live](https://coboliqcom.github.io/king-cobol-nuke-the-cloud/) — pure single-file HTML5 arcade built for mainframe ops (survive `03:00 AM` `S0C7` / `S0C4` / `U4038` ABENDs). |

---

## Request Open-Source C / C++ Hardening or Safe Rust Lift

Maintain or depend on a public open-source **C / C++** repository? Nominate it for deterministic hardening or a memory-safe Rust port:

- **Submit via Web Form (Repository URL + Notification Email):** [coboliq.com/request](https://coboliq.com/request)
- **Processing Cadence:** We aim to cover 100% of feasible public C / C++ requests; the open-source queue is batch-processed **twice a week** (single email notification when PR / repo links are live).
- **What Happens Next:**
  - **Option A — Surgical C / C++ Hardening PR Upstream:** targeted security/safety fixes submitted as reviewable PRs directly to the original upstream repository.
  - **Option B — Clean Safe Rust Lift (`#![forbid(unsafe_code)]`):** deterministic Rust rewrite published publicly under [`github.com/coboliqcom`](https://github.com/coboliqcom) with KAT/test-vector parity.
- **Direct / Quiet Enterprise Nominations:** [contact@coboliq.com](mailto:contact@coboliq.com) or LinkedIn DM at [linkedin.com/in/coboliq](https://www.linkedin.com/in/coboliq/).

---

## Deploy Now or Talk Directly to Engineering

- **Launch Decode.IQ on AWS Marketplace (`$1,000/mo` Air-Gapped Container):** [aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls)
- **Launch Cobol.IQ on AWS Marketplace (`$1,000/mo` Flat Air-Gapped Container):** [aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4)
- **Try Cobol.IQ Pay-As-You-Go (`$10/hr` Flexible AWS Container):** [aws.amazon.com/marketplace/pp/prodview-6mdoygzfu6py2](https://aws.amazon.com/marketplace/pp/prodview-6mdoygzfu6py2)
- **Connect with Kris .C. on LinkedIn (Audits, PoCs, OEM / Enterprise Licensing):** [linkedin.com/in/coboliq](https://www.linkedin.com/in/coboliq/)
- **Full Product Portfolio & Documentation:** [coboliq.com](https://coboliq.com)

<div align="center">

<sub>**C Hardening & Bug Hunting — Courtesy of Cobol.IQ / Decode.IQ IT Team**</sub>

</div>
