---
name: mby3-alignment
description: Atmospheric Alignment & Scope Boundary Checker for MBY3 agents and human collaborators. Use when scope drift, atmospheric confusion, or product boundary tension is detected.
version: 1.0.0
author: MBY3 Core Guild <core@mby3.io>
inputs:
  - name: task_description
    type: string
    required: true
    description: The proposed user request or engineering task to audit.
  - name: target_repository
    type: string
    required: true
    description: Path of the target repository being modified.
outputs:
  - name: audit_report
    type: markdown
    description: Formatted MBY3 Atmospheric Audit Report summarizing altitude and scope findings.
---

# `mby3-alignment` — Atmospheric Alignment & Scope Boundary Checker

When invoked or triggered during an engineering task, the agent MUST pause implementation, inspect higher-level Altitude 0 specifications in `mby3-core/`, verify scope boundaries, and produce a formal **Atmospheric Audit Report**.

---

## 1. Execution Protocol

### Step 1: Pause & Ascend
The agent MUST immediately halt any code edits, struct definitions, or file mutations. The agent SHALL read the following Altitude 0 specifications from `mby3-core/`:
1. `ETHOS.md`
2. `BUSINESS_MODEL.md`
3. `ATMOSPHERES.md`
4. `UBIQUITOUS_DICTIONARY.md`

### Step 2: Perform 4-Point Boundary Audit
The agent SHALL evaluate the task `{{TASK_DESCRIPTION}}` in `{{TARGET_REPOSITORY}}` against the following four criteria:

1. **Atmosphere Identification:**
   - What Atmosphere (1–5) is the task currently operating in?
   - Is there unsanctioned descent into Atmosphere 5 (micro-level code) while still in Atmospheres 1–3 discovery?

2. **Product Boundary Audit (`mby3_hub` vs. `BVD`):**
   - Is `mby3_hub` being asked to hold business logic or product roadmaps? (VIOLATION: `mby3_hub` is domain-agnostic meta-tooling).
   - Is `BVD` attempting to build its own prompt linter or test harness? (VIOLATION: `BVD` delegates skill quality to `mby3_hub`).

3. **Runtime Execution Model Audit:**
   - Are individual skills attempting to use an unnecessary middleman server? (NOTE: Skills execute NATIVELY in the host LLM).
   - Is a workflow runner attempting to query a central `mby3_hub` server? (NOTE: Workflow Runners are distributed locally inside product repos).

4. **Terminology & Naming Audit:**
   - Are skills using `kebab-case` (e.g. `mby3-alignment`)?
   - Are products and repositories using `snake_case` (e.g. `mby3_hub`, `core_skills`)?
   - Is there vocabulary drift away from `UBIQUITOUS_DICTIONARY.md`?

---

## 2. Output Specification

The agent MUST output a clean, structured report in GitHub Markdown format:

```markdown
# 🧭 MBY3 Atmospheric Audit Report

- **Target Task:** {{TASK_DESCRIPTION}}
- **Target Repository:** {{TARGET_REPOSITORY}}
- **Current Operational Atmosphere:** [Atmosphere 1 | 2 | 3 | 4 | 5]
- **Boundary Status:** [CLEAN | BOUNDARY_THREATENED | SCOPE_DRIFT_DETECTED]

### Findings & Analysis
- [Atmospheric Altitude Finding]
- [Product Boundary Finding]
- [Naming & Vocabulary Finding]

### Recommended Action
- [Ascend to Altitude 0 | Proceed with Execution | Refactor Scope]
```
