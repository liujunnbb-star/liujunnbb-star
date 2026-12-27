# Hi, I'm `liujunnbb-star`

Building **deterministic, offline-first tools and agent skills** for AI agent safety, coding-agent guardrails, and reproducible academic research workflows.

> Every project and skill below runs offline on the Python standard library with zero third-party runtime dependencies, synthetic demos, reproducible reports, and automated CI tests.

---

## Featured Open-Source Projects (AI Agent Safety Twin Suite)

### 1. [ConsentDiff v0.4.0](https://github.com/liujunnbb-star/ConsentDiff) — Guard What Agents Execute

[![CI](https://github.com/liujunnbb-star/ConsentDiff/actions/workflows/ci.yml/badge.svg)](https://github.com/liujunnbb-star/ConsentDiff/actions/workflows/ci.yml)
[![Workbench](https://img.shields.io/badge/Live-Offline%20Workbench-0b6158)](https://liujunnbb-star.github.io/ConsentDiff/)

- **Approval-Drift Trace Auditor**: compare before/after agent action traces against structured `approve` / `revoke` / `call` events (`0` clean / `1` regression / `2` error) with privacy-preserving text, JSON, and script-free HTML reports.
- **Ecosystem Ready**: PEP 621 `pip install .`, interactive offline [workbench](https://liujunnbb-star.github.io/ConsentDiff/), LangGraph `interrupt()` integration, 120-item bilingual `ConsentBench`, and built-in `$consent-diff` skill.

### 2. [PatchFence v0.1.0](https://github.com/liujunnbb-star/PatchFence) — Guard What Coding Agents Edit

[![CI](https://github.com/liujunnbb-star/PatchFence/actions/workflows/ci.yml/badge.svg)](https://github.com/liujunnbb-star/PatchFence/actions/workflows/ci.yml)
[![Workbench](https://img.shields.io/badge/Live-Offline%20Workbench-0b6158)](https://liujunnbb-star.github.io/PatchFence/)

- **Unified-Diff Scope & Test-Integrity Auditor**: audit `git diff` against a JSON scope policy to catch out-of-scope paths, CI/migration tampering, **deleted test assertions or injected `@unittest.skip`/`pytest.mark.skip` markers**, added secrets, and diff line budgets.
- **Ecosystem Ready**: PEP 621 `pip install .`, interactive 5-scenario offline [workbench](https://liujunnbb-star.github.io/PatchFence/), broken-vs-fixed `compare` mode, and built-in `$patch-fence` skill.

---

## [AgentSkills](https://github.com/liujunnbb-star/AgentSkills) — 34 Deterministic Skills for Coding Agents

[![Verify Hub](https://github.com/liujunnbb-star/AgentSkills/actions/workflows/verify.yml/badge.svg)](https://github.com/liujunnbb-star/AgentSkills/actions/workflows/verify.yml)
[![Skills](https://img.shields.io/badge/Skills-34-0b6158)](https://github.com/liujunnbb-star/AgentSkills)
[![Tests](https://img.shields.io/badge/Unit%20Tests-679%20passing-2e7d32)](https://github.com/liujunnbb-star/AgentSkills)

Designed for **Codex**, **Claude Code**, and compatible agent workflows. Install by category or skill name via the unified hub:

```sh
git clone https://github.com/liujunnbb-star/AgentSkills.git && cd AgentSkills
bash scripts/install.sh --category agent-engineering   # Linux / macOS
# .\scripts\install.ps1 -Category agent-engineering    # Windows PowerShell
```

| Track | Included Skills | Focus |
|---|---|---|
| **AI Agent Safety & Eval** | [ConsentDiff](https://github.com/liujunnbb-star/ConsentDiff) · [PatchFence](https://github.com/liujunnbb-star/PatchFence) · [PromptDiff](https://github.com/liujunnbb-star/PromptDiff) · [MCPAudit](https://github.com/liujunnbb-star/MCPAudit) · [TraceSlice](https://github.com/liujunnbb-star/TraceSlice) · [CostGuard](https://github.com/liujunnbb-star/CostGuard) | Approval drift, diff guardrails, prompt regressions, MCP schemas, trace redaction, token budgets |
| **Manuscript & Submission** | [PaperMetric](https://github.com/liujunnbb-star/PaperMetric) · [CiteGuard](https://github.com/liujunnbb-star/CiteGuard) · [TableForge](https://github.com/liujunnbb-star/TableForge) · [BlindCheck](https://github.com/liujunnbb-star/BlindCheck) · [FigureLedger](https://github.com/liujunnbb-star/FigureLedger) · [ClaimShield](https://github.com/liujunnbb-star/ClaimShield) · [Rebuttal](https://github.com/liujunnbb-star/Rebuttal) | Numbers, BibTeX, booktabs highlights, double-blind leaks, figures, defensive claims, rebuttals |
| **Experiments & Reproducibility** | [RunLens](https://github.com/liujunnbb-star/RunLens) · [AblationPlan](https://github.com/liujunnbb-star/AblationPlan) · [DataCard](https://github.com/liujunnbb-star/DataCard) · [LeakGuard](https://github.com/liujunnbb-star/LeakGuard) · [RunLedger](https://github.com/liujunnbb-star/RunLedger) · [LogTriage](https://github.com/liujunnbb-star/LogTriage) · [ReproCheck](https://github.com/liujunnbb-star/ReproCheck) · [EnvAudit](https://github.com/liujunnbb-star/EnvAudit) | Multi-seed CIs, ablation matrices, data cards, split leakage, run provenance, logs, deps & release hygiene |
| **Literature, Grants & Patents** | [LitMatrix](https://github.com/liujunnbb-star/LitMatrix) · [GrantCheck](https://github.com/liujunnbb-star/GrantCheck) · [ClaimCraft](https://github.com/liujunnbb-star/ClaimCraft) | Literature matrices, grant budget/milestone audits, Chinese patent claim formal checks |
| **Writing, Slides & Meetings** | [PlainTalk](https://github.com/liujunnbb-star/PlainTalk) · [DeckForge](https://github.com/liujunnbb-star/DeckForge) · [MeetingMiner](https://github.com/liujunnbb-star/MeetingMiner) | Plain-language prose, pure-stdlib OOXML `.pptx` builder, meeting action extraction |
| **Workflow Ops & Release QA** | [VersionSweep](https://github.com/liujunnbb-star/VersionSweep) · [WinAdapt](https://github.com/liujunnbb-star/WinAdapt) · [ProgressPulse](https://github.com/liujunnbb-star/ProgressPulse) · [SkillLint](https://github.com/liujunnbb-star/SkillLint) · [ReleaseCheck](https://github.com/liujunnbb-star/ReleaseCheck) · [DocSync](https://github.com/liujunnbb-star/DocSync) · [ConfigDiff](https://github.com/liujunnbb-star/ConfigDiff) | Safe version archiving, Unix→PowerShell, task/quota pulse, skill lint, release checks, bilingual doc sync, config drift |

---

## Engineering Standards

- **Deterministic over guesswork**: scripts compute exact diffs, budgets, statistics, and AST checks; agents interpret and assist.
- **Offline & zero runtime bloat**: Python standard library only; never executes target repo code.
- **Privacy by default**: all published demos are synthetic; reports stay local.
- **Verified continuously**: cross-platform tests (Windows + Linux + GitHub Actions) and 32/32 dedicated Skill repos scoring `100/100` on `SkillLint`.
