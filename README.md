# pstack Essentials (TDD & Unslop) Plugin

Portable AI coding agent plugin containing focused Test-Driven Development and prose-editing skills.

## Bundled Components

- `skills/tdd`: Focused failing-test-first workflow for bug fixes with clear, cheap local test paths.
- `skills/unslop`: Concrete prose cleanup checklist to cut AI clichés, filler, vague attributions, and over-compressed jargon from docs, RFCs, and PRs.

Architecture review skills (`interrogate`, `blast-radius`, `benchmark-checklist`, `show-me-your-work`) live in the standalone `Noosak/architecture-review` plugin.

## Verification

```sh
python -B scripts/verify_plugin.py --install-hooks
python -B scripts/verify_plugin.py
```

## Credits & Attribution

The `tdd` and `unslop` skills are adapted from `pstack` essentials; preserve upstream attribution and license terms when redistributing.
