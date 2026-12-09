# Skills

## Skill Evaluator

Use this skill when creating, reviewing, validating, improving, or repairing Agent Skills.

Skills evaluator evaluates SKILL.md files against the Agent Skills specification, identifies quality and workflow issues, recommends corrections, and validates compliance.

In edit mode it applies principles to improve the results when skills are used.

In review mode it produces recommendations, for example:
```
> Review the skill-evaluator skill
...
Recommendations

Ordered by expected impact on agent performance.

┌──────────┬───────────────────────────────────────────────────┬────────────────────────────────────────────────────────────────────┬────────────────────────────┐
│ Priority │ Finding                                           │ Recommendation                                                     │ Expected Benefit           │
├──────────┼───────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────┼────────────────────────────┤
│ High     │ Review workflow never instructs the agent to      │ Add a step (e.g., Step 1.5): "List the skill directory and read    │ Prevents shallow or        │
│          │ inspect the target skill's directory or read its  │ any files in references/, scripts/, assets/ before evaluating      │ inconsistent reviews; the  │
│          │ referenced files, but the template's Stray Files  │ structure, progressive disclosure, and stray files."               │ single biggest quality     │
│          │ / Resources / Progressive Disclosure sections     │                                                                    │ gap.                       │
│          │ require that data                                 │                                                                    │                            │
├──────────┼───────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────┼────────────────────────────┤
│ Medium   │ No criteria for assigning High/Medium/Low         │ Add 1–2 sentences of calibration (e.g., "High = blocks task        │ Makes priority assignments │
│          │ priority in the recommendations table             │ success or is a safety risk; Medium = degrades consistency or      │ consistent across runs.    │
│          │                                                   │ maintainability; Low = polish").                                   │                            │
├──────────┼───────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────┼────────────────────────────┤
│ Medium   │ "Skill Quality" section duplicates the template's │ Cross-reference instead of restating (e.g., have the template      │ Reduces the surface the    │
│          │ "Quality Assessment" subsections                  │ point to the Skill Quality section for the rubric, keeping the     │ agent reads and the chance │
│          │                                                   │ template to the output skeleton).                                  │ the two drift out of sync. │
├──────────┼───────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────┼────────────────────────────┤
│ Low      │ No handling for a malformed target (no SKILL.md / │ Add a line: if the target isn't a valid skill, report that as the  │ Avoids a confusing partial │
│          │ no frontmatter)                                   │ primary finding and stop.                                          │ review.                    │
├──────────┼───────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────┼────────────────────────────┤
│ Low      │ Introduction includes authoring (skill-vs-agent)  │ Trim to evaluation framing, or move the skill-vs-agent distinction │ Tightens scope.            │
│          │ guidance outside the evaluation scope             │ into the spec reference.                                           │                            │
├──────────┼───────────────────────────────────────────────────┼────────────────────────────────────────────────────────────────────┼────────────────────────────┤
│ Low      │ No worked example of a completed review           │ Optionally add a short filled-in example to calibrate depth and    │ Improves output            │
│          │                                                   │ tone.                                                              │ consistency.               │
└──────────┴───────────────────────────────────────────────────┴────────────────────────────────────────────────────────────────────┴────────────────────────────┘

Strengths

• The review report template is the core value. It enforces a consistent, comprehensive, prioritized output every time — the thing that most improves review quality. Worth reusing as a pattern in any "produce a structured assessment" skill.
• Genuinely non-obvious validator gotchas. The directory-name pitfall and the pinned-commit/network notes are exactly the recurring, real-world failure cases that make a skill worth having.
• Textbook validation loop. The Edit workflow (edit → validate → fix → re-validate → proceed only on pass) is a clean model of the pattern.
• Progressive disclosure done right. The spec is bundled as a reference and the skill explicitly states when to load it — depth on demand, main file kept lean.
• High knowledge density. The evaluation rubric is real expertise, not a restatement of what a capable model already knows.
• Well-sized and well-scoped. 374 lines / ~2,600 tokens, single coherent purpose, precise activation.

This is a strong meta-skill. The one change I'd push on before relying on it heavily is the High-priority gap — making the agent explicitly inventory and read the target skill's files, since the report template depends on data the workflow never tells it to collect. Want me to apply the High and Medium edits?

```
