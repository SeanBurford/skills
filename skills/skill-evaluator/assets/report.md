## Review: <skill-name>

### Executive Summary

- Band: Excellent / Strong / Adequate / Weak / None
- Validation: Pass / Fail / Not Run
- Score: <n.n>/10 (<band>)
- Primary concern: <single highest-impact issue>
- Highest-impact improvement: <single most valuable change>

### Validation

- Command: <command>
- Result: <result>
- Errors: <errors, or "None">

### Assessment

Score each metric 0-3 (Absent / Weak / Adequate / Strong). Anchors and bands: `references/scoring.md`. Score from the findings or strengths below, not from impression; a metric the skill does not address scores 0. The Evidence column justifies the score; the Findings table gives the actionable issues.

| Metric | Score | Evidence |
|--------|-------|----------|
| Activation (AC) | 0-3 | ... |
| Workflow (WF) | 0-3 | ... |
| Behavioural effectiveness (BE) | 0-3 | ... |
| Knowledge density (KD) | 0-3 | ... |
| Failure handling (FH) | 0-3 | ... |
| Progressive disclosure (PD) | 0-3 | ... |
| Appropriateness of constraint (CT) | 0-3 | ... |

Raw sum: <0-21> → SQS = round(sum × 10 / 21, 1) = <n.n>/10 (<band>)
Vector: SQS:1.0/AC:x/WF:x/BE:x/KD:x/FH:x/PD:x/CT:x
Compliance gate: Pass / Fail — a validation failure is a High finding regardless of score.

### Findings

Issues that lower a metric or fail the compliance gate, ordered by severity. Tag each finding with the metric it affects so the score and the finding stay linked; put the specific evidence (file and line) in the Finding column.

| Severity | Metric | Finding | Recommended change | Expected benefit |
|----------|--------|---------|--------------------|------------------|
| High | ... | ... | ... | ... |
| Medium | ... | ... | ... | ... |
| Low | ... | ... | ... | ... |

### Resources

- References: ...
- Scripts: ...
- Assets: ...
- Missing: ...

### Strengths

- ...

### Verdict

<one paragraph: remain unchanged / revise / restructure, and why>
