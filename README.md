# Hi, I'm `liujunnbb-star`

Building **deterministic, offline-first tools, GitHub Actions, and agent skills** for AI agent safety, coding-agent guardrails, and reproducible academic research workflows.

> **Live Interactive Sites:** [ConsentDiff Workbench](https://liujunnbb-star.github.io/ConsentDiff/) · [PatchFence Workbench](https://liujunnbb-star.github.io/PatchFence/) · [AgentSkills 34-Skill Catalog](https://liujunnbb-star.github.io/AgentSkills/)

---

## Featured Open-Source Projects (AI Agent Safety Twin Suite)

### 1. [ConsentDiff v0.5.1](https://github.com/liujunnbb-star/ConsentDiff) — Guard What Agents Execute

[![CI](https://github.com/liujunnbb-star/ConsentDiff/actions/workflows/ci.yml/badge.svg)](https://github.com/liujunnbb-star/ConsentDiff/actions/workflows/ci.yml)
[![Workbench](https://img.shields.io/badge/Live-Offline%20Workbench-0b6158)](https://liujunnbb-star.github.io/ConsentDiff/)

- **Approval-Drift Trace Auditor & Reusable GitHub Action**: compare before/after agent action traces against structured `approve` / `revoke` / `call` events (`0` clean / `1` regression / `2` error) with privacy-preserving text, JSON, `--markdown`, and script-free HTML reports.
- **Multi-Framework Ready**: zero-dependency adapters for **OpenAI** (`tool_calls` / Responses), **Anthropic** (`tool_use`), and **MCP** (`tools/call`), plus LangGraph `interrupt()` integration, 120-item bilingual `ConsentBench`, PEP 621 `pip install .`, and built-in `$consent-diff` skill.

### 2. [PatchFence v0.3.0](https://github.com/liujunnbb-star/PatchFence) — Guard What Coding Agents Edit

[![CI](https://github.com/liujunnbb-star/PatchFence/actions/workflows/ci.yml/badge.svg)](https://github.com/liujunnbb-star/PatchFence/actions/workflows/ci.yml)
[![Workbench](https://img.shields.io/badge/Live-Offline%20Workbench-0b6158)](https://liujunnbb-star.github.io/PatchFence/)

- **Unified-Diff Scope, Test-Integrity & SARIF 2.1.0 Gate**: drop into PR CI via `uses: liujunnbb-star/PatchFence@v0.3.0`, attach locally as a **`pre-commit`** hook (`--staged`), pipe `git diff | patchfence audit -`, or emit **SARIF 2.1.0** for GitHub Code Scanning to catch out-of-scope edits, CI tampering, **deleted test assertions or injected skip markers**, added secrets, and diff budgets.
- **Starter Presets & Workbench**: `patchfence init --preset {agent-safe,hotfix,docs-only,tests-only}`, interactive 5-scenario offline [workbench](https://liujunnbb-star.github.io/PatchFence/), PEP 621 `pip install .`, and built-in `$patch-fence` skill.

### Reusable GitHub Actions & Local Hooks (All CI-Dogfooded)

| Action / Hook | One-Line Usage | Purpose |
|---|---|---|
| **PatchFence Action + `pre-commit`** | `uses: liujunnbb-star/PatchFence@v0.3.0` | Diff scope, test-integrity, secret & SARIF 2.1.0 gate |
| **ConsentDiff Action** | `uses: liujunnbb-star/ConsentDiff@v0.5.1` | Trace approval-drift gate with `$GITHUB_STEP_SUMMARY` Markdown |
| **SkillLint Action** | `uses: liujunnbb-star/SkillLint@v0.2.0` | Single-repo (`audit`) & portfolio (`sweep`) agent-skill linter |

---

## [AgentSkills](https://github.com/liujunnbb-star/AgentSkills) — 34 Deterministic Skills for Coding Agents

[![Verify Hub](https://github.com/liujunnbb-star/AgentSkills/actions/workflows/verify.yml/badge.svg)](https://github.com/liujunnbb-star/AgentSkills/actions/workflows/verify.yml)
[![Catalog](https://img.shields.io/badge/Live-Interactive%20Catalog-0b6158)](https://liujunnbb-star.github.io/AgentSkills/)
[![Tests](https://img.shields.io/badge/Unit%20Tests-705%20passing-2e7d32)](https://github.com/liujunnbb-star/AgentSkills)

Browse, search, and compose custom install commands on the **[Interactive Catalog](https://liujunnbb-star.github.io/AgentSkills/)**, or install directly for **Codex** / **Claude Code**:

```sh
git clone https://github.com/liujunnbb-star/AgentSkills.git && cd AgentSkills
bash scripts/install.sh --category agent-engineering   # Linux / macOS
# .\scripts\install.ps1 -Category agent-engineering    # Windows PowerShell
```

| Track | Included Skills | Focus |
|---|---|---|
| **AI Agent Safety & Eval** | [ConsentDiff](https://github.com/liujunnbb-star/ConsentDiff) · [PatchFence](https://github.com/liujunnbb-star/PatchFence) · [PromptDiff](https://github.com/liujunnbb-star/PromptDiff) · [MCPAudit](https://github.com/liujunnbb-star/MCPAudit) · [TraceSlice](https://github.com/liujunnbb-star/TraceSlice) · [CostGuard](https://github.com/liujunnbb-star/CostGuard) | Approval drift, diff/SARIF guardrails, prompt regressions, MCP schemas, trace redaction, token budgets |
| **Manuscript & Submission** | [PaperMetric](https://github.com/liujunnbb-star/PaperMetric) · [CiteGuard](https://github.com/liujunnbb-star/CiteGuard) · [TableForge](https://github.com/liujunnbb-star/TableForge) · [BlindCheck](https://github.com/liujunnbb-star/BlindCheck) · [FigureLedger](https://github.com/liujunnbb-star/FigureLedger) · [ClaimShield](https://github.com/liujunnbb-star/ClaimShield) · [Rebuttal](https://github.com/liujunnbb-star/Rebuttal) | Numbers, BibTeX, booktabs highlights, double-blind leaks, figures, defensive claims, rebuttals |
| **Experiments & Reproducibility** | [RunLens](https://github.com/liujunnbb-star/RunLens) · [AblationPlan](https://github.com/liujunnbb-star/AblationPlan) · [DataCard](https://github.com/liujunnbb-star/DataCard) · [LeakGuard](https://github.com/liujunnbb-star/LeakGuard) · [RunLedger](https://github.com/liujunnbb-star/RunLedger) · [LogTriage](https://github.com/liujunnbb-star/LogTriage) · [ReproCheck](https://github.com/liujunnbb-star/ReproCheck) · [EnvAudit](https://github.com/liujunnbb-star/EnvAudit) | Multi-seed CIs, ablation matrices, data cards, split leakage, run provenance, logs, deps & release hygiene |
| **Literature, Grants & Patents** | [LitMatrix](https://github.com/liujunnbb-star/LitMatrix) · [GrantCheck](https://github.com/liujunnbb-star/GrantCheck) · [ClaimCraft](https://github.com/liujunnbb-star/ClaimCraft) | Literature matrices, grant budget/milestone audits, Chinese patent claim formal checks |
| **Writing, Slides & Meetings** | [PlainTalk](https://github.com/liujunnbb-star/PlainTalk) · [DeckForge](https://github.com/liujunnbb-star/DeckForge) · [MeetingMiner](https://github.com/liujunnbb-star/MeetingMiner) | Plain-language prose, pure-stdlib OOXML `.pptx` builder, meeting action extraction |
| **Workflow Ops & Release QA** | [VersionSweep](https://github.com/liujunnbb-star/VersionSweep) · [WinAdapt](https://github.com/liujunnbb-star/WinAdapt) · [ProgressPulse](https://github.com/liujunnbb-star/ProgressPulse) · [SkillLint](https://github.com/liujunnbb-star/SkillLint) · [ReleaseCheck](https://github.com/liujunnbb-star/ReleaseCheck) · [DocSync](https://github.com/liujunnbb-star/DocSync) · [ConfigDiff](https://github.com/liujunnbb-star/ConfigDiff) | Safe version archiving, Unix→PowerShell, task/quota pulse, skill lint/sweep, release checks, bilingual doc sync, config drift |

---

## Engineering Standards

- **Deterministic over guesswork**: scripts compute exact diffs, SARIF reports, budgets, statistics, and AST checks; agents interpret and assist.
- **Offline & zero runtime bloat**: Python standard library only; never executes target repo code.
- **Privacy by default**: all published demos are synthetic; reports stay local.
- **Verified continuously**: cross-platform tests (Windows + Linux + GitHub Actions dogfooding) and 32/32 dedicated Skill repos scoring `100/100` on `SkillLint v0.2.0`.
