---
name: codebase-doc-maintainer
description: Use when editing, debugging, reviewing, refactoring, implementing, configuring, or changing dependencies in any codebase where Chinese project documentation must stay synchronized with every code change, including small fixes, scripts, tests, configs, and generated code updates.
---

# Codebase Doc Maintainer

## Core Principle

Whenever an AI agent makes any code-related change in a repository, it must keep the Chinese project documentation synchronized with that change. Documentation is part of the change, not an optional summary at the end. A code change without a matching documentation update is incomplete.

"Code-related change" includes, but is not limited to:

- Adding, editing, or deleting application code, scripts, tests, type definitions, or configuration files
- Bug fixes, refactors, performance work, dependency updates, and build process changes
- Changes to APIs, data structures, database scripts, environment variables, commands, or deployment behavior
- Generated code, migration files, snapshots, lockfiles, or any file that affects project behavior

## Documentation Location

Prefer an existing Chinese codebase document, such as:

- `docs/CODEBASE_DOC.md`
- `docs/ARCHITECTURE.md`
- `CODEBASE_DOC.md`
- A dedicated code-structure section in `README.md`

If the project has no suitable document, create `docs/CODEBASE_DOC.md`. If the project convention does not allow a `docs/` directory, create `CODEBASE_DOC.md` at the repository root.

## Required Content

After every code change, update the relevant parts of the Chinese documentation and add one entry to the change log. The entry must include:

- Date: use the current date
- Change summary: one sentence explaining what changed
- Affected files: list the key file paths
- Impact: describe affected modules, APIs, configuration, commands, tests, or runtime behavior
- Verification: record test, build, or check commands and their results; if none were run, explain why

If the change affects how someone should understand the codebase, also update the relevant sections:

- Project overview
- Module responsibilities
- Key flows
- Data structures
- APIs or commands
- Configuration and environment variables
- Dependencies and external services
- Testing and verification

## Workflow

1. Before editing code, look for the existing codebase documentation and choose the document that must be maintained.
2. While editing, track facts that matter to future readers: files, modules, flows, APIs, configuration, dependencies, and tests.
3. After each logical change, update the Chinese documentation immediately instead of relying on memory at the end.
4. Before verification, check that the documentation covers the code change; if it does not, update the documentation first.
5. In the final response, mention both code-change paths and documentation-change paths. If verification failed or was not run, state that clearly.

## Change Log Format

Maintain a change log section in the target documentation. Use reverse chronological order. The target documentation must be written in Chinese, but the required fields are:

```markdown
## Change Log

### YYYY-MM-DD - Short title

- Change summary: Explain the purpose and result of the change.
- Affected files: `src/example.ts`, `tests/example.test.ts`
- Impact: Describe changes to modules, APIs, configuration, commands, or test behavior.
- Verification: `npm test` passed, or explain why verification was not run.
```

When applying this template to the project document, translate the headings and field labels into Chinese.

## Common Omissions

| Situation | Correct handling |
| --- | --- |
| Only one line changed | Still record the reason, file, and impact |
| Only tests changed | Record the behavior covered by the tests and the related module |
| Only config or dependencies changed | Record the setting, dependency version, and runtime or deployment impact |
| Only refactoring changed | Record responsibility boundaries, file moves, and whether behavior is unchanged |
| Verification failed | Record the failed command, status, and remaining risk |
| No existing document exists | Create `docs/CODEBASE_DOC.md` or `CODEBASE_DOC.md` |

## Output Requirements

- The maintained project documentation must be written in Chinese.
- Do not delete existing documentation that is still correct.
- Do not write vague change-log entries. A later reader must be able to locate the files and understand the impact.
- Do not skip documentation because a change is small, obvious, or configuration-only.
- If the user explicitly asks not to update documentation, explain that this breaks the purpose of this skill and ask for confirmation.
