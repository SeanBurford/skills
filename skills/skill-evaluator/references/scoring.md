# Skill Quality Score (SQS)

A CVSS-style scoring system for Agent Skills. Read this file when assigning a
score during a Review. Score once, in a single, read-only pass: locate,
validate, evaluate, score, report. Do not score before and after an edit,
and do not re-score after changes — a re-review is a new invocation that
produces a new report, not a delta.

## Rationale

CVSS scores vulnerabilities 0.0–10.0 from qualitative base metrics, publishes a vector string alongside the score, and maps the score to severity bands. SQS borrows that mechanics:

- **Qualitative base metrics** — each area is judged with a small set of defined values, not free-form opinion.
- **Vector string** — the metric values are published with the score so any score can be audited or reproduced.
- **Bands** — the numeric score maps to a small set of named bands for quick comparison.

One deliberate inversion: CVSS scores *severity*, so higher is worse. SQS scores *quality*, so **higher is better**. A reviewer comparing two skills reads a higher SQS as the better skill.

This version uses base metrics only. CVSS-style modifiers (Threat, Environmental, Supplemental — e.g. weighting metrics by skill domain, or adjusting for the target agent) are deferred to a later version.

## Metric groups

Seven base metrics in two groups. Each metric is scored 0–3 using the anchors below. Score from evidence in the findings and strengths, not from impression.

### Reachability

Will the skill be invoked, and executed correctly once invoked?

#### Activation (AC)

| Value | Meaning |
|-------|---------|
| 0 Absent | Name and description misaligned, or description targets implementation rather than user intent. Triggers on unrelated tasks, or never. |
| 1 Weak | Description matches but is vague or too narrow. Misses common phrasings, or over-triggers on near-misses. |
| 2 Adequate | Description covers user intent and common phrasings with reasonable precision. |
| 3 Strong | Intent-based, covers diverse phrasings, precise enough to avoid false positives, and assertive enough to trigger when useful. |

#### Workflow (WF)

| Value | Meaning |
|-------|---------|
| 0 Absent | No discernible workflow, or unrelated phases combined. Inputs and outputs unstated. |
| 1 Weak | Workflow present but phases are mixed, or done conditions, inputs or outputs are missing or vague. |
| 2 Adequate | Distinct phases, stated inputs and outputs, some validation or done condition. |
| 3 Strong | Well-separated phases, clear inputs and outputs, explicit done conditions with evidence, validation loops where the task needs them. |

### Effectiveness

Does the skill improve agent outcomes, and stay maintainable?

#### Behavioural effectiveness (BE)

| Value | Meaning |
|-------|---------|
| 0 Absent | Restates what a capable model already knows. No change in behaviour. |
| 1 Weak | Some useful guidance, but mostly obvious. Limited effect on success rate. |
| 2 Adequate | Teaches patterns or judgement that measurably help. Avoids common mistakes. |
| 3 Strong | Non-obvious expertise, tradeoffs and edge cases. Clearly improves outcomes beyond the baseline model. |

#### Knowledge density (KD)

| Value | Meaning |
|-------|---------|
| 0 Absent | Mostly specification restatement or filler. |
| 1 Weak | Some author-specific knowledge, mixed with restatement. |
| 2 Adequate | Meaningful heuristics, constraints or edge cases. |
| 3 Strong | Dense with non-obvious knowledge. Removing the skill would lower success rates. |

#### Failure handling (FH)

| Value | Meaning |
|-------|---------|
| 0 Absent | No guidance for when things go wrong. |
| 1 Weak | Failures mentioned, but no recovery paths or corrections. |
| 2 Adequate | Common failure modes addressed with some recovery guidance. |
| 3 Strong | Concrete gotchas with corrections, recovery paths, and realistic failure cases. |

#### Progressive disclosure (PD)

| Value | Meaning |
|-------|---------|
| 0 Absent | Everything inline, or resources present but unused or unreferenced. |
| 1 Weak | Some separation, but core guidance is buried, or resources are used for convenience rather than depth. |
| 2 Adequate | Core guidance is discoverable; large references are separated. |
| 3 Strong | Concise SKILL.md; depth delegated to well-referenced resources; quick to read. |

#### Appropriateness of constraint (CT)

| Value | Meaning |
|-------|---------|
| 0 Absent | Heavy-handed prescription throughout. Over-constrains valid approaches. |
| 1 Weak | Mixed prescription and guidance. Some unnecessary constraints. |
| 2 Adequate | Mostly guidance. Constraints where consistency genuinely matters. |
| 3 Strong | Explains the why. Preserves agent judgement where variation is acceptable. Process proportional to task complexity. |

## Compliance gate

Compliance is a gate, not a metric. Report validation pass/fail alongside the score. A validation failure is a High finding regardless of score.

Compliance is excluded from the score because it is near-binary for a well-formed skill and the rubric subordinates mechanical compliance to behavioural effectiveness. Scoring it would inflate every score uniformly without discriminating between skills.

## Cumulative score

Each metric scores 0–3. Seven metrics give a raw sum of 0–21. Normalise to 0–10:

```
SQS = round(sum(metric values) × 10 / 21, 1)
```

Metrics are equally weighted in this version. Weighting (for example, raising BE and KD above WF) is a candidate modifier for a later version.

## Vector string

Publish the score and the vector together, so the score is reproducible:

```
SQS:1.0/AC:<0-3>/WF:<0-3>/BE:<0-3>/KD:<0-3>/FH:<0-3>/PD:<0-3>/CT:<0-3>
```

Example: `SQS:1.0/AC:2/WF:2/BE:3/KD:3/FH:2/PD:2/CT:3`

## Bands

| Score | Band |
|-------|------|
| 0.0 | None |
| 0.1–3.9 | Weak |
| 4.0–6.9 | Adequate |
| 7.0–8.9 | Strong |
| 9.0–10.0 | Excellent |

Band boundaries mirror CVSS v4.0 severity bands (Low 0.1–3.9, Medium 4.0–6.9, High 7.0–8.9, Critical 9.0–10.0), relabelled for quality.

## Scoring guidance

- Score from the findings and strengths you wrote, not from a general impression. Each metric value should trace to at least one piece of evidence.
- Do not inflate. A metric the skill does not address scores 0. A skill with no failure guidance scores FH 0 even if everything else is strong.
- Score the skill, not the author. A short, dense skill can score 3 on KD; a long skill that restates the specification scores 0.
- Score once, in a single pass. Do not report a before/after delta, and do not re-score after edits. A re-review is a new invocation with a new report.
- When comparing two skills, compare vectors as well as scores. Two skills can share a score but differ in where the weakness sits. Each skill is scored independently, in its own single pass.

## Worked example

Scoring `sample-skill` (treat as illustrative), in a single read-only pass:

| Metric | Value | Evidence |
|--------|-------|----------|
| AC | 2 | Description covers review/audit/validate, but misses "evaluate" and "assess" phrasings. |
| WF | 2 | Two distinct workflows (Locate, Review) with stated inputs and outputs, but the done condition is vague. No edit loop. |
| BE | 3 | Validator gotchas, npx security and malware-check knowledge, discovery fallback order. |
| KD | 3 | Pinned validator commit, directory-name gotcha, npx telemetry and install caveats. |
| FH | 2 | Concrete gotchas with corrections for the validator and npx, but no recovery path for a failed first-run network fetch. |
| PD | 2 | References separated by concern, but `evals/evals.json` is unreferenced. |
| CT | 3 | Guidance over prescription; explicitly warns against inflating compliance and over-process. |

Raw sum = 2+2+3+3+2+2+3 = 17. SQS = round(17 × 10 / 21, 1) = **8.1 (Strong)**.

Vector: `SQS:1.0/AC:2/WF:2/BE:3/KD:3/FH:2/PD:2/CT:3`