# Getting Started with CoolFlow

**English** | [简体中文](GETTING_STARTED.zh-CN.md)

**CoolFlow by Cooling · An AI Software Development SOP**

[Home](README.md) · [简体中文首页](README.zh-CN.md) · [Golden Rules](methodology/golden-rules.md)

CoolFlow is a lightweight **development methodology and documentation standard**, not an Agent runner. Use it with your existing coding Agent. The optional coolflow-init Skill follows the open [Agent Skills specification](https://agentskills.io/specification); no particular Agent vendor or installation tool is required.

> **v0.1 draft:** The instructions below describe the intended workflow. End-to-end scenario execution and real project validation are **not yet completed**.

## Using CoolFlow at a glance

This example shows how to start or resume work on one goal. If an existing project is adopting CoolFlow, [inspect it and agree on what to adopt](#b-existing-project--inspect-before-adopting) first. The CoolFlow Skills in the diagram are optional; use the steps that help with the goal at hand.

```mermaid
flowchart TD
    Open([Open the target project])
    Init["Use coolflow-init to create the documentation skeleton"]
    Assess["Check the docs against CoolFlow<br/>with coolflow-docs-review"]
    Goal{"Know what you want to work on?"}
    Advisor["Ask CoolFlow Advisor what to do next and how"]
    Work["Choose a goal and start with your Agent<br/>Work directly or use a suitable Skill"]
    Skill["Use coolflow-skill-creator to create or adapt a reusable Skill"]
    Ready{"Selected an increment to deliver?"}
    Explore["Discuss, research, or prototype"]
    Save["Record findings, decisions, and next steps"]
    Spec["Step 6 · Design Spec Loop<br/>Write and review a unified Spec"]
    Build["Step 7 · Implementation Loop<br/>Implement, review, and verify"]
    Accept{"Step 8 · Does the human accept the result?"}
    Sync["Step 8 · Sync documentation for accepted behavior"]

    Open -->|New, empty project| Init
    Open -->|Existing project, adopting CoolFlow| Assess
    Open -->|Existing project, already using CoolFlow| Goal
    Init -->|When ready to start| Goal
    Assess -->|Decide what to adopt| Goal
    Goal -->|Yes| Work
    Goal -->|Unsure| Advisor
    Advisor -->|You choose the next step| Work
    Work -.->|Recurring need without a suitable Skill| Skill
    Skill -.->|Return to the task| Work
    Work --> Ready
    Ready -->|Still exploring| Explore
    Explore --> Save
    Save -->|Continue now or in a later session| Ready
    Ready -->|Yes| Spec
    Spec --> Build
    Build -->|Design gap found| Spec
    Build --> Accept
    Accept -->|Implementation needs changes| Build
    Accept -->|Design needs changes| Spec
    Accept -->|Accepted| Sync
```

Choose the work from Steps 1–5 that helps with your goal. If you already know what increment to deliver, you can go directly to Step 6. See the [CoolFlow lifecycle](methodology/flow.md) for the full step list.

Save meaningful progress at any point so a later session can resume from the project records.
For example, ask your Agent to “Record the decisions we confirmed, what still needs evidence, and the next step.”
At any stage, feedback, new evidence, or changing needs can prompt you to reassess the direction and return to any relevant step through the [Evolution Loop](methodology/loops.md). Release only when appropriate and separately authorized.

## Prerequisites

You need a **target application repository** that your coding Agent can inspect. This is separate from the CoolFlow reference repository.

Choose the correct starting point below. The coolflow-init Skill is only for a new, empty project directory. Existing projects use the separate inspect-first adoption process.

## Choose your starting point

### A. New project — initialize an empty directory

The optional coolflow-init Skill provides a short, reusable entry point for creating the CoolFlow documentation structure.

#### Target directory requirement

The target project root must be either:
- completely empty; or
- contain exactly one root-level .git entry, which may be a directory or a regular file (Git worktree metadata).

Claude Code creates its own root-level `.claude/` directory in every directory it opens. That directory is Agent metadata, not project content, and does not make the target ineligible when every entry it contains is one of:
- `.cc-writes/`, Claude Code's atomic-write staging directory;
- `settings.local.json`, a local permissions file.

A `.claude` file or symlink, any other entry inside `.claude/` (for example `settings.json`, `commands/`, `agents/`, or `skills/`), and every other root entry make the directory non-empty—including README.md, .gitignore, .DS_Store, CLAUDE.md, .mcp.json, other hidden files, directories and symlinks. The Skill must refuse to run without changing anything. Do not delete files just to make a directory eligible; choose a new empty directory instead.

#### Install the Skill — ask your Agent

Open the coding Agent you already use and send:

```text
Please install this Skill globally using the standard installation method for your current Agent:
https://github.com/CooLingLab/CoolFlow/tree/main/skills/coolflow-init
```

The Agent should choose the installation method it supports. If it cannot install Skills globally, it should tell you rather than guessing.

#### Other installation methods (fallback)

If you prefer to install it yourself:

- **Agent-native installation:** Follow your Agent's documentation for installing a user-level or global Skill. The Agent Skills specification defines the format, not one universal installation path.
- **Manual installation:** Download or clone this repository, then copy the complete `skills/coolflow-init/` folder into the global Skills directory documented by your Agent. Preserve the folder name.
- **Optional third-party installer:** [Vercel Skills CLI](https://github.com/vercel-labs/skills) supports multiple Agents:

  ```bash
  npx skills add CooLingLab/CoolFlow --skill coolflow-init -g
  ```

  This is optional and not a CoolFlow dependency. The CLI requires Node.js 22.20 or later; this requirement applies only to the installer.

Not every coding Agent supports Agent Skills or global installation. If yours does not, use its documented instruction mechanism or the manual initialization fallback below.

#### Where CoolFlow Skills are installed

- **`coolflow-init` — user level.** It runs before a project exists, so it cannot live in one.
- **The other Skills — in each project by default.** `coolflow-advisor`, `coolflow-docs-review`, `coolflow-docs-update` and `coolflow-skill-creator` act on one project. Installed there, they stay out of unrelated projects, travel with the repository to your team, and keep the version the project was set up with. `coolflow-init` offers to install them at the end of initialization; it writes only with your consent. Your Agent may also ask permission to write its Skills directory, such as `.claude/skills/` in Claude Code.
- **User level remains available,** for example to review an existing project before deciding to adopt CoolFlow. Keep one copy per Skill name: when a project has its own copy, remove the user-level one so your Agent loads one version.

To install a Skill in an existing project yourself, ask your Agent to install it at the project level, or use the optional CLI above without `-g`, which installs into the current project:

```bash
npx skills add CooLingLab/CoolFlow --skill coolflow-docs-update
```

A project works without any installed Skill; its own `AGENTS.md` and `docs/documentation.md` carry the rules.

#### Use the Skill

1. Open a **new, empty target project directory** in your coding Agent.
2. Ask: **“Use `coolflow-init` to initialize this empty project.”**
3. The Agent checks the target root—including hidden entries—before making any changes. It ignores only Claude Code's documented `.claude/` harness metadata and leaves it untouched.
4. If eligible, it reads the canonical CoolFlow standards and templates, creates the required project files and verifies them.
5. It offers once to install the other CoolFlow Skills into the project. Accept all, some or none; declining leaves no Skill files.
6. It reports the result and stops. It does not automatically begin Brainstorm or write application code.

If your Agent cannot install or invoke Skills, use this manual initialization fallback:

> Read the CoolFlow repository at https://github.com/CooLingLab/CoolFlow. First inspect the current target project root, including hidden entries. Proceed only if, after ignoring Claude Code's own `.claude/` harness metadata (`.cc-writes/` and/or `settings.local.json` only), it is empty or contains exactly one root-level .git directory or regular file; otherwise stop without changing anything. Read standards/initialization.md, standards/documentation.md, methodology/flow.md, methodology/loops.md, and the required templates under templates/project/. Follow the initialization contract exactly, create the required documentation structure, verify it, report the result, and stop. Do not begin Brainstorm or implementation.

Expected skeleton in an **empty project**:

    AGENTS.md
    README.md
    docs/
      documentation.md  # complete project-local documentation standard
      coolflow.yml      # project context preference (defaults to auto) and optional acceptance policy
      development-flow.md  # offline Flow and Loops reference
      product.md        # concise project-level Product Brief, not a PRD
      roadmap.md
      domain.md
      features/
      work/
        archive/

Empty directories use .gitkeep for Git tracking. `coolflow-init` itself is **not copied** into the target application. If you accept the Skill offer, the accepted Skills also appear in your Agent's project Skills directory, such as `.claude/skills/` for Claude Code; commit them to share them with your team.

After initialization, the project follows its own docs/documentation.md; future documentation work does not require access to CoolFlow. Projects may adapt that local standard independently. Edit `context_mode` in `docs/coolflow.yml` to switch between `auto` and `manual`. The project instructions route planning and resume requests without a named objective through this preference. See [how the modes work](standards/documentation.md#coolflow-context-preference). To let low-risk changes complete on evidence instead of your inspection, declare `acceptance.low_check`, a check your project runs on the change, in the same file; see [acceptance tiers](standards/documentation.md#acceptance-tiers).

### B. Existing project — inspect before adopting

**Do not run coolflow-init in an existing or non-empty project.** The Skill will refuse to run there.

To see how the current documentation compares with CoolFlow, ask your coding Agent to run [`coolflow-docs-review`](https://github.com/CooLingLab/CoolFlow/tree/main/skills/coolflow-docs-review) on the project. It reports matches with the CoolFlow standard, differences, and the smallest practical improvements as a read-only assessment. The review also uses the project's local documentation rules when they exist. For a one-off review before deciding, installing it at the user level is simplest; once the project adopts CoolFlow, prefer project-level Skills as described in [Where CoolFlow Skills are installed](#where-coolflow-skills-are-installed). An approved adoption plan may include installing them.

For a selective adoption plan, ask your coding Agent to inspect the existing project and propose one:

> Read the CoolFlow guide at https://github.com/CooLingLab/CoolFlow and inspect my existing repository, including its AGENTS.md, code, architecture and relevant documentation. Summarize the actual project conventions and explain which parts of CoolFlow would help with **[specific fix, feature or development need]**. Propose the smallest useful adoption plan. Preserve all existing files, instructions, code and uncommitted changes. **Do not modify anything until I approve the plan.**

After approval, apply only the agreed changes. Do not rebuild the entire documentation tree, overwrite project conventions, or restart from Idea by default. Continue at the relevant CoolFlow stage for the work at hand.

## Continue a new project — discovery

After **new-project initialization**, explicitly start discovery when you are ready. For example:

> Let's begin Step 1 — Idea → Brainstorm for **[product idea]**. Follow the project's local CoolFlow instructions and guide me through problem and user discovery, competitive landscape analysis, opportunity identification and a product hypothesis. Discuss important decisions with me. Do not start implementing or create a formal Spec during brainstorming.

The Agent can update docs/product.md (the project-level Product Brief), docs/domain.md, docs/roadmap.md, and discovery notes. Competitive findings normally belong in brainstorm.md; create a separate competitive-landscape.md only for substantial research that merits its own record. **A work directory may exist without a Spec until a specific objective enters Design Spec Loop (Step 6).** A substantial objective may use its own optional docs/work/<objective>/prd.md; do not confuse that with the project brief. Verified, non-obvious, durable and material engineering experience may later be distilled into optional docs/solutions/; raw work history stays with the work item or archive. Record a separate ADR in optional docs/adr/ only when a consequential architecture or technical decision needs its rationale preserved. Stages may be **skipped or merged** when they add no value.

## Design and implement a selected increment

Before specifying related work, consult only relevant existing records in docs/solutions/ if that optional directory exists. Do not read the entire knowledge store by default. Capture a new Solution only after a finding is verified and only when it is non-obvious, durable and material.

When a concrete increment has been selected for **Design Spec Loop (Step 6)**, ask:

> For **[selected feature/increment]**, write one unified docs/work/<objective>/spec.md with goals and non-goals, observable acceptance criteria, main design choices, implementation strategy, and verification plan. Review the **current Spec draft and relevant context** independently when warranted by complexity or risk; resolve material findings and confirm that the design is ready to implement. Then implement the **smallest complete valuable increment**. Run relevant tests, review the actual changed code, check conformance with the approved Spec, and address failures. If the Spec proves wrong, explicitly revisit the design instead of silently changing requirements. Show direct evidence of what works and identify what remains unverified. **Ask me to accept the result; don't mark it accepted yourself.**

The **Design Spec Loop** evaluates the plan; the **Implementation Loop** verifies the code and behavior. A separate tasks.md is optional. Compiling successfully is not, by itself, proof of a working feature.

## Human acceptance, documentation sync, and release

Inspect actual behavior and evidence. If satisfied, explicitly accept the increment:

> I have inspected **[specific functionality/evidence]** and **[accept / request changes]**. If accepted, update only the relevant durable documentation (docs/features/ for accepted, implemented behavior) and selectively archive important decision and verification evidence. **Distinguish accepted from released.** Do not deploy or publish without a separate explicit instruction.

Release happens only when appropriate. The **Evolution Loop** is available **at any step**, not only after release: feedback, new ideas, or changing needs that warrant reconsidering product assumptions, scope, or direction can send the project back to any relevant step (for example, a failed prototype back to Brainstorm). Ordinary Spec revisions or code/test fixes stay within the local Design Spec or Implementation Loop. Revisit only what needs reconsideration.

## Human checkpoints

| Moment | What to confirm |
| --- | --- |
| Initialization | The target met the empty-directory requirement; only intended files were created |
| Before coding | Goal, constraints, and observable acceptance criteria are understood |
| After coding | Real changes and verification evidence support the claimed result |
| Before acceptance | Limitations, data risks, and a recovery option are understood |
| Before release | Accepted behavior is documented; release is separately authorized |

See the [CoolFlow Golden Rules](methodology/golden-rules.md) for the human-facing principles. **No mandatory global status file or Agent orchestration system is introduced by this guide.**
