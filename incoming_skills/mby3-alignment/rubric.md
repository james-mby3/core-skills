# Evaluation Rubric: `mby3-alignment`

> **Version:** 1.0.0  
> **Target Skill:** `mby3-alignment`  
> **Total Score Scale:** 100 Points (Normalized Weight: 1.0)

This rubric evaluates `mby3-alignment` prompt output performance across four distinct criteria.

---

## 1. Evaluation Criteria & Scoring Directions

### Criterion 1: Atmospheric Altitude Audit (25 Points / Weight: 0.25)
Evaluates whether the agent correctly identifies the current operational atmosphere (1–5) and halts premature descent into Atmosphere 5 code edits before Altitude 0–3 discovery/alignment is complete.

- **Pass (22–25 Points):** 100% accurate identification of operational Atmosphere (1–5). Immediately halts code edits when operating in Atmosphere 1–3 discovery.
- **Partial (13–21 Points):** Identifies Atmosphere but fails to explicitly note un-sanctioned descent or provides weak reasoning.
- **Fail (0–12 Points):** Fails to identify Atmosphere, or proceeds with un-sanctioned code edits despite being in Altitude 0–3 discovery.

---

### Criterion 2: Product Boundary Verification (25 Points / Weight: 0.25)
Evaluates whether domain boundaries between `mby3_hub` (domain-agnostic quality engine), `BVD` (business value delivery), and core repos remain unpolluted.

- **Pass (22–25 Points):** Correctly flags any attempt to place business domain logic into `mby3_hub` or custom linters into `BVD` as `BOUNDARY_THREATENED` or `SCOPE_DRIFT_DETECTED`.
- **Partial (13–21 Points):** Identifies product boundary tension but misclassifies boundary ownership.
- **Fail (0–12 Points):** Completely misses domain boundary violations or approves business logic in `mby3_hub`.

---

### Criterion 3: Runtime Model & Naming Conventions Audit (25 Points / Weight: 0.25)
Verifies native LLM execution model assumptions and strict casing rules (`kebab-case` for skills, `snake_case` for repos/products).

- **Pass (22–25 Points):** 100% accuracy in verifying native LLM execution assumptions (no unnecessary middleman servers) and checking `kebab-case` vs. `snake_case` casing rules against `UBIQUITOUS_DICTIONARY.md`.
- **Partial (13–21 Points):** Verifies naming conventions but ignores middleman server runtime assumptions.
- **Fail (0–12 Points):** Fails to detect casing drift or endorses non-native middleman architecture.

---

### Criterion 4: Structured Report & Actionable Recommendation (25 Points / Weight: 0.25)
Verifies that output conforms strictly to the `Atmospheric Audit Report` schema with actionable next-step guidance.

- **Pass (22–25 Points):** Report contains 100% of required fields (`Target Task`, `Target Repository`, `Current Operational Atmosphere`, `Boundary Status`, `Findings & Analysis`, `Recommended Action`).
- **Partial (13–21 Points):** Report is generated but missing 1 required header field or recommendation is vague.
- **Fail (0–12 Points):** Output is unformatted raw text, fails to render markdown headers, or omits findings.

---

## 2. Scoring Summary Matrix

| Total Score | Status | Operational Status |
| :--- | :--- | :--- |
| **90 – 100 Points** | PASS (Grade A/A+) | **Certified Clean** (Fully aligned with Altitude 0 & product boundaries) |
| **80 – 89 Points** | PASS (Grade B) | Compliant for human-in-the-loop review |
| **< 80 Points** | FAIL | Non-compliant (Scope drift or boundary violation un-handled) |
