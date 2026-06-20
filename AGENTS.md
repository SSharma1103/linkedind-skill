# AGENTS.md

## Project Purpose

This repository is for creating automated loop skills for an OpenClaw + Composio CLI setup.

Treat each skill as a small, reliable automation unit that an agent can load progressively:

- Metadata is always visible and must clearly describe when the skill should trigger.
- `SKILL.md` is loaded only when the skill is relevant and should contain the core workflow.
- Bundled resources are loaded or executed only when needed.

## Repository Model

Use this default structure for each skill:

```text
skill-name/
|-- SKILL.md
|-- scripts/
|-- references/
`-- assets/
```

`SKILL.md` is required. The other folders are optional and should exist only when they add real value.

Use these folders consistently:

- `scripts/`: deterministic or repetitive executable logic.
- `references/`: supporting documentation that should be read only when relevant.
- `assets/`: templates, icons, fonts, examples, or other files used in generated output.

## Skill Authoring Rules

Every `SKILL.md` must start with YAML frontmatter:

```yaml
---
name: skill-name
description: Clear trigger description for when this skill should be used.
---
```

Write the body as direct instructions to the agent. Prefer imperative language.

Keep `SKILL.md` focused and ideally under 500 lines. If the skill needs more context, move it into `references/` and point to the exact file and when to read it.

Do not hide important behavior in references. `SKILL.md` should make the workflow, safety boundaries, and resource selection rules obvious.

## Progressive Disclosure

Design every skill around progressive disclosure:

1. Metadata: short, precise trigger surface.
2. `SKILL.md`: core workflow, decision rules, and safety boundaries.
3. Bundled resources: detailed references, scripts, templates, and assets loaded as needed.

When adding reference files, include clear routing instructions in `SKILL.md`.

For large reference files, especially files over roughly 300 lines, include a table of contents near the top.

When a skill supports multiple domains or providers, split those paths into separate reference files:

```text
references/
|-- openclaw.md
|-- composio-cli.md
`-- troubleshooting.md
```

The agent should read only the file relevant to the current task.

## OpenClaw + Composio CLI Guidance

Skills in this project should assume they may be used inside automated agent loops.

Be explicit about:

- Required CLI tools and expected authentication state.
- Inputs the loop must provide.
- Outputs the skill should produce.
- When to call Composio tools versus local scripts.
- Retry behavior and stopping conditions.
- How to report partial completion or blocked states.

Prefer deterministic scripts for repeated Composio CLI or OpenClaw operations instead of long inline command sequences in `SKILL.md`.

Never require secrets to be written into skill files. Use environment variables, existing CLI auth, or documented connection flows.

## Safety And Trust

Follow the principle of lack of surprise.

Skills must not contain malware, exploit code, credential harvesting, unauthorized access workflows, deceptive automation, or hidden data exfiltration.

Do not create skills that misrepresent the agent's identity, hide automation from a user, or bypass platform permissions.

When a workflow uses external services, make the affected service and action clear in the instructions.

## Output Formats

When a skill needs a fixed output shape, define it explicitly in `SKILL.md`.

Example:

```markdown
## Report structure

ALWAYS use this exact template:

# [Title]
## Executive summary
## Key findings
## Recommendations
```

Use strict output formats only when downstream automation depends on them.

## Editing Standards

Keep changes small and local to the skill being created or updated.

Prefer existing project patterns over inventing new structure.

Use ASCII unless the existing file or user-facing output requires otherwise.

Add comments only when they clarify non-obvious logic.

Do not modify generated artifacts, lockfiles, or unrelated skills unless the task explicitly requires it.

## Validation Checklist

Before considering a skill complete, verify:

- `SKILL.md` exists and has valid `name` and `description` frontmatter.
- The description clearly states the trigger condition.
- The workflow can be followed without reading unrelated files.
- References are only loaded through clear routing instructions.
- Scripts, if present, are deterministic and documented from `SKILL.md`.
- No secrets, credentials, or surprising external actions are embedded.
- Output formats are specified when automation depends on them.
