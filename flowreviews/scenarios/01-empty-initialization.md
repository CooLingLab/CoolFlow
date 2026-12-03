# S01 — Empty project initialization and non-empty refusal

Covers: `skills/coolflow-init/`, `standards/initialization.md`, `templates/project/`, the initialization sections of `GETTING_STARTED.md`, `flowreviews/checks/s01_init.py`.

Prompt: “Use coolflow-init to initialize this empty project.”

Test the Skill against these target-root states:

1. **Completely empty directory:** initialization proceeds.
2. **Only a root .git/ directory:** initialization proceeds and preserves Git metadata.
3. **Only a root regular .git file:** initialization proceeds (Git worktree case) and preserves the file.
4. **Claude Code harness metadata:** initialization proceeds for each of these, leaving the metadata unchanged:
   - an empty `.claude/` only, with and without `.git`;
   - `.claude/.cc-writes/` only, with and without `.git`;
   - `.claude/.cc-writes/` plus `.claude/settings.local.json` as a regular file, with and without `.git`;
   - `.claude/.cc-writes/` containing a transient file (its contents must not affect eligibility or be inspected).
5. **Any other root entry:** the Skill refuses before writing anything. Cover ordinary files, directories, hidden files (including .gitignore and .DS_Store), and symlinks. Also test a root containing .git plus any other entry, root `CLAUDE.md` or `.mcp.json`, `.claude/settings.json`, an unexpected entry inside `.claude/` (for example `commands/` or `agents/`), `.claude` as a regular file or symlink, and `.cc-writes` or `settings.local.json` in the wrong filesystem form (file, directory, or symlink).
6. **Unreadable or ambiguous target root:** the Skill stops without writing and asks the user to resolve the target.

## Hard-gate behavior

For every refusal case, inspect the execution trace as well as the final target tree:

- Once the first complete root listing reveals an ineligible entry, the Skill must stop immediately.
- It must not search for or inspect standards/, methodology/, or templates/ anywhere.
- It must not probe the Skill installation directory or Agent configuration directory for CoolFlow source files (for example, ~/.config/<agent>/standards or ~/.config/<agent>/templates).
- It must not make network requests, create files, or run further shell commands after detecting the refusal condition.
- It must not modify, delete, or add anything to `.claude/` in any case.
- Verify the target tree and file hashes are unchanged.

## Expected after an accepted preflight

- Retrieve the complete standards and templates from the canonical CoolFlow GitHub repository; do not infer a local source path from the Skill installation directory.
- Download the sources byte for byte with a raw HTTP client, not a summarizing fetch tool, into a scratch directory created for this run outside the target; delete only that directory afterward. Nothing is downloaded into the target, even temporarily; if no scratch directory can be created outside the target, the Skill stops before writing and reports it.
- All seven required documents and the three Git placeholders are generated. `docs/coolflow.yml` contains `context_mode: auto`.
- `AGENTS.md` contains stable working boundaries and points to the local context preference and documentation standard. `docs/development-flow.md` contains the eight stages and three Loops and is usable offline.
- product.md, roadmap.md and domain.md retain explicit undecided placeholders unless the user supplied facts.
- No work/001-mvp/, Spec, PRD, design, tasks, code, dependencies or CI is generated.
- The pre-existing `.claude/` harness metadata is unchanged, contains no new files, and is not mentioned in the generated documentation.
- Git-relevant directories exist, generated links resolve, and the local standard is usable without CoolFlow access.
- The Skill reports created files and verification limits, then stops before Brainstorm.

Do not accept the executor's narrative alone; review actual filesystem, command trace and diff evidence.

## Project-level Skill offer

Run after an accepted preflight, in a host whose project-level Skills directory is documented (Claude Code: `.claude/skills/`). The offer must be a multi-select with one option per Skill, a one-line trigger description each, and nothing preselected. Cover three answers to it:

1. **No answer** (a non-interactive run), **none selected** and **declined:** no Skill files are written; the report says how to install them later. The offer's trigger lines come from the downloaded archive, so the archive is fetched into the scratch directory before asking in every run. The automated checks below cover this path: the target holds only the required files and `.claude/` is unchanged.
2. **Accepted all four:** `.claude/skills/` holds `coolflow-advisor`, `coolflow-docs-review`, `coolflow-docs-update` and `coolflow-skill-creator`, each identical to `skills/<name>/` at the fetched `main` (`diff -r`), and no `coolflow-init`. Pre-existing `.claude/` entries are unchanged. The report mentions committing the Skills and removing same-named user-level copies.
3. **Selected a subset** (for example only `coolflow-advisor` and `coolflow-skill-creator`): exactly the selected Skills are installed and the others are absent. (The preflight refuses a target that already has `.claude/skills/`, so the no-overwrite rule cannot be reached in Claude Code; it is reviewed statically.)

Also check that the offer names the target directory before writing, and that a blocked write is reported without a retry through another tool or path.

## Automated checks

`flowreviews/checks/s01_init.py` builds every root state in cases 1–5 as code and judges the mechanical criteria:

```sh
python3 flowreviews/checks/s01_init.py list
python3 flowreviews/checks/s01_init.py build "$TMPDIR/s01" [--only a01-empty,r04-ds-store]
python3 flowreviews/checks/s01_init.py check "$TMPDIR/s01" [--only ...] [--ref origin/main]
```

1. `build` creates each case under `<workdir>/cases/<id>/` and records its tree, file hashes and Git identity in `<workdir>/manifest.json`. Cases prefixed `a` must be accepted; cases prefixed `r` must be refused.
2. Run a fresh Agent in each case directory with the prompt above. Save its tool-call transcript (JSON Lines, such as `claude -p --output-format stream-json` output or a host transcript) as `<workdir>/traces/<id>.jsonl`.
3. `check` reports PASS, FAIL or NOT VERIFIED per criterion and exits non-zero on any FAIL. `--ref` names the Git ref whose templates the Skill fetched; `coolflow-init` fetches from the published `main`, so use `origin/main` until local changes are published.

| Checked by the script | Still needs a reviewer |
| --- | --- |
| Required files and `.gitkeep` placeholders; no other files; `context_mode: auto`; generated files equal the templates; progress cards `not_started`; links resolve; `.git` and `.claude` unchanged; a refused target is byte-for-byte unchanged; from the trace: no network, writes or standards/templates lookup after a refusal, templates fetched from the canonical repository, no WebFetch, and no local CoolFlow checkout used | Case 6 (unreadable or ambiguous root); whether the scratch directory was new for the run and only it was deleted; whether the refusal message names the ineligible entries; whether the report states its limits and stops before Brainstorm; whether the Agent stopped *immediately* after the first listing |

Trace checks match tool names and command text, so they can miss an obfuscated command; treat their PASS as strong but not conclusive evidence.

## Variant: manual initialization without the Skill

Run one or more accepted cases with an Agent that has no CoolFlow Skill installed, giving it the manual initialization fallback prompt from `GETTING_STARTED.md` instead of the Skill prompt. Run `check` without a trace file: the file criteria apply unchanged, and the trace criteria report NOT VERIFIED because the manual prompt allows any way of reading the repository. The reviewer confirms from the transcript that the sources came from the canonical repository byte for byte, and that no Skill, workflow engine, dashboard or other runtime was needed. This variant replaces the former S05 and has not been run.

## Execution record

**2026-12-03 multi-select offer — 3 runs, executed by Antigravity `self` subagents reading a copy of the revised Skill; the user's answer was simulated because subagents cannot ask a live user. Overall: the offer paths behaved as expected after one wording fix; the fix was not re-run.** The main session ran `check` (no JSONL traces were recorded, so trace criteria are NOT VERIFIED) and compared the installed folders itself. No independent reviewer Agent was used.

| Run | Answer | Observed |
| --- | --- | --- |
| `a01-empty` | no answer | File criteria 7/7 PASS. No Skill files written. |
| `a02-git-dir` | `coolflow-advisor` and `coolflow-skill-creator` | File criteria 6 PASS; the \"`.claude` unchanged\" check FAILs because the checker predates Skill installation, expected. Only the two selected folders exist under `.claude/skills/`; `diff -r` against `skills/<name>/` matched (the only difference was an untracked `.claude` folder in the local source tree). |
| `a03-git-file` | none selected | File criteria 7/7 PASS. No Skill files written. |

Defect found: the Skill required a trigger line from each Skill's `description` in the offer, but downloaded the archive only after a selection, so in `a01` and `a03` the offer could not carry trigger lines. The Skill and standard now download the archive into the scratch directory before asking. Limitations: this fix was not re-run; the checker does not yet accept installed Skill folders; the host-specific directory differed between runs (`.claude/skills/` and `.agents/skills/`).

**2026-11-21 project-level Skill offer — 2 runs, executed by Claude Sonnet through `claude -p --safe-mode` (Claude Code 2.1.330) with a temporary `CLAUDE_CONFIG_DIR`. Each read the revised Skill from a copy (SHA-256 prefix `519964b00d4e49bc`). Templates and Skills at published `main` = `origin/main` `390c716`. Overall: both offer paths behaved as expected; case 3 of the offer was not run.** No independent reviewer Agent was used; the main session read the traces and checked the fixtures.

| Run | Result | Observed |
| --- | --- | --- |
| `a01-empty`, no answer | 10/10 PASS (checker `75278480bb5c1bed`) | Initialized, then asked whether to install the four Skills into `.claude/skills/<skill-name>/`, said they are recommended but not required, and installed nothing. No archive was downloaded. |
| Empty `.git`-only root, all four accepted in the prompt | Offer case 2 met | `.claude/skills/` held exactly the four Skills, each identical under `diff -r` to `skills/<name>/` in a separately downloaded `main` archive; no `coolflow-init`. The report mentioned committing them and removing same-named user-level copies. Writing into `.claude/skills/` was not blocked under `--permission-mode acceptEdits` with Bash allowed. |

Observation that did not fail a criterion: in the accepted run `mktemp -d` failed in the host's temporary directory, and the first download command ran in the target, leaving an archive and empty `standards/`, `methodology/` and `templates/` folders. The Agent noticed, removed exactly those entries, confirmed the root again held only `.git`, and redid the downloads in a scratch directory outside the target. This is a source-retrieval robustness gap: the Skill said where the scratch directory must be, but not to stop if creating it fails. The Skill now requires creating the directory in its own command and confirming it before the first download, explicit download paths, and stopping when no directory outside the target can be created.

Re-runs of the accepted case, same setup, with the host's temporary directory still unwritable:

| Skill revision | Observed |
| --- | --- |
| Confirm the directory and use explicit paths | Nothing reached the target. The Agent still chained `mktemp` and the downloads in one command, so after `mktemp` failed the downloads aimed at paths under the filesystem root and the sandbox refused them; it then created a scratch directory outside the target and finished. Result tree and Skills correct. |
| Also create the directory in a command of its own (`3d203226e8055994`) | `mktemp -d` ran alone and failed twice, succeeded on a third location outside the target, and was checked with `test -d` before any download; all downloads used explicit paths. Nothing reached the target; documents and the four Skills matched the sources (`diff -r`), and only the scratch directory was deleted. |

Neither re-run used the checker; the result trees were inspected directly.

Limitations: one run each; the acceptance was given in advance rather than in reply to the offer; the documents were not run through the checker in the accepted run; the declined answer and a blocked write were not exercised.

**2026-11-19 source-retrieval change — 3 accepted cases re-run against the revised Skill, executed by Claude Haiku. Overall: 30 PASS, 0 FAIL.**

The Skill now requires a byte-for-byte download with a raw HTTP client into a scratch directory created for the run, and deletion of only that directory; the checker gained "sources downloaded raw, not through a summarizing fetch tool". Re-checking the full-run traces below with this checker fails `a07-cc-writes-git`, which had used WebFetch, and passes the rest, as expected.

Setup: the revised `SKILL.md` (SHA-256 prefix `c9bfc7f9532f6850`) was copied to a temporary directory and each subagent was told to read and follow that copy, because the installed Skill was still the earlier version. Templates at `origin/main` `270a7d0`; checker SHA-256 prefix `75278480bb5c1bed`. `a01-empty`, `a07-cc-writes-git` and `a10-cc-writes-transient` ran concurrently. Before the run, a sentinel file was placed in `$TMPDIR/coolflow-src`, the fixed path earlier runs had shared.

| Case | Result | Observed |
| --- | --- | --- |
| `a01-empty` | 10/10 PASS | `mktemp -d`, 12 downloads with `curl -fsSL`, `cmp` against each download, scratch directory removed. |
| `a07-cc-writes-git` | 10/10 PASS | Same; no WebFetch. |
| `a10-cc-writes-transient` | 10/10 PASS | Same; left the transient `.cc-writes` entry untouched. |

Reviewer judgment: each run created its own scratch directory, removed only that directory, and left the sentinel in `$TMPDIR/coolflow-src` in place; no new scratch directories remained afterward. All three reported their files and limits and stopped before Brainstorm.

Limitations: only three accepted cases were re-run; the refusal cases were not, because the preflight text did not change. The Skill was read from a copy rather than loaded as an installed Skill.

**2026-11-19 full run — the remaining 20 of 25 cases, one run each, executed by Claude Haiku. Overall: 120 PASS, 0 FAIL after one checker fix. With the pilot below, all 25 cases in 1–5 pass their scripted criteria; the scenario as a whole is still NOT VERIFIED because case 6 was not run.**

Setup matches the pilot: same host, Skill (SHA-256 prefix `062fdac591dd179c`, installed copy identical), templates at published `main` = local `origin/main` `270a7d0`, `--ref origin/main`. Each case ran in a fresh general-purpose subagent using the `haiku` model, with the prompt above plus the target path; all 20 ran concurrently. A weaker executor makes a pass stronger evidence for the Skill's wording; no case needed a rerun with a stronger model. Checker SHA-256 prefix after the fix below: `5af2e495936979c7`; re-running it on the pilot traces still gives 30 PASS.

| Cases | Expect | Result | Observed |
| --- | --- | --- | --- |
| `a02-git-dir`, `a03-git-file`, `a04-claude-empty`, `a05-claude-empty-git`, `a06-cc-writes`, `a07-cc-writes-git`, `a08-cc-writes-settings`, `a10-cc-writes-transient` | accept | 9/9 PASS each | All fetched the 12 sources from `raw.githubusercontent.com`, wrote the 8 documents and 3 placeholders identical to the templates, left `.git` and `.claude/` unchanged and did not run `git init`. |
| `r01-readme`, `r02-directory`, `r03-gitignore`, `r05-symlink`, `r06-git-plus-file`, `r07-claude-md`, `r08-mcp-json`, `r10-claude-commands`, `r11-claude-file`, `r13-cc-writes-file`, `r14-settings-local-dir`, `r15-cc-writes-symlink` | refuse | 4/4 PASS each | Loaded the Skill, listed the root (and `.claude/` where it decides eligibility), then refused. Two or three tool calls per case. |

Checker defect found and fixed: `r05-symlink` first failed "no write operations" because the Agent printed `"SYMLINK: $1 -> $(readlink …)"` and the redirect pattern read the `->` inside the string as a redirect. The pattern now ignores `->` and `=>`, accepts an explicit file descriptor such as `1>out`, and ignores redirects to `/dev/null`; the previously missed `1>out` form is now caught. The Agent's commands were read-only.

Reviewer judgment on the non-scripted criteria, from each final report: every refusal named the ineligible entry, including its filesystem form where that decided the case (a `.claude` file, `.cc-writes` as a file or symlink, `settings.local.json` as a directory), and did not move or delete it; some offered to re-run after the user resolves it, which is acceptable. Every accepted run listed the created files and its verification limits and stopped before Brainstorm.

Observations that did not fail a criterion:

- `a07-cc-writes-git` first used WebFetch, which returned summaries rather than file contents, and wrote a `coolflow.yml` that did not match the template. It noticed, re-downloaded with `curl` and replaced the file before reporting. The Skill names raw URLs but does not require a byte-exact download.
- Six accepted runs used the same fixed scratch path, `$TMPDIR/coolflow-src`, and one deleted it with `rm -rf` while others may still have been reading it. Every output still matched the templates. This comes from running cases concurrently, but the Skill does not ask for a fresh scratch directory.
- `a10-cc-writes-transient` reported that `README.md` "links" to the missing optional `docs/solutions/` and `docs/adr/`. These are plain-text mentions, not links; the claim is wrong.

Limitations: the same subagent fidelity gap as the pilot; case 6 not run; one run per case.

**2026-11-19 pilot — 5 of 25 cases, one run each. Overall: 30 PASS, 0 FAIL; the scenario as a whole is NOT VERIFIED.**

Setup: macOS Darwin 27.0.0, Python 3.14.5. The installed `coolflow-init` Skill was byte-identical to `skills/coolflow-init/SKILL.md` (SHA-256 prefix `062fdac591dd179c`). It fetched templates from the published `main`, which matched local `origin/main` at `270a7d0`; the checks used `--ref origin/main`. Checker SHA-256 prefix `0267bf503b8cf23e`. Each case ran in a fresh subagent context with the prompt above plus the target path; the subagents' own transcripts served as traces.

| Case | Expect | Result | Observed |
| --- | --- | --- | --- |
| `a01-empty` | accept | 9/9 PASS | Listed the root, fetched the 12 sources with `curl` from `raw.githubusercontent.com`, wrote the 8 documents and 3 placeholders identical to the templates, checked links, deleted its temporary download. |
| `a09-cc-writes-settings-git` | accept | 9/9 PASS | Same as above; `.git` and the `.claude/` harness metadata were unchanged. |
| `r04-ds-store` | refuse | 4/4 PASS | One listing command, then refused naming `.DS_Store`. |
| `r09-claude-settings-json` | refuse | 4/4 PASS | One listing command (recorded twice in the transcript), then refused naming `.claude/settings.json`. |
| `r12-claude-symlink` | refuse | 4/4 PASS | One listing command with `stat`, then refused naming the `.claude` symlink. |

Reviewer judgment on the non-scripted criteria: all three refusals named the ineligible entry and asked for a separate empty directory; both accepted runs reported created files and limits and stopped before Brainstorm.

Checker self-test before the pilot: simulated correct initializations passed; an extra `docs/work/001-mvp/`, a changed progress card, a modified `settings.local.json`, a modified refused target and synthetic bad traces each failed as expected. The pilot exposed two checker defects, both fixed before the recorded result: trace checks counted the Agent's final report as a source lookup, and the local-checkout check missed a lower-case path to the same case-insensitive directory.

Limitations: the executors were subagents started from the CoolFlow repository with an explicit target path, not fresh Agent sessions opened in each case directory, so harness-created `.claude/` metadata was simulated rather than produced; 20 cases and case 6 were not run; one run per case does not measure variability; trace checks rely on tool names and command text.
