# Instructions for Agents Developing CoolFlow

This repository publishes a **reference methodology and documentation standard**, not an orchestration engine.

[docs/domain.md](docs/domain.md) separates the three layers this work spans (CoolFlow source, target projects, validation), who acts in each, and terms that change meaning between them. Name the layer whenever a term could belong to more than one.

## Goals and scope
- Preserve the **one Development Flow / three Adaptive Loops** model: Step 6 **Design Spec Loop**, Step 7 **Implementation Loop**, and a **cross-stage Evolution Loop** that may start at any step and revisit any relevant step as assumptions change. No fixed release/roadmap prerequisite. Documentation Sync is a post-acceptance step, not another Loop.
- Keep `standards/` the normative source of truth. Templates and optional Skills implement it; never invent conflicting requirements.
- Prefer short, explicit, Agent-readable Markdown. Avoid workflow-state machines, custom runtimes, agent-router protocols, and mandatory installations.
- A new project is initialized only when explicitly asked; initialization must never launch product discovery or start writing app code.
- `coolflow-init` is installed at the user level. The other CoolFlow Skills are recommended at the project level, installed only with the user's consent; a project must stay usable without any installed Skill, and each Skill's description must scope its triggers so a user-level install does not fire in unrelated projects.
- The project-local `AGENTS.md` template must retain stable working rules and point to the local documentation standard and context preference. Keep the lifecycle in the on-demand project reference.

## Document lifecycle
- Durable truth: product, roadmap, domain, accepted feature specs.
- In-progress: discovery may use `docs/work/<objective>/` without a Spec; create unified `spec.md` in Design Spec Loop, with optional PRD, design, tasks and prototypes.
- Default to a **unified Spec**. A separate tasks file is not required when the coding Agent already tracks the plan in its session.
- Review the design before significant implementation; review code and Spec conformance afterward. Record human-confirmed plans with their actual status; sync durable docs describing accepted/current behavior after human acceptance.

## External solution references
- `flowecosystem/` is a **non-normative, optional reference catalog**; `standards/` remains authoritative.
- Do not install, invoke, or combine external frameworks merely because they appear in the catalog.
- Prefer the smallest relevant component; treat a complete suite as an explicit workflow alternative when its artifacts, gates, or state model overlap with CoolFlow.
- Keep parent frameworks and their bundled Skills/playbooks distinct, and verify upstream compatibility before recommending installation.

## Validation
- During development, maintain internal cases under `flowreviews/scenarios/`; use an **independent reviewer Agent** with explicit evidence to check outcomes.
- Keep internal Scenario Review files in the CoolFlow source repository; do not copy them into target application repositories.
- Never claim a test or Agent review passed unless it has actually run and evidence exists.
- Run `python3 scripts/check_docs.py` before committing documentation changes; CI runs it on every push. It checks bilingual pairs and heading structure, relative links and anchors, and that the docs-review snapshot matches `standards/documentation.md`. When a recurring maintenance mistake can be checked mechanically, extend this script instead of adding another rule here.

## Working on this repository
- Update the relevant standard first, then adjust templates, Skill instructions, and internal review cases.
- Preserve existing user files and project-local overrides in all examples.
- Keep docs and links coherent, and report limitations and untested cases clearly.

### Documentation language

- Core CoolFlow documentation is maintained in English and Simplified Chinese.
- When a document has a `.zh-CN.md` counterpart, update both versions in the same change and keep headings, tables, links and status consistent.
- English is authoritative. If the Chinese update cannot be completed, report the pending sync instead of silently leaving it stale.
- New durable documents in `methodology/`, `standards/`, `README.md` and `GETTING_STARTED.md` should also be created in both languages.
- Templates, Skills and `flowreviews/` are not bilingual unless explicitly requested.
