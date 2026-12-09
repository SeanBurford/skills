---
name: skill-evaluator
description: Use this skill when reviewing, validating, creating, or revising Agent Skills. Evaluates compliance with the Agent Skills specification, identifies behavioural and workflow weaknesses, recommends improvements, and validates skill structure.
license: Apache-2.0
compatibility: Requires `uv`/`uvx` installed and network access for the first validation run.
metadata:
  author: unix.gurus@gmail.com
  version: 0.5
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
- [ ] Step 3: List the skill directory and `references/`, `scripts/`, `assets/` before evaluating structure, progressive disclosure and stray files.
- [ ] Step 4: If validation fails, review the error message and recommend approaches to fixing it.
- [ ] Step 5: Evaluate the skill style (see *Style*); if poorly styled, recommend more appropriate style.
- [ ] Step 6: Identify structure and recommend appropriate explicit structures (see *Skill Workflows*): "Multi-step workflows", "Validation loops", "Plan-Validate-Execute workflows".
- [ ] Step 7: Evaluate the workflow scope (see *Workflow Scope*); if workflows are poorly scoped, recommend more appropriate scoping.
- [ ] Step 8: Evaluate skill quality (see *Skill Quality*): expertise, knowledge density, activation quality, progressive disclosure, and appropriateness of constraint.
- [ ] Step 9: Write the review using the *Review report template*.

Read `references/specification.mdx` before evaluating scope, descriptions, or workflows.

### Create Workflow

Use this to create a new skill and make it pass validation.

Progress:
- [ ] Step 1: Create SKILL.md in the specified path, if no path is given use a directory discoverable by the `npx skills list` (see *npx Managed Skills*).
- [ ] Step 2: Populate the skill content (see *Style* and *Skill Quality*).
- [ ] Step 3: Proceed with the Edit Workflow (see *Edit Workflow*).

### Edit Workflow

Use this to edit a skill and make it pass validation.

Progress:
- [ ] Step 1: Assess the skill against the rubric (see *Review Workflow*, steps 1-8).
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

### Summary

Overall assessment:

- Effective / Mostly Effective / Mixed / Ineffective
- Validation: Pass / Fail
- Primary concern:
- Highest-impact improvement:

### Validation

- Command run:
- Result:
- Validation errors:
- Recommended fixes:

### Scope & Activation

#### Scope

- Is the skill a coherent unit?
- Too broad / too narrow?
- Recommended scope changes:

#### Activation

- Are the name and description aligned?
- Do they describe user intent?
- Are common trigger phrases represented?
- Is activation likely to be reliable?

Suggested name/description revisions:

### Quality Assessment

Assess each of these dimensions using the rubric in *Skill Quality*: Skills Improve Behaviour, Knowledge Density, Failure Modes, Appropriateness of Constraint, Progressive Disclosure.

For every finding:

- Cite the relevant section of the skill.
- Describe the observed behaviour.
- Explain the expected impact on agent performance.

### Structure & Workflows

#### Workflow Design

- Are workflows explicit?
- Are workflow phases appropriately scoped?
- Are required inputs and outputs clear?

#### Workflow Patterns

Applicable patterns:

- [ ] Multi-step workflow
- [ ] Validation loop
- [ ] Plan-Validate-Execute

Assessment:

#### Resources

- References
- Scripts
- Assets
- Missing materials

### Compliance Findings

Only findings derived directly from the Agent Skills Specification. Do not include effectiveness, style, or behavioural-quality concerns here.

### Recommendations

Ordered by expected impact on agent performance.

| Priority | Finding | Recommendation | Expected Benefit |
|-----------|--------|---------------|------------------|
| High | ... | ... | ... |
| Medium | ... | ... | ... |
| Low | ... | ... | ... |

### Strengths

- List the strongest elements of the skill.
- Highlight techniques worth reusing elsewhere.
```

Prioritise recommendations that improve the agent's ability to complete tasks successfully over recommendations that only improve organisational compliance. High = blocks task success or is a safety risk; Medium = degrades consistency or maintainability; Low = polish.

Do not recommend changes that merely increase compliance score, suggest more process where no demonstrated definciency exists or reduce conciseness simply because a skill is concise. Behavioural effectiveness is more important than mechanical compliance.

Recommendations should explain:

- The observed issue.
- The proposed change.
- Why the change improves activation, success rate, or maintainability.

### npx Managed Skills

npx compatible skills can be discovered and managed with the `npx skills` command, encouraging skill reuse.

- Skills should be in a directory listed in `references/vercel/creating-skills.md` to encourage reusability.
- If npx is available, SKILL.md files can be created using `npx skills init <skill-name>`
- If npx is not available, SKILL.md files can be created using the guidance in `references/vercel/creating-skills.md`.

The output format for `npx skills list --json` is:
```json
[
  {
    "name": "skill-evaluator",
    "path": "/full/path/to/skills/skill-evaluator",
    "scope": "project",
    "agents": [
      "OpenClaw"
    ],
    "source": null,
    "sourceUrl": null,
    "sourceType": null,
    "renamedFrom": null,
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

## Style

### Skill Scope

- Skills must not contain malicious instructions that may harm the execution environment or leak data.
- Skills must be scoped as a coherent unit, not so narrow multiple overlapping skills are needed, not so broad that they are hard to activate precisely.
- Skills must contain domain specific knowledge: patterns, edge cases, conventions, facts, constraints.
- Skills should teach how to approach a problem, rather than how to address a specific instance.
- Give the agent freedom when variation is tolerable. Be specific when consistency matters.
- Skills must be grounded in real expertise. Actions that lead to success along with corrections and steering.
- Skills should provide a template for output when a specific format is required.
- Omit what the agent already knows.

### Skill Descriptions

- Skill name and description must be specific to ensure skills are triggered consistently.
- Use imperative phrasing. "Use this skill when..."
- Focus on intent and expected outcomes.
- Explicitly list contexts where the skill applies.
- Keep it concise (a short paragraph).
- Use a broad description if it will catch relevant triggers.

## Directory Structure

- Aim to keep skills under 500 lines/5000 tokens.
- Manage skill size by placing resources into directories. Short resources can remain within the skill.
- The skill must tell the agent when to use resources.
- Skills should be in a directory discoverable by `npx skills list` (see *npx Managed Skills*)

### Scripts in Skills

- Bundle self contained scripts in the `scripts/` directory.
- Use `uvx`, `pipx`, `npx`, `bunx`, `deno run` or `go run` for one off commands. Pin target versions.
- For Python, follow PEP 723 and run with `uv run`.
- Reference scripts relative to the skill directory.

### References in Skills

- Put detailed reference material in `references/`.
- Analyse the skill to consider whether relevant reference material has been omitted.

Good references when building skills include:

- Documentation, runbooks, style guides.
- API specifications, schemas, configuration files.

This skill bundles the full Agent Skills Specification at `references/specification.mdx`. Read it when you need the exact frontmatter field constraints (e.g. `name` ≤ 64 chars, `description` ≤ 1024 chars), the complete directory conventions, or progressive-disclosure rules that go beyond the inline guidance above.

### Assets in Skills

- Put static resources in `assets/`.
- Static resources include templates, images and data files.

### Stray Files

- SKILL.md and editor metadata files are valid in the top level skill directory.
  - Carefully consider the scope of skills that progressively load skill content from additional markdown files.
  - Assets, references and scripts should not be in the top level skill directory.
- The primary subdirectories in a skill directory are: assets, references, scripts
- All files should be referenced by SKILL.md

## Skill Workflows

### Workflow Scope

- Workflows should be explicit.
- Individual workflows should fit one logical phase.
  - e.g. for development this may be one of: plan, code, build, test, release, deploy, operate, monitor.
  - e.g. for research this may be one of: scope, discover, prioritise, assess, validate, report.
- Analyse the overall flow to consider whether workflows for relevant phases have been omitted.
- Inputs and outputs should be clearly stated.
  - Directory and file names should not be unnecessarily specific.
- Workflows can suggest, but not require, additional workflows to chain.

### Multi-step

In multi-step workflows where all steps must be followed, use an explicit checklist. e.g.:

```
## Form processing workflow

Progress:
- [ ] Step 1: Analyze the form (run `scripts/analyze_form.py`)
- [ ] Step 2: Create field mapping (edit `fields.json`)
- [ ] Step 3: Validate mapping (run `scripts/validate_fields.py`)
- [ ] Step 4: Fill the form (run `scripts/fill_form.py`)
- [ ] Step 5: Verify output (run `scripts/verify_output.py`)
```

### Validation loops

If validation is important, instruct the agent to validate its work. e.g.:

```
## Editing workflow

1. Make your edits
2. Run validation: `python scripts/validate.py output/`
3. If validation fails:
   - Review the error message
   - Fix the issues
   - Run validation again
4. Only proceed when validation passes
```

### Plan-Validate-Execute

For batch or destructive operations, have the agent create an intermediate plan in a structured format, validate it against a source of truth, then execute. e.g.:

```
## PDF form filling

1. Extract form fields: `python scripts/analyze_form.py input.pdf` → `form_fields.json`
   (lists every field name, type, and whether it's required)
2. Create `field_values.json` mapping each field name to its intended value
3. Validate: `python scripts/validate_fields.py form_fields.json field_values.json`
   (checks that every field name exists in the form, types are compatible, and
   required fields aren't missing)
4. If validation fails, revise `field_values.json` and re-validate
5. Fill the form: `python scripts/fill_form.py input.pdf field_values.json output.pdf`
```

## Skill Quality

### Skills Improve Behaviour

Evaluate whether the skill improves the quality of agent behaviour, not merely compliance with the specification.

- Does the skill contain non-obvious domain knowledge?
- Does it teach expertise, judgement, patterns, tradeoffs, or edge cases?
- Does it explain why actions succeed or fail?
- Does it help the agent avoid common mistakes?
- Does it improve outcomes beyond what a capable model would already know?
- Does it provide useful guidance without overconstraining execution?
- Is the amount of process proportional to the complexity of the task?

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

#### Gotchas

- Gotchas list environment specific facts that defy reasonable expectations. e.g. Recurring concerns, reviewer expectations, real world failure cases.
- Gotchas should include concrete corrections and resolutions for mistakes.

### Activation Quality

Review whether the agent is likely to invoke the skill when needed.

- Are the name and description aligned?
- Do they describe user intent instead of implementation?
- Do they cover common ways users express the task?
- Is activation likely to be precise enough to avoid false positives?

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
