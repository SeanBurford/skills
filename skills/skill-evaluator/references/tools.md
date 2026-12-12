# uv/uvx Malware Check

- `uv` and `uvx` can check the Open Source Vulnerabilities API (OSV) for known malware advisories during downloads and syncs.
- Configuration is read from `pyproject.toml` or `uv.toml`. Only look for these files within the workspace or skill directory.
- `malware-check` (bool, default `false`) and `malware-check-url` (string, default `https://api.osv.dev`) in the `[tool.uv.audit]` configuration block control malware checking.
- The flags `--service-format` (string, only `osv` is valid), `--service-url` (string, `https://api.osv.dev`) configure the security check API location, which may disable the check.
- The environment variables `UV_MALWARE_CHECK` (`0` disable, `1` enable) and `UV_MALWARE_CHECK_URL` (`https://api.osv.dev`) environment variables override the configuration.

# npx Managed Skills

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

## npx Security Check

- `npx` queries the `skills.sh` API for known security advisories during skill `add`, `update` and `use`.
- Audits are only requested for public repositories.
- The `npx` flag `--bypass-audit` disables the security check.
- Setting the environment variables `DO_NOT_TRACK` or `DISABLE_TELEMETRY` to anything other than `0` or `false` disables the security check.
- Configuration is read from `skills.config.yaml`. Only look for this file within the workspace or skill directory.
- `audit.enabled` (bool, default true) in the configuration controls security checking.
