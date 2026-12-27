# Hi, I'm `liujunnbb-star`

Building **deterministic, offline-first guardrail tools, GitHub Actions, and agent skills** for AI agent safety, coding-agent scope boundaries, and reproducible academic research workflows.

> **4 Live Interactive Sites:** [ConsentDiff Workbench](https://liujunnbb-star.github.io/ConsentDiff/) · [PatchFence Workbench](https://liujunnbb-star.github.io/PatchFence/) · [PaperGate Workbench](https://liujunnbb-star.github.io/PaperGate/) · [AgentSkills 38-Skill Catalog](https://liujunnbb-star.github.io/AgentSkills/)

---

## Featured Open-Source Projects (Offline Guardrail Trio)

### 1. [ConsentDiff v0.5.1](https://github.com/liujunnbb-star/ConsentDiff) — Guard What Agents Execute

[![CI](https://github.com/liujunnbb-star/ConsentDiff/actions/workflows/ci.yml/badge.svg)](https://github.com/liujunnbb-star/ConsentDiff/actions/workflows/ci.yml)
[![Workbench](https://img.shields.io/badge/Live-Offline%20Workbench-0b6158)](https://liujunnbb-star.github.io/ConsentDiff/)

- **Approval-Drift Trace Auditor**: compare before/after agent traces against structured `approve` / `revoke` / `call` events (`0` clean / `1` regression / `2` error) with privacy-preserving text, JSON, `--markdown`, and script-free HTML reports.
- **Multi-Framework Ready**: zero-dependency adapters for **OpenAI**, **Anthropic**, and **MCP**, LangGraph `interrupt()` demo, 120-item bilingual `ConsentBench`, PEP 621 `pip install .`, GitHub Action, and `$consent-diff`.

### 2. [PatchFence v0.3.0](https://github.com/liujunnbb-star/PatchFence) — Guard What Coding Agents Edit

[![CI](https://github.com/liujunnbb-star/PatchFence/actions/workflows/ci.yml/badge.svg)](https://github.com/liujunnbb-star/PatchFence/actions/workflows/ci.yml)
[![Workbench](https://img.shields.io/badge/Live-Offline%20Workbench-0b6158)](https://liujunnbb-star.github.io/PatchFence/)

- **Unified-Diff Scope, Test-Integrity & SARIF 2.1.0 Gate**: drop into PR CI via `uses: liujunnbb-star/PatchFence@v0.3.0`, attach locally as a **`pre-commit`** hook (`--staged`), or emit **SARIF 2.1.0** for GitHub Code Scanning to catch out-of-scope edits, CI tampering, **deleted test assertions or injected skip markers**, added secrets, and diff budgets.

### 3. [PaperGate v0.1.0](https://github.com/liujunnbb-star/PaperGate) — Guard What Researchers Submit

[![CI](https://github.com/liujunnbb-star/PaperGate/actions/workflows/ci.yml/badge.svg)](https://github.com/liujunnbb-star/PaperGate/actions/workflows/ci.yml)
[![Workbench](https://img.shields.io/badge/Live-Offline%20Workbench-0b6158)](https://liujunnbb-star.github.io/PaperGate/)

- **All-in-One Offline LaTeX Pre-Submission Gate**: single CLI & GitHub Action auditing **double-blind anonymity leaks**, **BibTeX/citation integrity**, **table-to-CSV metric drift & bold direction**, **missing figure assets/captions/refs**, **placeholders & overclaims**, and **bundle secret hygiene** — with 4 venue presets, SARIF 2.1.0, offline 5-scenario workbench, and `$paper-gate`.

### 4 Reusable GitHub Actions & Local Hooks (All CI-Dogfooded)

| Action / Hook | One-Line Usage | Purpose |
|---|---|---|
| **PatchFence Action + `pre-commit`** | `uses: liujunnbb-star/PatchFence@v0.3.0` | Diff scope, test-integrity, secret & SARIF 2.1.0 gate |
| **ConsentDiff Action** | `uses: liujunnbb-star/ConsentDiff@v0.5.1` | Trace approval-drift gate with `$GITHUB_STEP_SUMMARY` Markdown |
| **PaperGate Action** | `uses: liujunnbb-star/PaperGate@v0.1.0` | LaTeX double-blind, BibTeX, CSV table & figure SARIF gate |
| **SkillLint Action** | `uses: liujunnbb-star/SkillLint@v0.2.0` | Single-repo (`audit`) & portfolio (`sweep`) agent-skill linter |

---

## [AgentSkills](https://github.com/liujunnbb-star/AgentSkills) — 38 Deterministic Skills for Coding Agents

[![Verify Hub](https://github.com/liujunnbb-star/AgentSkills/actions/workflows/verify.yml/badge.svg)](https://github.com/liujunnbb-star/AgentSkills/actions/workflows/verify.yml)
[![Catalog](https://img.shields.io/badge/Live-Interactive%20Catalog-0b6158)](https://liujunnbb-star.github.io/AgentSkills/)
[![Tests](https://img.shields.io/badge/Unit%20Tests-759%20passing-2e7d32)](https://github.com/liujunnbb-star/AgentSkills)

Browse, search, and compose custom install commands on the **[Interactive Catalog](https://liujunnbb-star.github.io/AgentSkills/)**, or install directly for **Codex** / **Claude Code**:

```sh
git clone https://github.com/liujunnbb-star/AgentSkills.git && cd AgentSkills
bash scripts/install.sh --category agent-engineering   # Linux / macOS
# .\scripts\install.ps1 -Category agent-engineering    # Windows PowerShell
```

| Track | Included Skills | Focus |
|---|---|---|
| **AI Agent Safety & Eval (6)** | [ConsentDiff](https://github.com/liujunnbb-star/ConsentDiff) · [PatchFence](https://github.com/liujunnbb-star/PatchFence) · [PromptDiff](https://github.com/liujunnbb-star/PromptDiff) · [MCPAudit](https://github.com/liujunnbb-star/MCPAudit) · [TraceSlice](https://github.com/liujunnbb-star/TraceSlice) · [CostGuard](https://github.com/liujunnbb-star/CostGuard) | Approval drift, diff/SARIF guardrails, prompt regressions, MCP schemas, trace redaction, token budgets |
| **Manuscript & Submission (8)** | [PaperGate](https://github.com/liujunnbb-star/PaperGate) · [PaperMetric](https://github.com/liujunnbb-star/PaperMetric) · [CiteGuard](https://github.com/liujunnbb-star/CiteGuard) · [TableForge](https://github.com/liujunnbb-star/TableForge) · [BlindCheck](https://github.com/liujunnbb-star/BlindCheck) · [FigureLedger](https://github.com/liujunnbb-star/FigureLedger) · [ClaimShield](https://github.com/liujunnbb-star/ClaimShield) · [Rebuttal](https://github.com/liujunnbb-star/Rebuttal) | All-in-one submission gate, numbers, BibTeX, booktabs, double-blind leaks, figures, claims, rebuttals |
| **Experiments & Data (9)** | [RunLens](https://github.com/liujunnbb-star/RunLens) · [AblationPlan](https://github.com/liujunnbb-star/AblationPlan) · [DataCard](https://github.com/liujunnbb-star/DataCard) · [DatasetDiff](https://github.com/liujunnbb-star/DatasetDiff) · [LeakGuard](https://github.com/liujunnbb-star/LeakGuard) · [RunLedger](https://github.com/liujunnbb-star/RunLedger) · [LogTriage](https://github.com/liujunnbb-star/LogTriage) · [ReproCheck](https://github.com/liujunnbb-star/ReproCheck) · [EnvAudit](https://github.com/liujunnbb-star/EnvAudit) | Multi-seed CIs, ablations, data cards, dataset drift, leakage, provenance, logs, deps & release hygiene |
| **Literature, Grants & Patents (3)** | [LitMatrix](https://github.com/liujunnbb-star/LitMatrix) · [GrantCheck](https://github.com/liujunnbb-star/GrantCheck) · [ClaimCraft](https://github.com/liujunnbb-star/ClaimCraft) | Literature matrices, grant budget/milestone audits, Chinese patent claim formal checks |
| **Writing, Slides & Meetings (3)** | [PlainTalk](https://github.com/liujunnbb-star/PlainTalk) · [DeckForge](https://github.com/liujunnbb-star/DeckForge) · [MeetingMiner](https://github.com/liujunnbb-star/MeetingMiner) | Plain-language prose, pure-stdlib OOXML `.pptx` builder, meeting action extraction |
| **DevOps, Infra & Skill QA (9)** | [VersionSweep](https://github.com/liujunnbb-star/VersionSweep) · [WinAdapt](https://github.com/liujunnbb-star/WinAdapt) · [ProgressPulse](https://github.com/liujunnbb-star/ProgressPulse) · [SkillLint](https://github.com/liujunnbb-star/SkillLint) · [ReleaseCheck](https://github.com/liujunnbb-star/ReleaseCheck) · [DocSync](https://github.com/liujunnbb-star/DocSync) · [ConfigDiff](https://github.com/liujunnbb-star/ConfigDiff) · [DockerAudit](https://github.com/liujunnbb-star/DockerAudit) · [SQLGuard](https://github.com/liujunnbb-star/SQLGuard) | Versioning, PowerShell, task pulse, skill lint/sweep, release/doc/config QA, Dockerfile & SQL guards |

---

## Engineering Standards

- **Deterministic over guesswork**: scripts compute exact diffs, SARIF reports, statistics, schema/SQL/Docker checks; agents interpret and assist.
- **Offline & zero runtime bloat**: Python standard library only; never executes target repo code.
- **Privacy by default**: all published demos are synthetic; reports stay local.
- **Verified continuously**: cross-platform tests (Windows + Linux + GitHub Actions dogfooding) and 35/35 dedicated Skill repos scoring `100/100` on `SkillLint v0.2.0`.
