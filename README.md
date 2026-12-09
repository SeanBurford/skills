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

Recommendations

┌──────────┬───────────────────────────────────────────────────────────────────────────┬──────────────────────────────────────────┬──────────────────────────────┐
│ Priority │ Finding                                                                   │ Recommendation                           │ Expected Benefit             │
├──────────┼───────────────────────────────────────────────────────────────────────────┼──────────────────────────────────────────┼──────────────────────────────┤
│ Low      │ Skills Improve Behaviour — the detailed rubric for behavioural            │ Move it under Review Rubric (completing  │ Full consistency between     │
│          │ effectiveness, a step-4 category — still lives under Skill Quality, so    │ the 1:1 mapping), or leave as-is; the    │ workflow steps and rubric    │
│          │ step 4's pointer doesn't reach it.                                        │ whole file loads anyway, so impact is    │ sections.                    │
│          │                                                                           │ minimal.                                 │                              │
├──────────┼───────────────────────────────────────────────────────────────────────────┼──────────────────────────────────────────┼──────────────────────────────┤
│ Low      │ The Low severity row was added to the template's Behavioural              │ Add Low rows to the remaining tables for │ Template self-consistent     │
│          │ Effectiveness table only; the Activation Quality, Workflow Design, and    │ uniformity.                              │ with the "Low = polish"      │
│          │ Recommendations tables still show High/Medium.                            │                                          │ guidance.                    │
└──────────┴───────────────────────────────────────────────────────────────────────────┴──────────────────────────────────────────┴──────────────────────────────┘

Strengths

• The category/attribute split is now the skill's organizing principle and it holds everywhere: workflow steps, rubric sections, and report template all use the same four-and-four structure.
• Every recommendation from the last two cycles has been applied; the skill has converged.
• Validation passes.

The skill is stable. Both remaining items are cosmetic — I'd consider the review cycle complete unless you want them applied.
```
