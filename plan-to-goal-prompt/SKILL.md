---
name: plan-to-goal-prompt
description: Convert undeveloped plans, roadmaps, blocker analyses, remaining product work, or suggested development sequences into auditable /goal prompt blocks with a concrete Objective, Scope, Constraints, Done when, Stop if, complete-but-minimal implementation guidance, and mandatory neat-freak cleanup before goal completion. Use when the user asks to turn plans into goal format, write goal/boundary prompts, create execution-ready prompts from remaining work, or package a next development step for Codex goal mode.
---

# Plan To Goal Prompt

## Overview

Turn an undeveloped plan into an execution-ready `/goal` prompt. Preserve the plan's intent, blockers, and safety boundaries while producing the exact required section keywords. The `/goal` line is the Objective: it must be one concrete sentence that can map to an audit checklist. Every generated goal must also make completion cleanup explicit: before the executing agent marks the goal complete, it must invoke the `neat-freak` skill or trigger it with `/neat` / `收尾`.

## Workflow

1. Identify the undeveloped plan items and blocker order from the user's message or referenced project docs.
2. Choose the smallest coherent next goal unless the user asks for multiple prompts.
3. Draft the Objective in the `/goal` line:
   - Say exactly what will be done in one sentence.
   - Avoid vague objective words that do not map to a checklist: `全部`, `所有`, `彻底`, `improve`, `optimize`, `clean up`.
   - If the source plan uses vague words, replace them with an observable verb plus the concrete file, subsystem, artifact, or behavior.
4. Translate the goal into concrete work boundaries:
   - `Scope`: name files, subsystems, feature areas, and what not to touch.
   - `Constraints`: include hard safety, compatibility, and project-specific rules that are mechanically checkable.
   - `Done when`: use verifiable artifacts, concrete file paths, exact commands, tests, or review outputs.
   - `Stop if`: use mechanical conditions that should halt work before risky expansion.
5. Keep unknown or unapproved future work out of scope. Put risky prerequisites in `Stop if`.
6. Add a hard completion cleanup requirement:
   - In `Constraints`, require the executing agent to trigger the `neat-freak` skill (`/neat` / `收尾`) before marking the goal complete.
   - In `Done when`, require evidence that `neat-freak` ran and either updated docs/memory or explicitly found no cleanup needed.
7. Add complete-but-minimal implementation guidance unless the user explicitly asks for a different execution style.

## Output Rules

Use this exact structure and section keywords. Do not rename, translate, reorder, or add extra required sections inside the prompt. Treat the `/goal` line as the Objective; do not add a separate `Objective:` section unless the user explicitly asks for that format.

```text
/goal <一句话说清要做什么；这一行就是 Objective；避开 全部/所有/彻底/improve/optimize/clean up>

Scope: <边界 — 改哪些文件/子系统/feature 区域，明确哪些不要碰>

Constraints:
- <机械可识别的硬性约束 1，例如不动某个文件、不开某个 gate、不新增某类依赖>
- <机械可识别的硬性约束 2>
- <机械可识别的硬性约束 3>
- Before marking the goal complete, trigger the `neat-freak` skill (`/neat` / `收尾`) to reconcile affected docs, project instructions, and agent memory.

Done when:
1. <可验证产物：引用具体文件路径、生成物或审查输出>
2. <可验证命令：例如 `npm test`、`pytest -q`、`tsc --noEmit`>
3. <可验证 diff / checklist 条件>
4. `neat-freak` cleanup has run and either updated docs/memory or explicitly reported that no cleanup was needed.

Stop if:
- <机械可识别的停止条件 1，比 Done when 更保守>
- <机械可识别的停止条件 2>

Prefer a complete but minimal implementation. Do not over-engineer beyond offline resilience testing, backup/restore verification, metrics snapshots, and incident drill support.
```

## Guidance

- The `/goal` line is the Objective. Make it a single sentence, action-oriented, and specific enough to execute.
- Ban vague Objective terms that cannot be audited into a checklist: `全部`, `所有`, `彻底`, `improve`, `optimize`, `clean up`. Replace them with exact actions such as "update <path>", "add tests for <behavior>", "remove <obsolete file>", or "document <boundary>".
- Prefer one goal per prompt. If the plan has dependency chains, generate the first unblocked goal and briefly note that later goals are out of scope only outside the prompt when useful.
- Keep `Scope` narrow. Draw a boundary with explicit in-scope paths/subsystems and "do not touch" areas because Codex will otherwise expand the work.
- Make `Constraints` hard, testable, and mechanically recognizable. Prefer rules like "do not edit `project.pbxproj`" over "do not break the existing structure".
- Make `Done when` observable from the repo, command output, generated artifact, or review checklist. Prefer concrete paths and exact commands such as `npm test`, `pytest -q`, or `tsc --noEmit` over "tests pass".
- Always include the `neat-freak` completion cleanup as both a hard constraint and an observable `Done when` item, even for small goals.
- Make `Stop if` mechanically recognizable, such as needing a new dependency, approval, credential, schema migration, public API change, production access, or a file in a forbidden list. Treat it as more important than `Done when`: it prevents tunnel vision and boundary creep.
- Always include the complete-but-minimal implementation guidance. Do not include a token budget line unless the user explicitly asks for one.
- Do not invent unmentioned systems, credentials, dates, provider IDs, or approvals.
- If the user's plan includes production, credentials, migrations, or external services, keep execution out of scope unless the user explicitly authorized it; place approval or access requirements in `Stop if`.

## Example

```text
/goal Update Phase 3 readonly docs and contract tests for the fixture-only readonly_ci_status narrow review boundary.

Scope: Phase 3 readonly documentation, tests, skills, DeerFlow notes, and tools/readonly fixture/negative-fixture contract surfaces; do not touch real provider code, credentials, alias mapping, approval records, or production execution paths.

Constraints:
- Keep all read-only gates disabled and do not add tools/readonly executables.
- Keep readonly_ci_status limited to get_ci_status and CI pipeline metadata/status only.
- Treat negative fixtures and their index only as schema/catalog evidence.
- Before marking the goal complete, trigger the `neat-freak` skill (`/neat` / `收尾`) to reconcile affected docs, project instructions, and agent memory.

Done when:
1. README.md, docs/HANDOFF.md, Phase 3 readonly docs, runbooks, skills, and DeerFlow notes state the same boundary.
2. tests/test_readonly_tool_contracts.py and tests/test_phase3_precheck_docs.py cover the updated guardrails.
3. `python -m pytest` passes.
4. `neat-freak` cleanup has run and either updated docs/memory or explicitly reported that no cleanup was needed.

Stop if:
- A change requires a real provider executable, credential, alias mapping, or approval record instance.
- A change requires setting any read-only gate to true.

Prefer a complete but minimal implementation. Do not over-engineer beyond offline resilience testing, backup/restore verification, metrics snapshots, and incident drill support.
```
