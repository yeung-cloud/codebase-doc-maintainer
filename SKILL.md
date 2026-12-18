---
name: codebase-doc-maintainer
description: Apply when implementing, fixing, optimizing, refactoring, configuring, testing, debugging, reviewing, or planning changes in a codebase. Decide whether a formal Chinese Markdown requirement record is justified by the scope, maintain existing documentation only when necessary, and enforce independent risk-based code review and evidence-based verification without requiring a new document for routine work.
---

# Codebase Doc Maintainer

## 1. Core rules

- Classify documentation by the scope and lasting design significance of the task; classify review and testing separately by actual risk.
- Do not create Markdown files, append a mechanical change-log entry, or maintain a second copy of a task merely because code changed.
- Keep existing documentation accurate when facts readers rely on have changed. Avoid rewriting correct information.
- Treat these rules as the default documentation workflow alongside the effective global development rules. Respect explicit user instructions and project-specific constraints; never relax safety or authorization boundaries.

## 2. Documentation decision

Make the decision during scope assessment and reassess only if the scope materially changes.

| Class | Examples | Required handling |
| --- | --- | --- |
| Routine change | Small bug fix, UI text/style, ordinary business adjustment, CRUD/API adjustment, SQL or performance optimization, dependency/config changes, local refactoring, additional tests, technical investigation | Explain the work and evidence in the current conversation. Do not create a process Markdown file or append a routine log entry. Update existing documentation only if it would otherwise be incorrect or misleading. |
| Major change | Major architecture/design or data-model change, substantial cross-module refactoring, complete new feature or independent module, major cross-repository collaboration, major work requiring continuity across sessions | After scope is established and documentation is authorized, create or resume one formal Chinese Markdown requirement record. Maintain the same record throughout the task. Update existing durable project documentation where affected. |
| Read-only task | Question, investigation, code review, design discussion without implementation authorization | Default to read-only; explain findings in the conversation. Do not create process documents or modify project files. |
| Explicit documentation request | User requests a specific document, record, or documentation-only update | Follow the requested scope and destination. Reuse an existing record where appropriate. |

Do not use line count, number of files, number of steps, length of a review, amount of testing, or duration alone to trigger documentation. A one-line money or authorization fix may require deep review without a new Markdown file. A local refactor does not qualify merely because it is called a refactor. A complete new feature qualifies even if implemented in relatively few files.

Do not automatically generate requirement.md, design.md, plan.md, progress.md, review.md, summary.md, or plugin-generated specs/plans for routine tasks. Where a tool defaults to these outputs, use its equivalent conversation-based workflow and appropriate checks instead. Do not let this override a user's explicit request for documentation.

## 3. Formal requirement records for major work

- Prefer the existing dedicated local requirements repository outside business repositories. Follow effective global rules and the user's authorized storage location. Do not create a nested Git repository in a business repository or silently write records into a business repository when the approved location is unavailable.
- If an existing requirement record or ID is present, continue that record instead of creating another. When available, use the user's `dev-req list`, `show`, `create`, and `append` workflow with duplicate detection, locks and expected hashes. Never bypass those safeguards.
- Use one Chinese Markdown file per major requirement, following the existing numbering convention (for example, `YYYYMMDD-NNN-需求名称.md`). Keep scope, confirmed decisions, design/flows, affected repositories, interfaces/data, numbered acceptance criteria, risks/rollback, implementation progress, change history, review findings, actual verification evidence, blockers, and manual acceptance in that same file as applicable.
- Record the actual date, key paths, impact, and verification results. Update the record at meaningful milestones and after material scope changes. Keep the record current; do not create separate plan, review or summary files.
- Do not mark a requirement manually accepted or complete without the user's actual acceptance. Do not commit, push, merge or publish a document or code without the requisite separate authorization.

## 4. Maintain existing project documentation when necessary

Locate only the relevant existing source of truth, such as:

- `docs/CODEBASE_DOC.md`, `docs/ARCHITECTURE.md`, or `CODEBASE_DOC.md`
- Relevant README sections, interface contracts, deployment/run instructions, or project-specific technical documentation.

If a change makes a documented contract, architecture, configuration, command, environment variable, dependency requirement, workflow, or operational instruction inaccurate, update the affected section in place. Keep the established language and structure; maintained Chinese project documentation stays Chinese. Do not delete correct documentation, duplicate an existing document, or add a chronological entry just to prove that an edit occurred.

If there is no suitable existing document, do not automatically create `docs/CODEBASE_DOC.md` or any other project Markdown for routine work. Explain the relevant change in the conversation. For major work use the formal requirement record, and create additional durable project documentation only if explicitly required by the user or approved project documentation scope; otherwise reuse existing documentation.

Any bundled example is an optional content template, not a trigger or requirement to record every edit.

## 5. Workflow and review gates

1. Understand the request, inspect effective global and relevant existing project rules, and identify the actual scope and risks. Use existing CodeGraph indexing for complex cross-module impact analysis when available; verify critical facts in actual source. Use targeted search and Git when indexing is unavailable.
2. For a routine, clearly authorized task, make the smallest appropriate change. For a major or ambiguous task, clarify key decisions, present the final plan and acceptance criteria, and wait for explicit implementation confirmation. If a major record is authorized, create or resume it during this workflow.
3. Verify the actual repository, baseline, worktree and existing user changes before editing. Do not assume its default branch is master. Perform Git operations only within explicit authorization. Never overwrite unrelated changes.
4. Implement within the agreed scope and run relevant self-checks, module tests and integration checks. Update necessary existing documentation and the existing formal record if applicable.
5. Review the actual diff, including relevant new files, using the appropriate risk level and configured review tools. Fix confirmed in-scope findings, rerun affected checks, and re-review. Read-only reviews report findings without making edits or writing process reports.
6. Report results and remaining risks in the conversation. For major records, append the same evidence to that record. Wait for manual acceptance; merge only after explicit authorization for the reviewed version and target branch.

## 6. Risk-based code review (independent of documentation)

Use the highest applicable risk level; do not downgrade a small change that affects a critical path.

| Level | Trigger | Minimum checks |
| --- | --- | --- |
| Light | Low-risk text, style, localized change | Diff, scope, requirement consistency and relevant visible/behavioral checks. |
| Standard | Ordinary APIs, CRUD, fixes, optimization | Relevant complete diff, impact analysis, seven dimensions below, appropriate review tools and build/tests; interface/browser checks where applicable. |
| Deep | Money/payment/discounts, performance-sensitive core logic, permissions/data isolation, concurrency, transactions, idempotency, migrations, critical Agent flows, major refactoring | Applicable standard checks plus targeted security, edge cases, integration in proven isolation, concurrency/idempotency, relevant architecture/coverage checks and independent read-only cross-review where available. |

For standard and deep reviews cover all seven dimensions, marking genuinely inapplicable items and why:

1. Logic correctness: business rules, nulls, bounds and edge cases.
2. Exception handling: failure paths, recovery, retry and degradation.
3. Concurrency: races, duplicate requests, resource release and idempotency.
4. Security: access control, data scope, input handling and sensitive information.
5. Performance: complexity, repeated computation, N+1 and resource use.
6. Interface contracts: callers, fields, types, compatibility and error behavior.
7. Test coverage: positive, negative, boundary and regression cases.

Use configured `project-review`, `dev-review`, Codex review, relevant MCP/skills, and project quality tools when actually available and authorized. Do not duplicate equivalent checks or invent tool results. For deep work, use an independent read-only reviewer under the existing model/cost and authorization constraints; provide the confirmed requirements and relevant diff without biasing it with the main review's conclusions. Independently verify each finding. If unavailable, report the missing independent review; do not relabel self-review as independent.

Report each actionable finding with severity, path/line, evidence, trigger, impact and fix suggestion. Keep historical out-of-scope findings separate. Do not send private code to unapproved external services.

## 7. Testing, verification and safety

- Choose tests from actual affected behavior and the project's real build/test entry points. For bug fixes, reproduce the original issue when safe, then prefer a regression assertion and rerun relevant cases. For text/style changes, use appropriate lightweight checks; do not add meaningless tests solely for coverage.
- For critical business logic, run meaningful positive, negative and boundary assertions; verify amounts, permissions, data isolation, concurrent actions and idempotency as applicable.
- Use project-appropriate checks (compile/build, lint/type checks, unit/contract/integration tests, architecture/coverage/static analysis, or actual browser interaction). Reuse existing verified quality tooling. Do not claim a tool or test ran merely because it is installed.
- Treat real databases as strictly read-only, including indirect writes via services, startup, browsers, test fixtures, migrations or background jobs. Never run a test suite or start an application until its effective data sources and external side effects are checked. Allow writes only in a proven isolated, disposable test environment. If isolation is uncertain, use safe offline checks and explicitly report gaps.
- Do not weaken assertions, skip required checks, conceal failures, manufacture results, or declare zero executed tests as a test pass. Fix confirmed in-scope defects, rerun relevant tests, and re-review. Do not conflate a successful build or HTTP 200 with business correctness.
- Record actual commands, results, test totals (executed/passed/failed/skipped where available), limits and unverified items. Distinguish simulated checks from actual integration and from manual acceptance.

## 8. Delivery and rule placement

Use Chinese for the delivery summary. For routine work, give the change/affected paths, impact, review and test evidence, outstanding risks and whether any existing document was updated; if no document was created, no separate Markdown is needed. For major work, also identify the single formal record and its current status.

Choose a gate conclusion based on the last valid evidence:

- 不通过: necessary checks failed, core acceptance criteria are missing, or applicable serious/medium findings remain.
- 验证不足: no known blocking failure, but necessary evidence, environment, required independent review or tests are missing.
- 有条件通过: applicable core acceptance and verification pass, with only documented non-blocking low-risk issues.
- 通过: all applicable acceptance criteria have evidence and no actual defect remains.

The global development rules and skill are the common entry point. Do not require or create project-level `AGENTS.md` merely to activate this skill. Preserve existing project-specific rules for paths, architecture, coding standards, build/test entry points and special risks. If a rule still forces routine Markdown generation, identify the conflict and reconcile it only within the user's authorization; do not silently overwrite unrelated project rules.
