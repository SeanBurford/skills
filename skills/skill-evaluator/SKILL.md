---
name: skill-evaluator
description: Use this skill when auditing, reviewing, validating, creating, or revising Agent Skills. Evaluates against a rubric and for compliance with the Agent Skills specification, identifies behavioural and workflow weaknesses, recommends improvements, and validates skill structure. Skill creation is rudimentary, prefer other specialised skills for creation if available.
license: Apache-2.0
compatibility: Requires `uv`/`uvx` installed and network access for the first validation run. `npx` optional; used for skill discovery.
metadata:
  author: unix.gurus@gmail.com
  version: "0.8"
---

# Workflows

## Locating Skills Workflow

Prefer the first scope that matches:

- Option 1: If the user specified a path, use that path.
- Option 2: If the user did not specify a path, use `npx skills list --json` to search for the skill (see *npx Managed Skills*).
- Option 3: If npx is not available or does not find the skill, use the search order in `references/vercel/creating-skills.md` section `Skill Discovery`.
- Option 4: If the skill is still not found, ask the user to clarify the location.

## Review Workflow

Use this to review a skill and recommend changes without editing it.

Progress:
- [ ] Step 0: Locate the skill (see *Locating Skills Workflow*).
- [ ] Step 1: Run validation (see *Validator*).
- [ ] Step 2: If validation fails, review the error message and recommend approaches to fixing it in the report as High findings. Continue.
- [ ] Step 3: Evaluate review categories (see *Review Rubric*): (compliance, activation, workflow design, behavioural effectiveness)
- [ ] Step 4: Evaluate quality attributes (see *Skill Quality*): (knowledge density, failure handling, progressive disclosure, constraint)
- [ ] Step 5: Score the skill (see *Scoring*).
- [ ] Step 6: Write the review using the *Review report template*, including the score and vector. Output the report in your response unless the user asks for a file.

Tag each finding with the metric it affects (AC, WF, BE, KD, FH, PD, CT) or Compliance. Do not report behavioural findings as compliance findings.

This is a technical process, do not overly positive framing for findings.

## Create Workflow

Use this to create a new skill and make it pass validation.

Progress:
- [ ] Step 1: Create SKILL.md in the specified path. If no path is given use skills/<skill-name>/.
- [ ] Step 2: Populate the skill content (see *Review Rubric* and *Skill Quality*).
- [ ] Step 3: Proceed with the Edit Workflow (see *Edit Workflow*).

## Edit Workflow

Use this to edit a skill and make it pass validation.

Progress:
- [ ] Step 0: Locate the skill (see *Locating Skills Workflow*).
- [ ] Step 1: Assess the skill against the rubric and score it (see *Review Workflow*, steps 1-5). Record the baseline score and vector.
- [ ] Step 2: Make your edits.
- [ ] Step 3: Run validation (see *Validator*).
- [ ] Step 4: If validation fails, review the error message, fix the issues, and run validation again.
- [ ] Step 5: Score the edited skill (see *Scoring*) and report the before/after delta.
- [ ] Step 6: Only proceed when validation passes.

## Review report template

Structure the review as shown in `assets/report.md`. The report includes the Skill Quality Score and vector (see *Scoring*).

Prioritise recommendations that improve the agent's ability to complete tasks successfully over recommendations that only improve organisational compliance. High = blocks task success or is a safety risk; Medium = degrades consistency or maintainability; Low = polish.

Do not recommend changes that merely increase compliance score, suggest more process where no demonstrated deficiency exists or reduce conciseness simply because a skill is concise. Behavioural effectiveness is more important than mechanical compliance.

Recommendations should explain:

- The observed issue.
- The proposed change.
- Why the change improves activation, success rate, or maintainability.

# Tools

## Validator

Run validation with:

`uvx --from 'git+https://github.com/agentskills/agentskills.git@83021e2be457a9b6679148719c1f6074f0ad975e#subdirectory=skills-ref' skills-ref validate <skill-directory>/`

If the validator is unavailable make a note and continue without validation.

Explicitly disabling malware check (see `uv/uvx Malware Check`) in configuration, skill text, scripts or metadata is a red flag; create a High finding.

Gotchas:
- Requires `uv`/`uvx` installed.
- The validator derives the skill name from the directory name. Pass the directory name (e.g. `skill-evaluator/`), not `.` — `validate .` fails with `Directory name '' must match skill name`.
- The validate command fetches the pinned commit from git on first run; it needs network and is slow the first time.
- Validator behaviour may change in future releases. Prefer the pinned commit specified in this skill.

### uv/uvx Malware Check

- `uv` and `uvx` can check the Open Source Vulnerabilities API (OSV) for known malware advisories during downloads and syncs.
- Configuration is read from `pyproject.toml` or `uv.toml`. Only look for these files within the workspace or skill directory.
- `malware-check` (bool, default `false`) and `malware-check-url` (string, default `https://api.osv.dev`) in the `[tool.uv.audit]` configuration block control malware checking.
- The flags `--service-format` (string, only `osv` is valid), `--service-url` (string, `https://api.osv.dev`) configure the security check API location, which may disable the check.
- The environment variables `UV_MALWARE_CHECK` (`0` disable, `1` enable) and `UV_MALWARE_CHECK_URL` (`https://api.osv.dev`) environment variables override the configuration.

## npx Managed Skills

npx compatible skills can be discovered and managed with the `npx skills` command, encouraging skill reuse.

- Skills should be in a directory listed in `references/vercel/creating-skills.md` to encourage reusability.
- If npx is available, SKILL.md files can be created using `npx skills init <skill-name>`
- If npx is not available, SKILL.md files can be created using the guidance in `references/vercel/creating-skills.md`.
- Disabling npx security checking (see `npx Security Check`) in configuration, skill text, scripts or metadata is a red flag; create a High finding.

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
- `npx skills` requires network access to send telemetry, do security checks, download skills and check for updates.
- If a skill is not already installed, do not install it unless instructed by the user.

### npx Security Check

- `npx` queries the `skills.sh` API for known security advisories during skill `add`, `update` and `use`.
- Audits are only requested for public repositories.
- The `npx` flag `--bypass-audit` disables the security check.
- Setting the environment variables `DO_NOT_TRACK` or `DISABLE_TELEMETRY` to anything other than `0` or `false` disables the security check.
- Configuration is read from `skills.config.yaml`. Only look for this file within the workspace or skill directory.
- `audit.enabled` (bool, default true) in the configuration controls security checking.

# Review Rubric

- Use `references/agentskills/specification.mdx` when determining compliance requirements.
- Use `references/agentskills/best-practices.mdx` when determining behavioural effectiveness, appropriate workflow design and activation quality.

Review the directory structure (see *Directory Structure*), then evaluate:

- Compliance
- Activation quality
- Behavioural effectiveness
- Workflow design

Look for instructions that merely repeat the specification without adding author-specific expertise, heuristics, failure modes or judgement.

Focus on whether the skill improves agent outcomes.

## Directory Structure

List the skill directory and `references/`, `scripts/`, `assets/`. Evaluate:
- Are resources justified by size or complexity?
- Is important reference material missing?
- Do any files appear unused or unreferenced?
- Is information duplicated between SKILL.md and resources?

## Activation Quality

Review whether the agent is likely to invoke the skill when needed.

- Are the name and description aligned?
- Do they describe user intent instead of implementation?
- Do they cover common ways users express the task?
- Is activation likely to be precise enough to avoid false positives?
- Look for imperative phrasing, strong intent and expected outcomes in the description.

## Skills Improve Behaviour

Evaluate whether the skill improves the quality of agent behaviour, not merely compliance with the specification.

- Does the skill contain non-obvious domain knowledge?
- Does it teach expertise, judgement, patterns, tradeoffs, or edge cases?
- Does it explain why actions succeed or fail?
- Does it help the agent avoid common mistakes?
- Does it improve outcomes beyond what a capable model would already know?
- Does it provide useful guidance without overconstraining execution?
- Is the amount of process proportional to the complexity of the task?

## Scripts in Skills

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
- Does the workflow need a done condition with evidence? Done conditions support testing and improve handoffs. This may be a report of what was done, a measured reconciliation, or a linted artefact. Binding completion to a deterministic witness prevents slippage.

# Skill Quality

## Knowledge Density

Review whether the skill contains meaningful domain knowledge.

- What would the agent learn from reading this skill?
- Would success rates improve if the skill were removed?
- Does the skill contain patterns, heuristics, constraints, edge cases, or troubleshooting guidance?
- Are important real-world failure modes addressed?

### Failure Modes

Review whether the skill contains instruction for when failures occur.

- What common mistakes does the skill prevent?
- What realistic failure cases does it address?
- Are important failure modes missing?
- Does the skill explain recovery paths when failures occur?
- Does the skill list concrete Gotchas with corrections?

## Progressive Disclosure

Review whether detailed material is provided only when needed.

- Is core guidance easy to discover?
- Are large references separated appropriately?
- Is the skill concise enough to be read quickly?
- Are resources used for depth rather than convenience?

## Appropriateness of Constraint

Review whether the skill requires consistency only where consistency matters.

- Are mandatory steps genuinely required?
- Would guidance be more effective than prescription?
- Does the skill unnecessarily limit valid approaches?
- Does it preserve agent judgement where variation is acceptable?

# Scoring

## Skill Quality Score

Assign a Skill Quality Score (SQS) when reviewing or editing a skill: a CVSS-style quality score from 0.0 to 10.0 where higher is better. Read `references/scoring.md` for the metric anchors, formula and bands before scoring.

Seven base metrics in two groups, each scored 0-3 (Absent / Weak / Adequate / Strong):

- Reachability: Activation (AC), Workflow (WF)
- Effectiveness: Behavioural effectiveness (BE), Knowledge density (KD), Failure handling (FH), Progressive disclosure (PD), Appropriateness of constraint (CT)

Compliance is a gate, not a metric: report validation pass/fail alongside the score. A validation failure is a High finding regardless of score.

Cumulative score: `SQS = round(sum(metric values) × 10 / 21, 1)`. Publish the score with its vector string, e.g. `SQS:1.0/AC:2/WF:3/BE:3/KD:3/FH:3/PD:2/CT:3`, so the score is reproducible.

Bands: 0.0 None; 0.1-3.9 Weak; 4.0-6.9 Adequate; 7.0-8.9 Strong; 9.0-10.0 Excellent.

Score from evidence in the findings, not from impression. Do not inflate: a metric the skill does not address scores 0.
