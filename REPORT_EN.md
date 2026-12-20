# Anthropic Rattle Defensive Security & Soundness Review

A read-only defensive review of official disclosures, the Trusted Computing Base (TCB), soundness gaps, codegen and supply-chain attack surfaces, and post-release issues for Anthropic's Rattle language ([`anthropics/rattle`](https://github.com/anthropics/rattle)) at commit [`3237c149`](https://github.com/anthropics/rattle/commit/3237c1496bb7566637d2bacf51c67d8c984d4e56) (released December 17, 2026).

> **Note:** This is an independent, defensive, read-only analysis and contains no exploit payloads. AI-assisted tooling was used to help draft and structure this report; factual claims are verified against public repository files, commits, issues, and cited external references.

## Key Metrics (as of December 20, 2026)

| Metric | Value | Notes |
| --- | --- | --- |
| `SECURITY.md` and `.github/` | Absent | No vulnerability disclosure policy or public CI configuration |
| Commit history | 1 | Single squashed commit (`3237c1496bb7566637d2bacf51c67d8c984d4e56`) |
| Pre-release fixed proofs of `⊥` | 4 | `antt/docs/soundness-record.md` (`J2`–`J5`) |
| Open issues | 196 | Per GitHub API (includes non-technical/spam issues) |

## Summary of Official Warnings (Directly Verified)

The root `README.md` labels Rattle an **unmaintained research preview that is not accepting contributions and is not security audited**, warning that both AnTT and Rattle have known holes and should not be used for production deployment or verification of untrusted or malicious code. It also states that scripts under `tools/` and `tests/` are for trusted input only, and warns against sharing AnTT or Bazel caches with untrusted users or jobs.

## 1. Official Disclosures and Trusted Computing Base (TCB)

| Area | Repository Evidence | Security & Trust Limitation |
| --- | --- | --- |
| Security policy & CI | `SECURITY.md`, `.github/` absent | No vulnerability reporting channel, automated SAST, or dependency monitoring (e.g., Dependabot) |
| AnTT kernel | `rattle/docs/THREAT_MODEL.md` | Explicitly notes that the new kernel and elaborator have not been read line by line by a human |
| Frontend | `rattle/docs/THREAT_MODEL.md` | Proofs apply to MIR; bugs in lowering source (`.rt`) to MIR or reading contracts mean verifying the wrong program or statement |
| x86 & Linux model | `README.md` | Correspondence with real hardware and kernels is tested, not proved; no protection against debuggers, `/proc` memory writes, or side channels |
| Build & cache | `README.md`, `rattle/bootstrap/steps.sh` | Do not share AnTT/Bazel caches; scripts under `tools/` and `tests/` are for trusted input only |

## 2. Soundness and Kernel Gaps

### Four Closed Proofs of `⊥` in the Main Kernel Before Release (High Risk · Directly Verified)

`antt/docs/soundness-record.md` documents four closed proofs of `⊥` (`J2`–`J5`) fixed between December 11 and December 14, 2026, in the main kernel (`kernels/judge`), alongside a sealing-related leak (`J1`):

- **`J1` (Dec 11, Fixed):** Cached call results obtained where a sealed constant unfolds were reused where it does not, causing an abstract definition to equal its body.
- **`J2` (Dec 11, Fixed):** **Closed proof of `⊥`.** A cached call result retained a variable from a discarded context, which was then mistaken for a later variable of a different type.
- **`J3` (Dec 11, Fixed):** **Closed proof of `⊥`.** A head form was carried across a substitution that changes it.
- **`J4` (Dec 14, Fixed):** **Closed proof of `⊥`.** With a task memory limit of 16 GiB or more, an index in the bytecode compiler's lists was truncated to 32 bits.
- **`J5` (Dec 14, Fixed):** **Closed proof of `⊥`.** Under high memory (51 GiB from source, 20 GiB via host calls) or crafted files exceeding 4 GB, the loader's operand count was truncated to 32 bits.

### Unpublished Metatheory and Reference Checker (High Risk · Directly Verified)

`antt/docs/kernel/theory.md` states that **no published theorem establishes the consistency of the type theory**. Agent-produced proofs in Agda and Lean are unpublished and omit declared records, general data, and sealing. `antt/docs/soundness-record.md` likewise states that the previous kernel and reference checker are unpublished.

### Implicit Value Selection in Automated Tactics (`grind`) (Medium Risk · Directly Verified)

`antt/docs/soundness-record.md` warns that tactics replaced after December 15—most notably `grind` and `grind_qf`—can silently pick an unconstrained value or substitute another value past a limit when a goal or premise asks for data or an instance.

### Absence of Aliasing Rules in MIR (Medium Risk · Directly Verified)

`rattle/docs/THREAT_MODEL_DETAILS.md` explains that MIR has no built-in aliasing rules; out-of-bounds heap accesses, use-after-free, and double-free bugs are ruled out by the contracts of `core`, `alloc`, `heap`, `global`, and `std` rather than the language core. In addition, `pruning_selected`, `listing`, and several test/harness crates remain unproved.

## 3. Compiler, Runtime, and Supply-Chain Attack Surface

### Rust `unsafe` Isolation and Manual Memory Management

Most AnTT crates (`antt-core`, `antt-lsp`, `antt-bytes`, `antt-terms`, `antt-elab`, `antt-refiner`, `antt-tactics`, `antt-native`, `antt-formats`, `antt-export`, `antt-matches`, `antt-proved-kernel`) enforce `#![forbid(unsafe_code)]`. However, five low-level areas allow `unsafe` to manage raw `mmap` arenas, pointers, and syscalls:

- `antt/kernels/judge/src/raw.rs`: `#[allow(unsafe_code)]`, raw heap recycling, and `RLIM_INFINITY` adjustment
- `antt/kernels/proved/store/src/raw.rs`, `life.rs`: `extern "C" fn mmap` and manual lifetime invariants
- `antt/crates/antt-values/src/raw.rs`: `libc::mmap`, `libc::sysconf`
- `antt/crates/antt-appendvec/src/{lib,index,reserve}.rs`: `unsafe impl Send/Sync`, `libc::getrlimit`
- `antt/crates/antt-process-sys/src/lib.rs`: OOM exit, huge pages, and process syscalls

### Unproved (`--unproved`) Build Paths and Bootstrapping

- `rattle/compiler/backend/README.md` and `rattle/compiler/cli/rattle/src/build.rt` state explicitly that `--unproved` builds carry no theorems (`"this build checks no proof, so no theorem covers it"`).
- `rattle/bootstrap/steps.sh` invokes `link --unproved` and strips `no theorem covers it` from the `object` step's stderr using `sed`.
- According to `rattle/logic/assembly/README.md`, unproved builds execute reference implementations instead of verified inline assembly (`asm fn`).

### Supply-Chain and History Posture

- While `rattle/MODULE.bazel.lock` and `antt/Cargo.lock` pin dependency versions, the absence of `.github/` prevents verification of public CI pipelines or GitHub Actions SHA pinning.
- The entire repository was released as a single squashed commit (`3237c149`), making pre-release code review and authorship history impossible to inspect.

## 4. Verified Evidence vs. General Architectural Risks

| Category | Details |
| --- | --- |
| **Directly verified in repo** | Absence of `SECURITY.md` and `.github/`, `THREAT_MODEL.md` unreviewed-kernel disclosure, `J1`–`J5` in `soundness-record.md`, `--unproved` paths and `sed` stderr filtering, 5 isolated `unsafe` areas, and the reproduction description in Issue #281 |
| **External reports & general risks** | Certain statistics cited in community Issue #221 (e.g., 591 historical "wrong yeses", 8 open `F` rows, ~140 FFI axioms in `facade.rt`) were not independently re-verified in full from raw files during this review. Memory/time exhaustion (DoS) when parsing untrusted `.rt`/`.antt` inputs and side-channel leakage are classified as general architectural risks. |

## 5. Post-Release Issues and External Write-Ups (Dec 17–20, 2026)

1. **[Issue #281](https://github.com/anthropics/rattle/issues/281) (Miscompilation · Open):** Discovered by the `rattle-smith` fuzzer. Under `proved = False` and the default `fuel = 1024`, inlining `u16` `max`, `min`, `midpoint`, and `abs_diff` drops operand narrowing (`movzwl`), causing comparisons to run on un-narrowed 32/64-bit registers. Only setting `fuel = 0` (disabling the optimizer) avoids the bug.
2. **[Issue #221](https://github.com/anthropics/rattle/issues/221) (Meta-audit · Closed):** Criticizes the unpublished Lean proof for `kernels/proved`, the single-commit history, and the fact that the `rattle` binary built via `bootstrap.sh` is unverified.
3. **[Issue #75](https://github.com/anthropics/rattle/issues/75) (Open):** Raises soundness concerns regarding closed-box functions and incomplete formal modeling.
4. **[Hacker News discussion](https://news.ycombinator.com/item?id=50958822) & 3 parser bugs:** Three valid Rattle inputs rejected by the verified parser due to grammar gaps in the specification itself—not a memory-corruption vulnerability, but a textbook illustration that formal verification cannot prove a specification matches its authors' intent.

## 6. Practical Recommendations for Python + Lean 4.37.1 Researchers

- **Retain your current stack:** Keep **Python + Lean 4.37.1**, which offers a mature kernel, public metatheory, and the Mathlib4 ecosystem.
- **Treat Rattle/AnTT as read-only design references:** Borrow ideas such as opaque-by-default definitions, bidirectional tactics, and the Lean models in `x86-model/`, rather than adopting the toolchain.
- **Isolate experimental builds and caches:** If experimenting with builds or untrusted inputs, run inside isolated containers/VMs with restricted network and filesystem access, and never share Bazel or AnTT caches.
- **Do not trust `--unproved` or `proved = False` outputs:** As Issue #281 illustrates, optimizer defects on unproved paths can cause silent miscompilations.

## Sources

1. [anthropics/rattle repository (commit 3237c149, Dec 17, 2026)](https://github.com/anthropics/rattle)
2. [GitHub Issue #281: Miscompilation: inlining a narrow-width operation drops the operand narrowing](https://github.com/anthropics/rattle/issues/281)
3. [GitHub Issue #221: MISSING VERIFIED KERNELS](https://github.com/anthropics/rattle/issues/221)
4. [GitHub Issue #75: Framework lacks soundness](https://github.com/anthropics/rattle/issues/75)
5. [Hacker News: Three bugs in Anthropic's verified Rattle parser](https://news.ycombinator.com/item?id=50958822)
6. [MLQ.ai: Anthropic's Rattle release & parser analysis](https://mlq.ai/news/anthropic-open-sources-rattle-a-rust-like-language-for-verified-code/)
7. [hisoka.blog: Anthropic Rattle analysis (Korean)](https://hisoka.blog/anthropic-rattle-formal-verification-agent-prover-loop/)
8. [Medium (@aristojeff): Deep dive into Anthropic's Rattle (Korean)](https://medium.com/@aristojeff/anthropic%EC%9D%98-%EC%83%88-%EC%96%B8%EC%96%B4-rattle-%EC%8B%AC%EC%B8%B5-%EB%B6%84%EC%84%9D-ai%EA%B0%80-%EC%BD%94%EB%93%9C%EB%A5%BC-%EC%A7%9C%EB%8A%94-%EC%8B%9C%EB%8C%80-%EA%B2%80%EC%A6%9D%EC%9D%80-%EC%88%98%ED%95%99%EC%9D%B4-%ED%95%9C%EB%8B%A4-71f0e2e07da8)

---

*Author: Hyeon-Geun Oh, Cheongju University — ORCID: [0009-0007-6327-2520](https://orcid.org/0009-0007-6327-2520) — License: [CC-BY-4.0](./LICENSE)*
