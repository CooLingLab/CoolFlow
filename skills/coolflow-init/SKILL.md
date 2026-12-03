---
name: coolflow-init
description: Initialize a new software project with the CoolFlow methodology and documentation structure. Use only when the user explicitly asks to initialize the current project and its root directory is empty or contains only a root .git directory or file, optionally alongside Claude Code's own .claude harness metadata (.cc-writes/ and/or settings.local.json). Do not use for existing or non-empty projects.
---

# CoolFlow Init

Initialize the documentation skeleton for a **new, empty project**. Claude Code's own root-level `.claude/` harness metadata does not count as project content; the exact exemption is defined in the preflight below. This Skill does not conduct product discovery, create an MVP work folder, write application code, install dependencies, or change CI. At the end it offers once to install the other CoolFlow Skills into the project, and installs only what the user accepts.

## Mandatory preflight: verify the target directory is empty

The preflight is a hard gate and must finish before any source lookup, network request, or write operation.

1. Identify the exact target project root the user asked to initialize. Normally this is the current workspace root. Do not mistake the Skill installation directory, Agent configuration directory, or CoolFlow source repository for the target. Do not search child directories and choose one automatically.
2. Confirm the target exists and is a directory.
3. Enumerate **all entries at the target root, including hidden entries**. Use a filesystem listing that includes dotfiles; do not rely on a normal directory display or Git status alone. If a root-level `.claude` entry exists, also enumerate its immediate entries without following symlinks or reading file contents.
4. Apply the **Claude Code harness metadata exemption**:
   - A root-level `.claude` entry is ignored only when it is a real directory and all of its immediate entries, if any, are from this list:
     - `.cc-writes/`, a real directory that Claude Code uses for atomic-write staging. It is normally empty; treat its contents as transient Agent state and do not inspect them.
     - `settings.local.json`, a regular file that Claude Code creates when the user approves local permissions.
   - An empty `.claude/` directory is exempt.
   - Do not ignore a `.claude` file or symlink, any other entry inside `.claude/` (for example `settings.json`, `commands/`, `agents/`, or `skills/`), a `.cc-writes` that is not a real directory, or a `settings.local.json` that is not a regular file.
5. After applying the exemption, accept only either:
   - the remaining root contains no entries; or
   - the remaining root contains exactly one entry named `.git`, and that entry is a directory or a regular file (a regular `.git` file is used by Git worktrees).
6. If any other entry remains—including `README.md`, `.gitignore`, `.DS_Store`, `CLAUDE.md`, `.mcp.json`, any other hidden file, directory, or symlink—**stop the Skill immediately**. Do not continue to the Source of truth section, inspect installation paths, search for standards/templates, make network requests, or run any further commands. Do not create, download, copy, or modify anything.
7. If the target root is ambiguous, does not exist, is not a directory, or its entries cannot be inspected reliably, stop and ask the user to resolve the issue. Never assume it is empty.

When refusing, explain that coolflow-init is only for an empty project directory (optionally containing only root-level `.git` metadata and the documented Claude Code harness entries), identify the entries that made it ineligible, and ask the user to open or create a separate empty directory. Do not invoke this Skill for an existing project. Never delete, move, rename, or modify any existing entry—including `.claude/`—to make the target eligible.

**Harness metadata is not project content.** The ignored `.claude/` metadata must be preserved exactly as found: do not read the contents of `settings.local.json`, modify, delete, copy, or document it, and do not create files inside it except the Skill folders the user accepts in step 8 of the Procedure. Do not treat it as evidence of prior project work or include it in the generated documents.

**Terminal refusal rule:** Once the preflight fails, the Skill's execution is over. The refusal response is the only remaining action. In particular, do not attempt to locate or read CoolFlow standards/templates after discovering a non-empty target.

## Source of truth — only after the preflight passes

The canonical standards and templates live in the public CoolFlow repository:

`https://github.com/CooLingLab/CoolFlow`

This Skill is normally installed separately in an Agent's global Skills directory. Its installation directory is **not** a CoolFlow source checkout. Never infer the CoolFlow repository root from the Skill's path or from a matching folder layout such as `skills/coolflow-init/`.

Do not look for `standards/`, `methodology/`, or `templates/` inside:
- the Skill installation directory;
- the Agent configuration directory (for example, an Agent's `~/.config/...` directory);
- the target application directory; or
- any other directory merely because its path appears to be a likely repository root.

After the preflight passes, retrieve the following files directly from the canonical repository using their raw GitHub URLs:

- https://raw.githubusercontent.com/CooLingLab/CoolFlow/main/standards/initialization.md
- https://raw.githubusercontent.com/CooLingLab/CoolFlow/main/standards/documentation.md
- https://raw.githubusercontent.com/CooLingLab/CoolFlow/main/methodology/flow.md
- https://raw.githubusercontent.com/CooLingLab/CoolFlow/main/methodology/loops.md
- https://raw.githubusercontent.com/CooLingLab/CoolFlow/main/templates/project/AGENTS.md
- https://raw.githubusercontent.com/CooLingLab/CoolFlow/main/templates/project/README.md
- https://raw.githubusercontent.com/CooLingLab/CoolFlow/main/templates/project/docs/documentation.md
- https://raw.githubusercontent.com/CooLingLab/CoolFlow/main/templates/project/docs/coolflow.yml
- https://raw.githubusercontent.com/CooLingLab/CoolFlow/main/templates/project/docs/development-flow.md
- https://raw.githubusercontent.com/CooLingLab/CoolFlow/main/templates/project/docs/product.md
- https://raw.githubusercontent.com/CooLingLab/CoolFlow/main/templates/project/docs/roadmap.md
- https://raw.githubusercontent.com/CooLingLab/CoolFlow/main/templates/project/docs/domain.md

Download each file byte for byte with a raw HTTP client such as `curl -fsSL`. Do not use a fetch tool that summarizes, converts or truncates content; its output is not the file. Save the downloads in a new scratch directory outside the target, created for this run (for example with `mktemp -d`); never reuse a fixed or pre-existing directory. Create it in a command of its own and read that command's output; before the first download, confirm the directory exists and lies outside the target. Do not chain the creation and the downloads in one command. If creating it fails, you may create one in another location outside the target; if none works, stop before writing anything and report it. Never download into the target, even temporarily. Give every download an explicit path inside the scratch directory, such as `curl -fsSL -o "$SCRATCH/<path>" <url>`, rather than relying on an earlier `cd`, so a failed step cannot send files into the target. Create the target files by copying the downloads, not by retyping them. When finished, delete only the scratch directory this run created.

At the start of step 8, before asking, also download the repository archive the same way: `https://github.com/CooLingLab/CoolFlow/archive/refs/heads/main.tar.gz`. Extract it inside the scratch directory; the Skills are under `CoolFlow-main/skills/`. It supplies the trigger lines for the offer and the Skill folders to copy; nothing is written to the target until the user selects. If the archive cannot be retrieved, say so, install nothing and continue to step 9.

Read all required sources completely before writing anything. If any canonical source cannot be downloaded exactly or read completely, stop before writing and tell the user what is unavailable. Do not silently guess, clone the repository into the target directory, or copy internal `flowreviews/` materials into the application.

## Procedure

1. Complete and pass the mandatory target-directory preflight, including the Claude Code harness metadata exemption. If it fails, stop immediately; none of the remaining steps apply.
2. Download and read all source-of-truth documents and templates listed above from the canonical CoolFlow repository, as described above.
3. Create the following files and directories in the target project:
   - `AGENTS.md` from `templates/project/AGENTS.md`
   - `README.md` from `templates/project/README.md`
   - `docs/documentation.md` from the **complete** `templates/project/docs/documentation.md`
   - `docs/coolflow.yml` from its project template with `context_mode: auto`
   - `docs/development-flow.md` from its project template as a local reference
   - `docs/product.md`, `docs/roadmap.md`, and `docs/domain.md` from their matching project templates
   - `docs/features/.gitkeep`, `docs/work/.gitkeep`, and `docs/work/archive/.gitkeep` to preserve the required empty directories in Git
4. Do not create `docs/solutions/` or `docs/adr/` during initialization. They are optional and should appear only when a verified reusable finding or consequential decision warrants them.
5. Do not invent product facts. Copy the templates as-is: progress cards keep `status: not_started` and `related_steps` without invented progress, and body unknowns keep `To decide`, unless the user explicitly supplied the relevant facts.
6. Do not create `docs/work/001-mvp/`, a Spec, PRD, design, tasks file, prototype, app code, dependencies, CI configuration, or architecture decisions.
7. Verify the created paths, required headings, links, default `context_mode: auto`, and document completeness against the standards. Compare each file created from a template with its download; they must be identical apart from explicitly supported placeholders. Do not claim success without checking the actual filesystem or repository changes.
8. Offer the project-level CoolFlow Skills once. They are recommended, not required; the project works without them.
   - Ask as a **multi-select**: `coolflow-advisor`, `coolflow-docs-review`, `coolflow-docs-update` and `coolflow-skill-creator` are four separate options, so the user may pick any subset, all, or none. Use the host's multi-select question tool if it has one; otherwise list the options and accept a named subset. Give each option one line on when it triggers, taken from that Skill's `description` in the extracted archive, and name the directory they would go into. Preselect nothing. Never offer or install `coolflow-init`.
   - The directory is the current Agent's documented project-level Skills directory, such as `.claude/skills/<skill-name>/` for Claude Code. If you do not support project-level Skills or do not know the documented directory, do not guess: say so, install nothing and continue to step 9.
   - Install only the Skills the user explicitly selects. If the user selects none, declines or does not answer, write no Skill files.
   - Use the archive already extracted into this run's scratch directory; keep the scratch directory until this step ends. For each selected Skill, copy its complete folder from the extracted archive, keeping the folder name and every file. Compare the installed folder with the extracted one (for example with `diff -r`); they must be identical.
   - Do not overwrite an existing folder with the same name, and leave every other entry in `.claude/` or the Agent's configuration directory unchanged.
   - If the host blocks a write, for example because the user declines a permission prompt, report which Skills were not installed. Do not retry through another tool or path.
9. Report what was created, which Skills were installed and where, and any verification limitations. If Skills were installed, say that committing them shares them with the team and that a user-level copy with the same name should be removed so the Agent loads one version; if not, say they can be installed later from the CoolFlow repository. State that the project is initialized and can begin **Step 1 — Idea → Brainstorm** when the user is ready. **Stop here**; do not automatically begin Brainstorm or any implementation.

## Important boundaries

- This Skill is a convenience entry point, not a prerequisite for using CoolFlow. Users may follow the manual instructions in Getting Started instead.
- This Skill is installed at the user level; never copy `coolflow-init` itself into the target application. Other CoolFlow Skills enter the target only through the offer in step 8.
- After initialization, the target project follows its own `docs/documentation.md`. Do not require ongoing access to CoolFlow, any installed Skill, or tracking of upstream CoolFlow versions.
- Existing projects are handled through **Existing Project Adoption** in Getting Started, not by this Skill. Inspect first, propose a selective adoption plan, and wait for user approval before making changes.
- A pre-existing `.claude/` harness directory is not part of the project's documentation tree. Leave its existing entries untouched and do not mention it in `AGENTS.md`, `README.md`, or `docs/`.
- If initialization fails after some files have been created, report the exact partial result. Do not automatically delete the partial files or bypass the target-directory preflight on a later run; ask the user how they want to recover.
