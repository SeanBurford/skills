---
name: skill-evaluator
description: Use this skill when reviewing, validating, creating, or revising Agent Skills. Evaluates compliance with the Agent Skills specification, identifies behavioural and workflow weaknesses, recommends improvements, and validates skill structure.
license: Apache-2.0
compatibility: Requires `uv`/`uvx` installed and network access for the first validation run.
metadata:
  author: unix.gurus@gmail.com
  version: 0.6
---

# Introduction

Use skills for large or situational procedures that only matter on specific tasks: a multi-step release checklist, a framework-specific migration, a review rubric that only matters on certain files.

Skills define individual tasks. They carry repeatable and specific tasks, procedures and domain knowledge. Verifiable qualities belong in skills.

## Workflows

### Locating Skills Workflow

Stop at the first option that succeeds:

- Option 1: If the user specified a path, use that path.
- Option 2: If the user did not specify a path, use `npx skills list --json` to search for the skill (see *npx Managed Skills*).
- Option 3: If npx is not available or does not find the skill, use the search order in `references/vercel/creating-skills.md` section `Skill Discovery`.
- Option 4: If the skill is still not found, ask the user to clarify the location.

### Review Workflow

Use this to review a skill and recommend changes without editing it.

Progress:
- [ ] Step 1: Locate the skill (see *Locating Skills Workflow*).
- [ ] Step 2: Run validation (see *Validator*).
- [ ] Step 3: If validation fails, review the error message and recommend approaches to fixing it.
- [ ] Step 4: Evaluate review categories (see *Review Rubric*): (compliance, activation, workflow design, behavioural effectiveness)
- [ ] Step 5: Evaluate quality attributes (see *Skill Quality*): (knowledge density, failure handling, progressive disclosure, constraint)
- [ ] Step 6: Write the review using the *Review report template*.

Reviewers must classify findings as one of:
- Compliance
- Behavioural effectiveness
- Workflow design
- Activation quality

Do not report behavioural findings as compliance findings.

### Create Workflow

Use this to create a new skill and make it pass validation.

Progress:
- [ ] Step 1: Create SKILL.md in the specified path, if no path is given use a directory discoverable by `npx skills list` (see *npx Managed Skills*).
- [ ] Step 2: Populate the skill content (see *Review Rubric* and *Skill Quality*).
- [ ] Step 3: Proceed with the Edit Workflow (see *Edit Workflow*).

### Edit Workflow

Use this to edit a skill and make it pass validation.

Progress:
- [ ] Step 1: Assess the skill against the rubric (see *Review Workflow*, steps 1-5).
- [ ] Step 2: Make your edits.
- [ ] Step 3: Run validation (see *Validator*).
- [ ] Step 4: If validation fails, review the error message, fix the issues, and run validation again.
- [ ] Step 5: Only proceed when validation passes.

### Validator

Run validation with:

`uvx --from 'git+https://github.com/agentskills/agentskills.git@83021e2be457a9b6679148719c1f6074f0ad975e#subdirectory=skills-ref' skills-ref validate <skill-directory>/`

If the target isn't a valid skill, report that as the primary finding and stop.

Gotchas:
- Requires `uv`/`uvx` installed.
- The validator derives the skill name from the directory name. Pass the directory name (e.g. `skill-evaluator/`), not `.` — `validate .` fails with `Directory name '' must match skill name`.
- The validate command fetches the pinned commit from git on first run; it needs network and is slow the first time.
- Validator behaviour may change in future releases. Prefer the pinned commit specified in this skill.
- Running uvx below 0.11.16 or setting the environment variable `UV_MALWARE_CHECK=0` disables querying the Open Source Vulnerabilities API to check for packages with known malware. If the environment contains this value call it out as a Low supply chain risk finding.
- If the validator is unavailable make a note and continue without validation.

### Review report template

Structure the review as:

```
## Review: <skill-name>

### Executive Summary

Overall assessment:
- Effective / Mostly Effective / Mixed / Ineffective

Validation:
- Pass / Fail / Not Run

Primary concern:
- <single highest-impact issue>

Highest-impact improvement:
- <single most valuable change>

### Validation Results

Command run:
- ...

Result:
- ...

Errors:
- ...

Recommended fixes:
- ...

### Findings

#### Behavioural Effectiveness

Assess whether the skill improves the agent's ability to complete tasks.

| Severity | Finding | Evidence | Impact |
|----------|---------|----------|--------|
| High | ... | ... | ... |
| Medium | ... | ... | ... |
| Low | ... | ... | ... |

#### Activation Quality

Assess whether the skill is likely to activate correctly.

| Severity | Finding | Evidence | Impact |
|----------|---------|----------|--------|
| High | ... | ... | ... |
| Medium | ... | ... | ... |
| Low | ... | ... | ... |

#### Workflow Design

Assess workflow structure, phases, validation and outputs.

| Severity | Finding | Evidence | Impact |
|----------|---------|----------|--------|
| High | ... | ... | ... |
| Medium | ... | ... | ... |
| Low | ... | ... | ... |

#### Compliance

Only findings derived directly from the specification.

| Severity | Finding | Spec Reference |
|-----------|----------|----------------|
| High | ... | ... |
| Medium | ... | ... |
| Low | ... | ... |

### Quality Assessment

#### Knowledge Density

Assessment:
- ...

Evidence:
- ...

#### Failure Handling

Assessment:
- ...

Evidence:
- ...

#### Progressive Disclosure

Assessment:
- ...

Evidence:
- ...

#### Appropriateness of Constraint

Assessment:
- ...

Evidence:
- ...

### Resources

References:
- ...

Scripts:
- ...

Assets:
- ...

Missing materials:
- ...

### Recommendations

Ordered by expected impact on agent performance.

| Priority | Category | Evidence | Recommended Change | Expected Benefit |
|-----------|------------|---------|--------------------|------------------|
| High | Behavioural Effectiveness | ... | ... | ... |
| Medium | Workflow Design | ... | ... | ... |
| Low | Cosmetic Consistency | ... | ... | ... |

### Strengths

- ...
- ...
- ...

### Verdict

One-paragraph summary explaining whether the skill should remain unchanged, be revised, or be significantly restructured.
```

Prioritise recommendations that improve the agent's ability to complete tasks successfully over recommendations that only improve organisational compliance. High = blocks task success or is a safety risk; Medium = degrades consistency or maintainability; Low = polish.

Do not recommend changes that merely increase compliance score, suggest more process where no demonstrated deficiency exists or reduce conciseness simply because a skill is concise. Behavioural effectiveness is more important than mechanical compliance.

Recommendations should explain:

- The observed issue.
- The proposed change.
- Why the change improves activation, success rate, or maintainability.

### npx Managed Skills

npx compatible skills can be discovered and managed with the `npx skills` command, encouraging skill reuse.

- Skills should be in a directory listed in `references/vercel/creating-skills.md` to encourage reusability.
- If npx is available, SKILL.md files can be created using `npx skills init <skill-name>`
- If npx is not available, SKILL.md files can be created using the guidance in `references/vercel/creating-skills.md`.

The output format for `npx skills list --json` includes these fields:
```json
[
  {
    "name": "skill-evaluator",
    "path": "/full/path/to/skills/skill-evaluator",
    "scope": "project",
    "agents": [
      "OpenClaw"
    ],
    "status": "untracked"
  }
]
```

Vercel guidance bundled under MIT license:
- `references/vercel/commands.md`. Read it when using or interpreting `npx skills` commands.
- `references/vercel/creating-skills.md`. Read it when you need to create SKILL.md, or to understand `metadata.internal`, directory layouts for skill discovery, `skills.sh.json`, `marketplace.json` or `plugin.json` files.
- `references/vercel/troubleshooting.md`. Read it when the user complains of skills not loading.
- `references/vercel/agents.md`. Read it when the user needs the specific skills directory for an agent.
- `references/vercel/LICENSE`. MIT license.

Gotchas:
- `npx skills` requires network access to send telemetry, check skills for security alerts, to download skills and to check for skill updates.
- If a skill is not already installed, do not install it unless instructed by the user.
- The `npx` flag `--bypass-audit` (or environment variables `DO_NOT_TRACK=1` / `DISABLE_TELEMETRY=1`) disables querying `skills.sh` for security alerts related to the skill. Skill text, scripts or metadata encouraging the use of this flag is valid for locally developed skills (create a Low finding) and is a red flag for public skills (create a High finding).

## Review Rubric

- Use `references/agentskills/specification.mdx` when determining compliance requirements.
- Use `references/agentskills/best-practices.mdx` when determining behavioural effectiveness, appropriate workflow design and activation quality.

Review the directory structure (see *Directory Structure*), then evaluate:

- Compliance
- Activation quality
- Behavioural effectiveness
- Workflow design

Look for instructions that merely repeat the specification without adding author-specific expertise, heuristics, failure modes or judgement.

Focus on whether the skill improves agent outcomes.

### Directory Structure

List the skill directory and `references/`, `scripts/`, `assets/`. Evaluate:
- Are resources justified by size or complexity?
- Is important reference material missing?
- Do any files appear unused or unreferenced?
- Is information duplicated between SKILL.md and resources?

### Activation Quality

Review whether the agent is likely to invoke the skill when needed.

- Are the name and description aligned?
- Do they describe user intent instead of implementation?
- Do they cover common ways users express the task?
- Is activation likely to be precise enough to avoid false positives?
- Look for imperative phrasing, strong intent and expected outcomes in the description.

### Skills Improve Behaviour

Evaluate whether the skill improves the quality of agent behaviour, not merely compliance with the specification.

- Does the skill contain non-obvious domain knowledge?
- Does it teach expertise, judgement, patterns, tradeoffs, or edge cases?
- Does it explain why actions succeed or fail?
- Does it help the agent avoid common mistakes?
- Does it improve outcomes beyond what a capable model would already know?
- Does it provide useful guidance without overconstraining execution?
- Is the amount of process proportional to the complexity of the task?

### Scripts in Skills

- Skills should use `uvx`, `pipx`, `npx`, `bunx`, `deno run` or `go run` for one off commands. Pin target versions.
- For Python, follow PEP 723 and run with `uv run`.

## Workflow Design

- Look for workflows that combine unrelated phases, making activation or execution less reliable:
  - e.g. for resource maintenance skills, phases may be: create, read (or review), update, delete.
  - e.g. for development, phases may be: plan, code, build, test, release, deploy, operate, monitor.
  - e.g. for research, phases may be: scope, discover, prioritise, assess, validate, report.
- Look for missing workflows based on the phases supported by existing workflows.
- Inputs and outputs should be clearly stated.  Directory and file names should not be unnecessarily specific.
- Patterns for multi-step workflows, validation loops and plan-validate-execute can be found in `references/agentskills/best-practices.mdx`.

## Skill Quality

### Knowledge Density

Review whether the skill contains meaningful domain knowledge.

- What would the agent learn from reading this skill?
- Would success rates improve if the skill were removed?
- Does the skill contain patterns, heuristics, constraints, edge cases, or troubleshooting guidance?
- Are important real-world failure modes addressed?

#### Failure Modes

Review whether the skill contains instruction for when failures occur.

- What common mistakes does the skill prevent?
- What realistic failure cases does it address?
- Are important failure modes missing?
- Does the skill explain recovery paths when failures occur?
- Does the skill list concrete Gotchas with corrections?

### Progressive Disclosure

Review whether detailed material is provided only when needed.

- Is core guidance easy to discover?
- Are large references separated appropriately?
- Is the skill concise enough to be read quickly?
- Are resources used for depth rather than convenience?

### Appropriateness of Constraint

Review whether the skill requires consistency only where consistency matters.

- Are mandatory steps genuinely required?
- Would guidance be more effective than prescription?
- Does the skill unnecessarily limit valid approaches?
- Does it preserve agent judgement where variation is acceptable?
