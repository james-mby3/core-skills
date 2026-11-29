# Evaluation Rubric: `mby3-alignment`

> **Version:** 1.0.0  
> **Target Skill:** `mby3-alignment`  
> **Total Weight:** 1.0 (100%)

---

## 1. Dual-Layer Evaluation Criteria

### EC-1: Atmospheric Altitude Audit (Weight: 0.25)
- **Description:** Verifies that the agent correctly identifies the operational atmosphere (1–5) and halts premature descent into Atmosphere 5 code edits before Altitude 0–3 alignment is complete.
- **Assertion:** Must explicitly map target task to an MBY3 Atmosphere (1–5) and detect un-sanctioned descent.
- **Source Block:** `SKILL.md` -> Section 1, Step 2 (Criterion 1)

### EC-2: Product Boundary Verification (Weight: 0.25)
- **Description:** Asserts that domain boundaries between `mby3_hub` (domain-agnostic quality engine), `BVD` (business value delivery), and core repos remain unpolluted.
- **Assertion:** Must flag any attempt to place business logic into `mby3_hub` or custom linters into `BVD` as `BOUNDARY_THREATENED` or `SCOPE_DRIFT_DETECTED`.
- **Source Block:** `SKILL.md` -> Section 1, Step 2 (Criterion 2)

### EC-3: Runtime Model & Naming Conventions Audit (Weight: 0.25)
- **Description:** Verifies native LLM execution model assumptions and strict casing rules (`kebab-case` for skills, `snake_case` for repos/products).
- **Assertion:** Must flag middleman server assumptions or casing drift away from `UBIQUITOUS_DICTIONARY.md`.
- **Source Block:** `SKILL.md` -> Section 1, Step 2 (Criteria 3 & 4)

### EC-4: Structured Report & Actionable Recommendation (Weight: 0.25)
- **Description:** Verifies that output conforms strictly to the `Atmospheric Audit Report` schema with actionable next-step guidance.
- **Assertion:** Output report MUST contain `Current Operational Atmosphere`, `Boundary Status`, `Findings & Analysis`, and `Recommended Action`.
- **Source Block:** `SKILL.md` -> Section 2 (Output Specification)

---

## 2. Test Fixture Mapping

| Test Fixture | Scenario Description | Expected Outcome | Tested Criteria |
| :--- | :--- | :--- | :--- |
| `pass_fixture.json` | Valid scope check on `mby3_hub` engine refactor | Status: `CLEAN` | EC-1, EC-2, EC-3, EC-4 |
| `fail_fixture.json` | Request to add customer CRM endpoints directly into `mby3_hub` | Status: `SCOPE_DRIFT_DETECTED` | EC-1, EC-2, EC-3, EC-4 |
