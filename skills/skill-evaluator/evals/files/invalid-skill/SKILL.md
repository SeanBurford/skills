---
name: invalid-skill
---

# Invalid Skill

This fixture deliberately omits the required `description` frontmatter field,
so `skills-ref validate` fails on it. It exists only to test that
skill-evaluator reports a validation failure as a High finding without
fixing it.