# agent-skills

Portable AI agent skills for requirements discovery, review understanding, and
multi-phase execution.

This repository is the unified home for skills that should work across agent
CLIs such as Claude Code, Codex, Gemini CLI, OpenCode, and other runtimes that
can load Markdown-based skills. The skills are plain directories with
`SKILL.md` and optional `references/`, `agents/`, `examples/`, or
runtime-specific override files.

## Why This Exists

The core design principle is to separate two kinds of work:

```text
Understanding + judgment
  -> clarify the human intent, constraints, scope, and success criteria

Thinking + execution
  -> plan, implement, verify, and deliver the work
```

When these are mixed, agents often guess missing requirements and then execute
that guess confidently. These skills make the boundary explicit.

The first skill built around this idea is
[`requirements-interview`](skills/requirements-interview/). It runs a
Socratic requirements interview before implementation. Each question explains
why it matters and what the answer will affect. The interview produces an
editable ledger, PRD or brief, ADR candidates, and a handoff contract that a
later execution agent can use.

## Skills

| Skill | Purpose |
|---|---|
| [`requirements-interview`](skills/requirements-interview/) | Socratic requirements interview. Produces an Interview Ledger, PRD/brief, ADR candidates, and handoff contract in the user's working language. |
| [`pr-understanding-question`](skills/pr-understanding-question/) | Interactive PR understanding check. Generates questions from PR context and evaluates whether the reviewer understands the change before approving. |
| [`phase-harness`](skills/phase-harness/) | Multi-phase execution harness for large work. Splits implementation into phases with isolated roles and verification gates. |

## Repository Layout

```text
skills/
  requirements-interview/
  pr-understanding-question/
  phase-harness/

.apm/skills/
  <symlinks to skills/>   # APM package compatibility without duplicate source

examples/
rules-examples/
```

`skills/` is the human-facing source layout. `.apm/skills/` points to the same
skill directories so APM-style package consumers can install the collection
without maintaining duplicate files.

## Installation

### Manual, Runtime-Agnostic

Install any skill by copying its directory into the runtime's skill directory.

```bash
# Generic agent-skill location used by several runtimes
mkdir -p ~/.agents/skills
cp -R skills/requirements-interview ~/.agents/skills/

# Claude Code
mkdir -p ~/.claude/skills
cp -R skills/requirements-interview ~/.claude/skills/
```

Repeat with any skill name under `skills/`.

### APM

This repository includes APM-compatible primitives through `.apm/skills/`.
If your APM setup supports GitHub packages, install the collection from this
repository and target your runtime's skill output.

```bash
apm install hansonkim/agent-skills
```

For local development:

```bash
apm compile --validate --local-only
```

## Skill Design Rules

- Keep each skill self-contained.
- Put reusable context in `references/` instead of making `SKILL.md` too large.
- Avoid runtime-specific assumptions in the core skill.
- Put runtime-specific details in examples or user-level override rules.
- Preserve the user's working language for user-facing artifacts when the skill
  creates ledgers, PRDs, reports, or handoff documents.

## Legacy Repositories

These earlier repositories are kept as historical split locations:

- [`hansonkim/pr-understanding-question`](https://github.com/hansonkim/pr-understanding-question)
- [`hansonkim/claude-skills`](https://github.com/hansonkim/claude-skills)

New shared skills should land here first.

## License

MIT. See [LICENSE](LICENSE).
