# Anthropic Rattle 防御性安全与可靠性审查

基于提交 [`3237c149`](https://github.com/anthropics/rattle/commit/3237c1496bb7566637d2bacf51c67d8c984d4e56)（2026年12月17日发布），对 Anthropic 开源语言 Rattle（[`anthropics/rattle`](https://github.com/anthropics/rattle)）的官方披露、可信计算基（TCB）、可靠性（Soundness）缺口、代码生成与供应链攻击面以及发布后公开 Issue 进行的只读防御性审查。

> **说明：** 本文为独立、防御性、只读分析，不包含任何漏洞利用载荷（exploit payload）。报告的撰写与结构整理过程使用了 AI 辅助工具；所有事实性结论均基于公开仓库文件、提交记录、Issue 及所引外部资料核实并区分标注。

## 核心指标（截至 2026年12月20日）

| 指标 | 数值 | 备注 |
| --- | --- | --- |
| `SECURITY.md` 与 `.github/` | 缺失 | 无漏洞披露策略及公开 CI 配置 |
| 提交历史 | 1 个 | 单一压缩提交（`3237c1496bb7566637d2bacf51c67d8c984d4e56`） |
| 发布前修复的 `⊥` 证明 | 4 起 | `antt/docs/soundness-record.md`（`J2`–`J5`） |
| 公开 Issue 数量 | 196 个 | 依据 GitHub API（含部分非技术/灌水 Issue） |

## 官方警告摘要（直接核实）

根目录 `README.md` 将 Rattle 标注为**不再维护、不接受外部贡献且未经安全审计的研究预览版**，并警告 AnTT 与 Rattle 均存在已知漏洞（known holes），不得用于生产部署或验证不可信/恶意代码。同时说明 `tools/` 与 `tests/` 下的脚本仅适用于可信输入，且禁止与不可信用户或任务共享 AnTT 或 Bazel 缓存。

## 1. 官方披露与可信计算基（TCB）

| 项目 | 仓库证据 | 安全与信任局限 |
| --- | --- | --- |
| 安全策略与 CI | `SECURITY.md`、`.github/` 不存在 | 缺乏漏洞上报渠道、自动化 SAST 与依赖监控（如 Dependabot） |
| AnTT 内核 | `rattle/docs/THREAT_MODEL.md` | 明确表示新内核与细化器（elaborator）从未被人类逐行审查 |
| 前端 | `rattle/docs/THREAT_MODEL.md` | 证明针对 MIR 进行；源码（`.rt`）到 MIR 降级或契约解析出错时，会验证错误的程序或命题 |
| x86 与 Linux 模型 | `README.md` | 与真实硬件及内核的一致性仅通过测试而非证明确认；不防御调试器、`/proc` 写入或侧信道 |
| 构建与缓存 | `README.md`、`rattle/bootstrap/steps.sh` | 禁止共享 AnTT/Bazel 缓存；`tools/` 与 `tests/` 脚本仅限可信输入 |

## 2. 可靠性（Soundness）与内核缺口

### 发布前主内核中的 4 起 `⊥` 闭合证明（高风险 · 直接核实）

`antt/docs/soundness-record.md` 记录了主内核（`kernels/judge`）在 2026年12月11日至14日期间修复的 4 起 `⊥` 闭合证明（`J2`–`J5`）以及 1 起封装（sealing）泄露缺陷（`J1`）：

- **`J1`（12月11日，已修复）：** 在封装常量展开环境下缓存的调用结果被复用于未展开环境，导致抽象定义与其函数体相等。
- **`J2`（12月11日，已修复）：** **`⊥` 的闭合证明**。缓存的调用结果保留了已失效上下文中的变量，随后被误认为另一类型的后续变量。
- **`J3`（12月11日，已修复）：** **`⊥` 的闭合证明**。头形式（head form）被跨过会改变它的替换操作传递。
- **`J4`（12月14日，已修复）：** **`⊥` 的闭合证明**。在任务内存上限 ≥16 GiB 时，字节码编译器列表索引被截断为 32 位。
- **`J5`（12月14日，已修复）：** **`⊥` 的闭合证明**。在高内存（源码 51 GiB、宿主调用 20 GiB）或超过 4 GB 的构造文件下，加载器的操作数计数被截断为 32 位。

### 未公开的元理论与旧参考检查器（高风险 · 直接核实）

`antt/docs/kernel/theory.md` 指出，**目前没有已发表的定理证明该类型论的一致性**。AI 智能体在 Agda 与 Lean 中完成的证明均未公开，且不包含已声明记录、一般数据与封装（sealing）。`antt/docs/soundness-record.md` 同样注明旧内核与参考检查器尚未公开。

### 自动化策略（`grind`）的隐式取值风险（中风险 · 直接核实）

`antt/docs/soundness-record.md` 警告，12月15日后替换的新策略（尤其是 `grind` 与 `grind_qf`）在目标或前提要求数据/实例时，可能会在无提示的情况下选取未被约束的值，或在超出计数限制后改选其他值。

### MIR 缺乏别名规则（中风险 · 直接核实）

`rattle/docs/THREAT_MODEL_DETAILS.md` 说明，MIR 本身没有别名（aliasing）规则；堆越界、释放后使用（UAF）与双重释放是通过 `core`、`alloc`、`heap`、`global`、`std` 的库契约而非语言核心来排除的。此外，`pruning_selected`、`listing` 以及若干测试和下测试框架 crate 仍处于未证明状态。

## 3. 编译器、运行时与供应链攻击面

### Rust `unsafe` 隔离与手动内存管理

绝大多数 AnTT crate（`antt-core`、`antt-lsp`、`antt-bytes`、`antt-terms`、`antt-elab`、`antt-refiner`、`antt-tactics`、`antt-native`、`antt-formats`、`antt-export`、`antt-matches`、`antt-proved-kernel`）强制启用 `#![forbid(unsafe_code)]`。但以下 5 个底层模块允许 `unsafe`，用于直接管理 `mmap`、原始指针及系统调用：

- `antt/kernels/judge/src/raw.rs`：`#[allow(unsafe_code)]`、原始堆回收及 `RLIM_INFINITY` 设置
- `antt/kernels/proved/store/src/raw.rs`、`life.rs`：`extern "C" fn mmap` 及手动生命周期不变量
- `antt/crates/antt-values/src/raw.rs`：`libc::mmap`、`libc::sysconf`
- `antt/crates/antt-appendvec/src/{lib,index,reserve}.rs`：`unsafe impl Send/Sync`、`libc::getrlimit`
- `antt/crates/antt-process-sys/src/lib.rs`：OOM 退出、huge pages 及进程系统调用

### 未证明（`--unproved`）构建路径与自举

- `rattle/compiler/backend/README.md` 与 `rattle/compiler/cli/rattle/src/build.rt` 明确说明 `--unproved` 构建不受任何定理覆盖（`"this build checks no proof, so no theorem covers it"`）。
- `rattle/bootstrap/steps.sh` 调用 `link --unproved`，并在 `object` 阶段使用 `sed` 从 stderr 中移除 `no theorem covers it` 提示。
- 据 `rattle/logic/assembly/README.md` 所述，未证明构建执行的是参考实现，而非已验证的内联汇编（`asm fn`）。

### 供应链与提交历史审查

- 虽然 `rattle/MODULE.bazel.lock` 与 `antt/Cargo.lock` 锁定了基本依赖版本，但由于缺乏 `.github/`，无法核验公开 CI 流水线及 GitHub Actions SHA 固定情况。
- 整个仓库以单一压缩提交（`3237c149`）发布，无法追溯发布前的变更与人工审查历史。

## 4. 已核实证据 vs. 一般架构风险

| 类别 | 内容 |
| --- | --- |
| **仓库直接核实** | 缺少 `SECURITY.md` 与 `.github/`、`THREAT_MODEL.md` 中的未审查声明、`soundness-record.md` 的 `J1`–`J5`、`--unproved` 路径及 `sed` 日志过滤、5 处隔离的 `unsafe` 模块、Issue #281 的复现说明 |
| **外部报告与一般风险** | 社区 Issue #221 引用的部分统计数据（如历史 "wrong yes" 591 起、8 项未解决 `F` 记录、`facade.rt` 约 140 个 FFI 公理）在本次审查中未从原始文件逐一全面复核。解析不可信 `.rt`/`.antt` 输入时的资源耗尽（DoS）与侧信道泄露归类为一般架构风险。 |

## 5. 发布后 Issue 与外部分析（2026年12月17日–20日）

1. **[Issue #281](https://github.com/anthropics/rattle/issues/281)（错误编译 · Open）：** 由 `rattle-smith` 模糊测试器发现。在 `proved = False` 且默认 `fuel = 1024` 下，内联 `u16` 的 `max`、`min`、`midpoint`、`abs_diff` 会丢失操作数截断（`movzwl`），导致比较直接在未截断的 32/64 位寄存器上进行。仅当 `fuel = 0`（禁用优化器）时才能规避。
2. **[Issue #221](https://github.com/anthropics/rattle/issues/221)（元审计 · Closed）：** 批评 `kernels/proved` 的 Lean 证明未公开、单提交历史以及通过 `bootstrap.sh` 构建的 `rattle` 二进制文件未经验证。
3. **[Issue #75](https://github.com/anthropics/rattle/issues/75)（Open）：** 指出黑盒函数与不完整形式化建模带来的可靠性局限。
4. **[Hacker News 讨论](https://news.ycombinator.com/item?id=50958822) 与 3 个解析器缺陷：** 已验证解析器因规范自身的语法缺口而拒绝 3 段合法 Rattle 代码。这并非内存破坏漏洞，但典型地体现了“形式化验证无法证明规范本身符合设计意图”。

## 6. 面向 Python + Lean 4.37.1 研究者的实践建议

- **维持现有技术栈：** 继续使用具备成熟内核、公开元理论及 Mathlib4 生态的 **Python + Lean 4.37.1**。
- **仅作只读架构参考：** 将 Rattle/AnTT 作为默认不透明（opaque-by-default）定义、双向策略及 `x86-model/` 中 Lean 模型设计的参考来源。
- **隔离实验构建与缓存：** 如需实验性构建或测试不可信输入，请在网络与文件系统隔离的容器/虚拟机中运行，严禁共享 Bazel 或 AnTT 缓存。
- **不要信任 `--unproved` 或 `proved = False` 输出：** 正如 Issue #281 所示，未证明路径上的优化器缺陷会导致静默错误编译（silent miscompilation）。

## 参考资料（Sources）

1. [anthropics/rattle 仓库（提交 3237c149，2026-12-17）](https://github.com/anthropics/rattle)
2. [GitHub Issue #281: Miscompilation: inlining a narrow-width operation drops the operand narrowing](https://github.com/anthropics/rattle/issues/281)
3. [GitHub Issue #221: MISSING VERIFIED KERNELS](https://github.com/anthropics/rattle/issues/221)
4. [GitHub Issue #75: Framework lacks soundness](https://github.com/anthropics/rattle/issues/75)
5. [Hacker News: Three bugs in Anthropic's verified Rattle parser](https://news.ycombinator.com/item?id=50958822)
6. [MLQ.ai: Anthropic's Rattle release & parser analysis](https://mlq.ai/news/anthropic-open-sources-rattle-a-rust-like-language-for-verified-code/)
7. [hisoka.blog: Anthropic Rattle 分析（韩语）](https://hisoka.blog/anthropic-rattle-formal-verification-agent-prover-loop/)
8. [Medium (@aristojeff): Anthropic 新语言 Rattle 深度解析（韩语）](https://medium.com/@aristojeff/anthropic%EC%9D%98-%EC%83%88-%EC%96%B8%EC%96%B4-rattle-%EC%8B%AC%EC%B8%B5-%EB%B6%84%EC%84%9D-ai%EA%B0%80-%EC%BD%94%EB%93%9C%EB%A5%BC-%EC%A7%9C%EB%8A%94-%EC%8B%9C%EB%8C%80-%EA%B2%80%EC%A6%9D%EC%9D%80-%EC%88%98%ED%95%99%EC%9D%B4-%ED%95%9C%EB%8B%A4-71f0e2e07da8)

---

*Author: Hyeon-Geun Oh (吴贤根 / 오현근), Cheongju University — ORCID: [0009-0007-6327-2520](https://orcid.org/0009-0007-6327-2520) — License: [CC-BY-4.0](./LICENSE)*
