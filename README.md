# Blackbaud Agent Skills

Agent skills for working with **Blackbaud Raiser's Edge NXT** (RE NXT), the nonprofit fundraising CRM. Each skill is a self-contained folder of Markdown that teaches an AI coding agent how to do one thing well — either integrate with the SKY API or operate the web UI — using accurate, sourced detail rather than the model's (often stale) guesses.

## Skills

| Skill | Use it when you're… | Don't use it for… |
|---|---|---|
| [`re-nxt-sky-api`](./re-nxt-sky-api) | Building a **programmatic integration** against the SKY REST API (`api.sky.blackbaud.com`) — reading/writing constituents, gifts, fundraising data, etc. | Driving the web UI |
| [`use-re-nxt`](./use-re-nxt) | Having an agent **operate the RE NXT Web View in a browser** — clicking through pages to add gifts, manage constituents, build lists, work a portfolio | Bulk/automated data work (use the API skill — it's faster and more reliable) |

The two are complementary and cross-reference each other: prefer the API for automation, the UI skill when a human-style click-through is what's actually available.

## Installing

A skill is just its folder. Drop it where your agent harness discovers skills:

- **Claude Code** — copy or symlink the skill folder into your skills directory:
  ```bash
  # user-level (available everywhere)
  ln -s "$(pwd)/re-nxt-sky-api" ~/.claude/skills/re-nxt-sky-api
  ln -s "$(pwd)/use-re-nxt"     ~/.claude/skills/use-re-nxt
  ```
  or per-project under `<project>/.claude/skills/`. (A `.skill` package can also be produced from a folder via the skill-creator's `package_skill.py`.)
- **Codex / other harnesses** — place the skill folder in whatever directory that tool loads skills (or agent instructions) from. The content is plain Markdown and harness-agnostic; only the install location differs.

**Symlinking is recommended** over copying so the weekly updates (below) take effect on the next `git pull` with no re-install.

## Updates

These skills are **refreshed weekly** to track Blackbaud's changes (the SKY API gains fields; the Web View UI gets relabeled). Pull the latest and, if you symlinked, you're done:

```bash
git pull
```

If you copied the folders instead, re-copy them after pulling. When the live product disagrees with a skill, **trust the live product** and please open an issue/PR — the skills aim to be current but Blackbaud ships continuously.

## How a skill is structured

Each skill uses **progressive disclosure** so the agent only loads what it needs:

```
<skill-name>/
├── SKILL.md            # always-loaded: name + description (triggering) and a lean router
├── references/         # loaded on demand: detailed, per-topic playbooks the router points to
│   └── *.md
└── evals/evals.json    # test prompts used to validate the skill (dev only; inert at runtime)
```

`SKILL.md` is a **router**: it orients the agent and sends it to the one or two reference files relevant to the task, rather than dumping everything into context. Detail (endpoints, request/response shapes, verbatim UI labels, gotchas) lives in `references/`.

## Sources & accuracy

Content is derived from Blackbaud's own materials — the SKY API OpenAPI specs and the RE NXT help center (`webfiles-sc1.blackbaud.com`) — plus reputable community references, not model recall. References cite where each piece came from and flag anything inferred rather than confirmed.

## Developing & testing

These skills were authored and benchmarked with the **skill-creator** workflow (draft → run test prompts with vs. without the skill → grade → review → iterate). Notes for contributors:

- `evals/evals.json` in each skill holds the test prompts and assertions. Run the eval loop when you change a skill to confirm it still beats the baseline.
- `*-workspace/` directories are **development scaffolding** (eval runs, gradings, benchmark reports, the HTML review viewer). They are **not** part of any skill and should not be installed or committed — see `.gitignore`.
- Keep `SKILL.md` lean; push detail into `references/`. Explain *why* a step matters so the agent can generalize, and prefer verbatim labels/field names for anything the agent must match exactly.
