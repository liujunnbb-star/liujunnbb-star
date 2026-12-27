# Hi, I'm `liujunnbb-star`

Building **deterministic, offline-first tools and agent skills** for AI agent safety, evaluation, and reproducible academic research workflows.

> Every tool and skill below runs offline on the Python standard library with zero third-party runtime dependencies, synthetic demos, reproducible reports, and automated tests.

---

## Featured Open-Source Project

### [ConsentDiff v0.4.0](https://github.com/liujunnbb-star/ConsentDiff) — Catch Agent Tool Calls That Drift From User Approval

[![CI](https://github.com/liujunnbb-star/ConsentDiff/actions/workflows/ci.yml/badge.svg)](https://github.com/liujunnbb-star/ConsentDiff/actions/workflows/ci.yml)
[![Interactive Workbench](https://img.shields.io/badge/Live-Offline%20Workbench-0b6158)](https://liujunnbb-star.github.io/ConsentDiff/)

- **Trace Diff CLI & PEP 621 Package**: `pip install .` exposes `consentdiff` and `consentbench` (`0` clean / `1` regression / `2` input error) with privacy-preserving text, JSON, and offline HTML reports.
- **Interactive Offline Workbench**: explore broken vs. fixed candidates in the browser at [liujunnbb-star.github.io/ConsentDiff](https://liujunnbb-star.github.io/ConsentDiff/).
- **LangGraph, ConsentBench & Agent Skill**: includes `ConsentRecorder` + `StateGraph` `interrupt()` demo, a 120-item bilingual synthetic benchmark (`consentbench/`), and built-in `$consent-diff` skill (`skills/consent-diff/`).

```sh
git clone https://github.com/liujunnbb-star/ConsentDiff.git && cd ConsentDiff && python3 -m consentdiff demo
```

---

## [AgentSkills](https://github.com/liujunnbb-star/AgentSkills) — 30 Deterministic Skills for Coding Agents

[![Verify Hub](https://github.com/liujunnbb-star/AgentSkills/actions/workflows/verify.yml/badge.svg)](https://github.com/liujunnbb-star/AgentSkills/actions/workflows/verify.yml)
[![Skills](https://img.shields.io/badge/Skills-30-0b6158)](https://github.com/liujunnbb-star/AgentSkills)
[![Tests](https://img.shields.io/badge/Unit%20Tests-616%20passing-2e7d32)](https://github.com/liujunnbb-star/AgentSkills)

Designed for **Codex**, **Claude Code**, and compatible agent workflows. Install by category or skill name via the unified hub:

```sh
git clone https://github.com/liujunnbb-star/AgentSkills.git && cd AgentSkills
bash scripts/install.sh --category agent-engineering   # Linux / macOS
# .\scripts\install.ps1 -Category agent-engineering    # Windows PowerShell
```

| Track | Included Skills | Focus |
|---|---|---|
| **AI Agent Safety & Eval** | [ConsentDiff](https://github.com/liujunnbb-star/ConsentDiff) · [PromptDiff](https://github.com/liujunnbb-star/PromptDiff) · [MCPAudit](https://github.com/liujunnbb-star/MCPAudit) · [TraceSlice](https://github.com/liujunnbb-star/TraceSlice) · [CostGuard](https://github.com/liujunnbb-star/CostGuard) | Approval drift, prompt regressions, MCP schemas, trace redaction/slicing, token/budget guards |
| **Manuscript & Submission** | [PaperMetric](https://github.com/liujunnbb-star/PaperMetric) · [CiteGuard](https://github.com/liujunnbb-star/CiteGuard) · [TableForge](https://github.com/liujunnbb-star/TableForge) · [BlindCheck](https://github.com/liujunnbb-star/BlindCheck) · [FigureLedger](https://github.com/liujunnbb-star/FigureLedger) · [ClaimShield](https://github.com/liujunnbb-star/ClaimShield) · [Rebuttal](https://github.com/liujunnbb-star/Rebuttal) | Numbers, BibTeX, booktabs highlights, double-blind leaks, figures, defensive claims, rebuttals |
| **Experiments & Reproducibility** | [RunLens](https://github.com/liujunnbb-star/RunLens) · [AblationPlan](https://github.com/liujunnbb-star/AblationPlan) · [DataCard](https://github.com/liujunnbb-star/DataCard) · [LeakGuard](https://github.com/liujunnbb-star/LeakGuard) · [RunLedger](https://github.com/liujunnbb-star/RunLedger) · [LogTriage](https://github.com/liujunnbb-star/LogTriage) · [ReproCheck](https://github.com/liujunnbb-star/ReproCheck) · [EnvAudit](https://github.com/liujunnbb-star/EnvAudit) | Multi-seed CIs, ablation matrices, data cards, split leakage, run provenance, logs, deps & release hygiene |
| **Literature, Grants & Patents** | [LitMatrix](https://github.com/liujunnbb-star/LitMatrix) · [GrantCheck](https://github.com/liujunnbb-star/GrantCheck) · [ClaimCraft](https://github.com/liujunnbb-star/ClaimCraft) | Literature matrices, grant budget/milestone audits, Chinese patent claim formal checks |
| **Writing, Slides & Meetings** | [PlainTalk](https://github.com/liujunnbb-star/PlainTalk) · [DeckForge](https://github.com/liujunnbb-star/DeckForge) · [MeetingMiner](https://github.com/liujunnbb-star/MeetingMiner) | Plain-language prose, pure-stdlib OOXML `.pptx` builder, meeting action extraction |
| **Workflow Ops & Skill QA** | [VersionSweep](https://github.com/liujunnbb-star/VersionSweep) · [WinAdapt](https://github.com/liujunnbb-star/WinAdapt) · [ProgressPulse](https://github.com/liujunnbb-star/ProgressPulse) · [SkillLint](https://github.com/liujunnbb-star/SkillLint) | Safe version archiving, Unix→PowerShell translation, progress/quota tracking, skill repo linting |

---

## Engineering Standards

- **Deterministic over guesswork**: scripts compute exact diffs, budgets, statistics, and AST checks; agents interpret and assist.
- **Offline & zero runtime bloat**: Python standard library only; never executes target repo code.
- **Privacy by default**: all published demos are synthetic; reports stay local.
- **Verified continuously**: cross-platform tests (Windows + Linux + GitHub Actions) and 29/29 dedicated Skill repos scoring `100/100` on `SkillLint`.
