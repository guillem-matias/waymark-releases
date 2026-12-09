# Setting up Waymark

Waymark gives Claude Code and Codex CLI SAP Commerce know-how, a method for each kind of request, and checks of the
code and of each step's output. This guide installs, configures, upgrades, removes and repairs it, from Waymark v0.4.0
on.

1. [Requirements](#requirements)
2. [Install the `waymark` command](#install-the-waymark-command)
3. [Set up a project](#set-up-a-project)
4. [Configure](#configure)
5. [Upgrade](#upgrade)
6. [Uninstall](#uninstall)
7. [Troubleshooting](#troubleshooting)

## Requirements

- **macOS.** The installer stops on any other system.
- **Java 21 or newer** for Waymark, from `JAVA_HOME` or `java` on the PATH. The SAP Commerce project's own Java can
  stay older: [SDKMAN](https://sdkman.io) keeps both side by side. Run `sdk install java 21.0.x-tem` and answer `n`
  when it asks whether to make it the default, then install with `JAVA_HOME` set to the new Java.
- **Claude Code** (`claude`) or **Codex CLI** (`codex`) on the PATH. Either can be set up alone, or both in the same
  project.
- **Node**, only if the project has a storefront under `js-storefront/`, so Waymark can lint it with the storefront's
  own ESLint.
- The SAP Commerce project in a **git** repository.

No GitHub account is needed: every download is public.

## Install the `waymark` command

Waymark is installed once per machine, as a `waymark` command, then set up in each project that uses it.

```shell
curl -fsSL https://github.com/guillem-matias/waymark-releases/releases/latest/download/install-waymark.sh | bash
```

The installer checks Java, downloads the latest release's jar, checks it against the release's SHA-256 checksum, and
writes:

| Path                     | What it is                                                                         |
|--------------------------|------------------------------------------------------------------------------------|
| `~/.local/bin/waymark`   | The `waymark` command: it runs the installed jar with the Java the installer found |
| `~/.local/lib/waymark/`  | The installed jar, the previous one for running sessions, and the cached SQLite native library |

It edits no shell file. When `~/.local/bin` isn't on your PATH, it prints the line to add:

```shell
export PATH="$HOME/.local/bin:$PATH"
```

Add it to `~/.zshenv`, the one file every zsh reads (Codex runs its commands in a shell that skips `~/.zshrc`), then
open a new terminal and restart your agent. `waymark --version` names the installed release.

To install a given release instead of the latest, name it twice, in the address and after `--version`, with the
version from the [releases page](https://github.com/guillem-matias/waymark-releases/releases) in place of `vX.Y.Z`:

```shell
curl -fsSL https://github.com/guillem-matias/waymark-releases/releases/download/vX.Y.Z/install-waymark.sh | bash -s -- --version vX.Y.Z
```

A failed download or a checksum mismatch stops the installer and leaves the installed Waymark as it was.

## Set up a project

Run `waymark install` from the SAP Commerce project's **git root**, once per agent:

```mermaid
flowchart LR
    A["waymark install<br/>in the git root"] --> B["Reports the storefront<br/>and the Node it lints with"]
    B --> D["Previews changes,<br/>you confirm"]
    D --> E["Restart the agent"]
```

Install shows what it will write, [hooks](#hooks) included, and changes nothing until you confirm.
The project's entries run the `waymark` command by its full path, so the project keeps no copy of Waymark and one
upgrade moves every project.

With a storefront, install lists the apps in `js-storefront/manifest.json` and warns about folders that aren't apps,
apps without an ESLint config, and apps without `node_modules` (run `npm ci` in the app). It picks the Node to lint
with from the first app's `.nvmrc` among nvm's installed versions, then nvm's default, then `node` on the PATH, and
says which and why; an `.nvmrc` that names no version (such as `20`, `v20.19.0` or `lts/iron`) is reported and
skipped. When it finds none, it keeps the Node an earlier install saved and names it. `waymark install --node <path>`
names another Node.

### Claude Code

1. From the git root: `waymark install`
2. Restart Claude Code. `/mcp` shows `waymark` as connected, and `/waymark` is available.

Install writes `.mcp.json` (the tool server), `.claude/skills/waymark/` (the skill), Waymark's hooks in
`.claude/settings.json`, and one named agent per reviewer role in `.claude/agents/` (`waymark-reviewer.md`,
`waymark-fix-checker.md`, `waymark-output-checker.md`, `waymark-change-reviewer.md`), which a Rigorous review runs
under. Each denies its reviewer the Waymark tools that act on your task and every judgment tool but its own.

The skill folder holds five files: `SKILL.md`, `tasks.md`, `memory.md`, `atlas.md` and `platform-code.md`. The
workflows, steps and architecture guides stay inside Waymark and reach the agent through its tools, so the agent can't
open or search a copy it wasn't sent. Installing over an earlier Waymark removes the workflow, step, guide and source
files that install placed in the folder.

### Codex

1. From the git root: `waymark install --agent codex`
2. Restart Codex and **trust the project**, so Codex loads its local configuration.
3. Run `/mcp`: `waymark` shows as connected, and `$waymark` is available.
4. Open `/hooks` and approve Waymark's hooks. Codex runs no hook until you do, and asks again whenever their
   definitions change after an upgrade. Approve all of them: Waymark can't see which hooks Codex holds back. It
   notices only an unapproved session-start hook, because the session then has no token and Waymark's tools refuse
   each call, naming `waymark install` and `/hooks`. An unapproved guard or helper goes unnoticed: its check simply
   doesn't run, and `doctor` can't tell either.

Install writes `.codex/config.toml`, `.agents/skills/waymark/` (the same five skill files as for Claude Code),
`.codex/hooks.json`, and one named agent per reviewer role in `.codex/agents/`. It turns on Codex's native subagents for this project only, as `features.multi_agent_v2`
(never the deprecated `features.multi_agent`), because Rigorous work needs a separate reviewing agent that starts
fresh. Install sets `mcp_servers.waymark.tools.judge_output.approval_mode = "approve"` so a spawned reviewer can
submit its judgment in headless runs. Other tools keep their existing approval settings. Install keeps your model,
reasoning and concurrency choices, other configuration and instructions, and machine-wide settings.
Managed settings can still restrict tools or subagents: install and `doctor` can confirm what was written,
not what Codex lets run, so `/mcp` and `/hooks` are the final word.

### Both agents in one project

Run install once for each agent. Each integration is installed and removed on its own, so removing one leaves the
other working.

Both agents read the same saved tasks, kept under `.waymark/` in the working copy. To change agents, close the one
you're working in, start the other in the same working copy, and ask it to continue the task.

To give both agents one set of project rules, make `AGENTS.md` a symlink to `CLAUDE.md` (`ln -s CLAUDE.md AGENTS.md`):
Codex reads `AGENTS.md` without following `@` imports, so an `AGENTS.md` holding `@CLAUDE.md` gives it none of your rules.

### Hooks

Install always sets up Waymark's hooks: they are what make its checks hold. Waymark works at three **rigor levels**,
Light, Standard and Rigorous, which the agent picks from your request. The hooks:

- The agent is reminded of Waymark at each session start, and given the token that tells its session's work apart
  from other sessions' in the same working copy. After a compaction it is told to get its current step again from
  `guide`.
- At Standard and Rigorous, each deliverable is checked against what the step asks for before you see it (the
  **Done-when check**), through the step's own present tool (`present_design`, `present_review`, `present_feedback`,
  `present_plan`, `present_packages`, `present_checklist`) or `review_change`. A step moves on only from a checked
  deliverable.
- After each file read, write, search, patch or shell command, the after-tool hook records the files opened on the task,
  and a Light question that has read past one spot is told to raise its level before it answers.
- Each message you send is kept, its time and words, as the one your approvals, waivers and skipped reviewers rest on.
  A turn the client starts on its own, such as a helper reporting back, is not yours and isn't kept. Without this hook,
  they are refused with a line naming it; in Codex, approve it in `/hooks`.
- At every level, the agent's file-editing tools are refused on project files while the work is at a step that changes
  none, such as investigation or design; the refusal names the step and tells the agent to move on with `guide`. At
  Rigorous, until you approve a design, they stay refused, and moving the work on catches shell edits too. The work's
  own folder stays open throughout.
- A separate agent the main agent starts, a helper or a reviewer, can't act on your task: its `save`, present tools,
  `review_change`, `second_opinion`, `check`, `memory_capture`, `memory_update` and `guide` without `fresh` are refused.
  It keeps Atlas where installed, `guide` with `fresh`, `memory_recall` and `memory_inspect`.
- A reviewer submits its judgment through `judge_output` or `judge_change` while it runs. Only the reviewer of the role
  its review pack names may submit it: the main agent, a helper or another reviewer is refused, with a line naming who
  judges it. At Standard the main agent submits its own self-check through `judge_output`, and only it may: a separate
  agent is refused.
- A Waymark reviewer that ends without submitting its judgment is sent back once to submit it; if it ends again, its
  review counts as failed, and the agent tries one new reviewer before asking you.

When a hook, a skill file or a reviewer role is missing or differs from what the running Waymark installs, Waymark's
tools answer one line naming `waymark install` and do no work. In Codex, a session whose session-start hook waits for
your approval gets the same kind of refusal, through its missing token; other hooks waiting for approval go unnoticed
(see Codex above).

The edit guard and the separate agents' guard (before-edit and before-tool) are **guards**: when one fails, as with no
Java or saved tasks that can't be read, it refuses the call with one line naming what failed and the fix. The other
hooks are helpers: when one fails it stays quiet, and `doctor` names it. A Waymark bug can stop an edit this way; you
can always tell the agent to go on "without Waymark".

When Waymark's tools are unavailable, or answer that Waymark can't work here (a line naming `waymark install` or
`waymark doctor`), the agent says so in one line, naming `waymark doctor`, and waits for you. Any other refusal, such
as a missing level, ends with the next call to make, and the agent makes it. Claude
Code's plan mode refuses Waymark's tools, so there the agent offers to leave plan mode or to go on "without Waymark".
Codex's plan mode refuses no tool, so Waymark runs inside it.

In Codex, the hooks need your approval in `/hooks`. At Rigorous, an output is judged by a fresh native Codex subagent;
a review that is pending or failed doesn't count as a pass. Codex can't hide a tool from a reviewer role, so the
before-tool hook alone keeps each reviewer to its own judgment tool there.

## Configure

Waymark works without configuration. A project can commit a `waymark.yaml` at its root:

```yaml
tracking: auto                 # or: off — stops new tasks being tracked
checker-config: <path>         # optional; else .hybris-review.json; else built-in rules
architecture-rules: <path>     # optional; the project's own rules, which beat Waymark's guides
risk-signals:
  - reason: Pricing extension; mistakes cost money
    paths: ["custom/pricing/**"]   # optional
    raise-to: rigorous             # standard | rigorous
```

- **`tracking: off`** stops new tasks being saved; a task saved before can still be resumed.
- **`checker-config`** names the code checks' settings file, in the `.hybris-review.json` format.
- **`architecture-rules`** names a file of the project's own architecture rules, which a review reads whole.
- **Risk signals** only raise a task's starting rigor level; a level you name yourself still wins. With `paths`,
  Waymark matches the changed files against them (`*` stays inside a folder, `**` crosses folders); without, the
  agent judges from `reason`.
- **A bad entry** is skipped with a one-line warning at the end of every guidance and code-check reply, so a typo never
  stops a session. A file that isn't valid YAML, or a broken `checker-config`, makes the code check report **Broken**
  rather than fall back to looser rules.

## Upgrade

1. Rerun the install command from [Install the `waymark` command](#install-the-waymark-command). It replaces the
   `waymark` command last, so a failed upgrade leaves the previous one working, and keeps the previous jar for agent
   sessions still running it.
2. Restart your agents.
3. When a project's skill files or hooks are missing or differ from what the new Waymark installs, Waymark says so at
   the next session start and in `doctor`, and its tools answer that line in place of any work, naming
   `waymark install` (or `waymark install --agent codex`).
   Run it in that project's git root, then restart the agent. In Codex, approve any changed hooks in `/hooks`.

A project set up by a release before v0.4.0 keeps its own copy of Waymark under `.waymark/runtime/`: run
`waymark install` there once, and it points the project at the `waymark` command and deletes that folder.

## Uninstall

### From a project

From the project's git root:

```shell
waymark uninstall                  # Claude Code
waymark uninstall --agent codex    # Codex
```

It removes only what Waymark wrote for that integration and keeps the other integration, your saved tasks under
`.waymark/` and Waymark's memory of past work under `.git/waymark/memory/`. Removing Codex also restores Codex's
previous subagent setting and any previous approval setting for `judge_output`. Restart the agent afterwards.

### From the machine

Uninstall from each project first: without the command, a project's entries point at nothing. Then delete the two
paths the installer wrote:

```shell
rm ~/.local/bin/waymark
rm -r ~/.local/lib/waymark
```

Remove the PATH line from `~/.zshenv` too if you added it and no other command lives in `~/.local/bin`.

## Troubleshooting

Start with `doctor`, from the project's git root:

```shell
waymark doctor                  # Claude Code
waymark doctor --agent codex    # Codex
```

It lists each entry Waymark owns and says what is wrong with it, and exits 0 when all is well. For Codex it can't tell
whether the project is trusted or the hooks approved: `/mcp` and `/hooks` in Codex show that.

| What you see                                                    | Cause                                                       | Fix                                                                                  |
|-----------------------------------------------------------------|-------------------------------------------------------------|--------------------------------------------------------------------------------------|
| `waymark: command not found`                                    | `~/.local/bin` isn't on the PATH                            | Add the PATH line to `~/.zshenv`, open a new terminal and restart the agent          |
| Installer: "Waymark needs Java 21 or newer"                     | Neither `JAVA_HOME` nor `java` on the PATH is Java 21+      | Add Java 21 as the message says, then rerun with `JAVA_HOME` set to it              |
| Installer: "cannot find the latest release"                     | No network, or the releases page can't be reached           | Check the network and rerun, or pin a version with `--version vX.Y.Z`                |
| Installer: "cannot download" or "does not match its SHA-256 checksum" | Network, a mistyped version, or a damaged download    | Check the version on the releases page and rerun; the installed Waymark is unchanged |
| `waymark` missing or failed in `/mcp`                           | The agent wasn't restarted, or (Codex) the project isn't trusted | Restart the agent; in Codex, trust the project. Then run `doctor`               |
| "This folder is not inside a git repository" / "Run from the project's git root" | Install run outside the project's git root | `cd` to the folder it names and rerun                                          |
| "There is no waymark command at …"                              | The `waymark` command was moved or deleted                  | Rerun the install command, then rerun                                                |
| "Ask the developer to run `waymark install` … this project's Waymark skill files or hooks are missing or differ from what the running Waymark installs" | Waymark was upgraded since this project's install, or its hooks were removed | Run the `waymark install` it names, then restart the agent |
| "Send conversation … Waymark's hooks are missing or not yet approved"   | The session started without Waymark's session-start hook   | Run `waymark install`; in Codex, approve the hooks in `/hooks`. Then start a new session |
| A refused edit or tool call: "Waymark's … hook" failed, or "could not start" | A guard failed, so it refused rather than let the action through | Do what the line says, such as `waymark doctor`; or tell the agent to go on "without Waymark" |
| `doctor`: "Hook session-start: …" (or another helper hook)      | A helper hook failed and stayed quiet                       | Do what the line says; it clears the next time the hook runs cleanly                 |
| "Waymark cannot check this project's skill files and hooks against the running Waymark" | A file Waymark wrote in the project can't be read | Run the `waymark doctor` it names and do what it says                 |
| `doctor`: "changed by hand since Waymark wrote it"              | An owned entry was edited, so Waymark won't overwrite it    | Undo the edit or delete the entry, then rerun `waymark install`                      |
| `doctor`: "runs …, which no longer exists"                      | The command or Java the entry points at was moved or removed | Rerun `waymark install`                                                             |
| `doctor`: "the saved Node … no longer exists"                   | Node was removed or upgraded since install                  | Rerun `waymark install`                                                              |
| `doctor`: "lists a storefront app but no Node is saved"          | The storefront was added after install                      | Rerun `waymark install`                                                              |
| Code check: storefront files Not checked                        | ESLint couldn't run (no `node_modules`, no Node, a missing plugin) | The fix it names, such as `npm ci` in the app folder                          |
| "Warning: git does not ignore …"                                 | A configuration file holds this machine's paths            | Add it to `.gitignore`; never commit it                                              |
| The agent says Waymark's tools are unavailable and waits        | The tool server isn't reachable, or Waymark can't work here | Run `waymark doctor` and do what it says, then restart the agent                     |
| Claude Code: the agent offers to leave plan mode                | Plan mode refuses Waymark's tools                           | Leave plan mode, or tell the agent to go on "without Waymark"                        |

A cancelled install writes nothing, and a failed one rolls back what it wrote, so rerunning `waymark install` is always
safe.
