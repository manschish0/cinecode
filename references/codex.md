# Cinecode in Codex

Read this when using the kit in Codex. Apply these host mappings wherever a
reference, template, generated brief or copied project file names Claude tools.
Keep the film's creative workflow, approval gates and portable scripts.

## Skill loading and paths

Select the installed skill normally, explicitly with `$cinecode` when useful,
and read its `SKILL.md`. `KIT` is the folder containing that file. A global Codex
installation can live at `~/.agents/skills/cinecode`; the Cursor path in the
repository's `AGENTS.md` is an example for that host. Automatic discovery makes
an additional project instruction unnecessary. Create films in a separate
project folder, using the current workspace and its permissions.

## Questions, approval gates and media

Use a question tool available in the current Codex session, respecting its
schema and mode restrictions, or ask in chat. Do not call Claude's
`AskUserQuestion`, `SendUserFile`, `wrap_up` or Skill tool. Show the plan, stills
or draft before requesting its approval. Preserve the user's mode, purpose,
music, voice, production pace and finishing choices; the host mapping does not
authorize additional installs, paid services or production steps.

Display images and supported media inline using absolute filesystem paths.
Use Codex's available preview/file tools or clickable absolute file links for
other deliverables. Viewing an image yourself does not establish that the user
reviewed or approved it. End a gate with the actual question through a supported
tool or the final chat response; a Claude `wrap_up` box is not required.

## Guard and portable checks

The preserved `SKILL.md` hooks, `hook.cjs` and `guard.py` use Claude lifecycle
events, paths, environment variables and transcript/tool payloads. They are not
a Codex guard integration. Do not register them as Codex hooks, invent Claude
environment variables to activate them, or report their checks as enforced.

Track approvals and open notes in `STATE.md`; check the current gate before
moving forward, keep review images small, and use `make.py` and `qc.py` for
their portable checks. A missing Claude guard trace is not a missing rendering
dependency. Keep keys out of chat, logs and project files; use `keys.py` and the
tools that consume keys rather than reading `~/.cinecode/keys.env`. These are
agent responsibilities in Codex, not automatic protection supplied by the hooks.

## Handoffs

Save the phase, approved choices, open notes and next action in `STATE.md`.
Resume by loading this skill and reading `STATE.md` and the files it names.
Claude's `mcp__ccd_session__start_session`, `claude://` links and `handoff.py`
launch branches are not Codex handoff mechanisms. Use Codex's chat-management
tools only when the user requests a new chat or explicitly accepts a handoff;
otherwise continue in the current chat. A new chat can start with
"Use $cinecode and continue from STATE.md in <project folder>".

## Usage, models and helpers

Use Codex's usage interface or an available usage tool for account usage.
`usage.py` reads Claude sessions and pricing; its token/load estimates and the
Claude guard's context thresholds are not Codex measurements. Do not infer
film-specific cost from account-wide limits or invent unavailable token counts.
Keep project progress and any estimates in `STATE.md`, labelled appropriately.

Treat `sonnet`, `haiku`, `inherit` and model names printed by `brief.py` as
Claude-specific guidance. Use the current session's model and the actual Codex
tool schema; select a different supported model only when authorized by the
user or applicable instructions. Delegate only when available and permitted by
the session's delegation rules, using subagent tools for subtasks rather than
creating sidebar chats. When delegation is unavailable, perform the work in the
main chat and disclose that a self-review is not an independent viewer review;
never claim that a helper ran. Script-based checks remain scripts' work.

## Maintaining Codex compatibility

Keep this guide, its entry in `SKILL.md`, and the README notes when integrating
upstream updates. Preserve any uncommitted local changes before updating, then
reload the skill and check Codex discovery. A generic frontmatter validator may
reject the retained Claude `hooks` extension; verify discovery with the actual
Codex loader as well, and report the validator limitation separately.
