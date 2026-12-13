# Skills

## Skill Evaluator

`npx skills add seanburford/skills@skill-evaluator`

Use this skill when reviewing, validating, creating, or revising Agent Skills.

Skill Evaluator evaluates compliance with the Agent Skills specification, identifies behavioural and workflow weaknesses, recommends improvements, and validates skill structure.

In create and edit mode it applies principles to improve the results when skills are used.

In review mode it produces recommendations, for example:
```
> Review the skill-evaluator skill
...
Assessment

┌─────────────────────────────────┬───────┬──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ Metric                          │ Score │ Evidence                                                                                                             │
├─────────────────────────────────┼───────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Activation (AC)                 │ 3     │ Intent-based description, diverse phrasings, creation-overlap disambiguation.                                        │
├─────────────────────────────────┼───────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Workflow (WF)                   │ 3     │ Four workflows with checklists, inputs/outputs, validation loop, done conditions; backup path is now deterministic   │
│                                 │       │ and self-cleaning.                                                                                                   │
├─────────────────────────────────┼───────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Behavioural effectiveness (BE)  │ 3     │ Validator gotchas, pinned-commit rationale, npx caveats, red-flag heuristics, task-success-over-compliance           │
│                                 │       │ prioritisation.                                                                                                      │
├─────────────────────────────────┼───────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Knowledge density (KD)          │ 3     │ Dense author-specific knowledge throughout.                                                                          │
├─────────────────────────────────┼───────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Failure handling (FH)           │ 3     │ Gotchas with corrections, recovery paths, backup-and-cleanup path for irreversible edits.                            │
├─────────────────────────────────┼───────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Progressive disclosure (PD)     │ 3     │ Concise SKILL.md, references separated with read-when guidance, no unreferenced files.                               │
├─────────────────────────────────┼───────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ Appropriateness of constraint   │ 3     │ Guidance over prescription; explains the why; anti-inflation rules.                                                  │
│ (CT)                            │       │                                                                                                                      │
└─────────────────────────────────┴───────┴──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘

Raw sum: 21 → SQS = 10.0/10 (Excellent) Vector: SQS:1.0/AC:3/WF:3/BE:3/KD:3/FH:3/PD:3/CT:3 Compliance gate: Pass
```
