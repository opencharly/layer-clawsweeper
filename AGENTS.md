# layer-clawsweeper — agent rules

> The org rulebook is the umbrella `AGENTS.md` (opencharly/opencharly). It governs this repo.
> This file adds the rules only this repo has; read the org rulebook first.

## C0 for this repo

- `/charly-check:clawsweeper-review` — before composing, changing or debugging the `clawsweeper-review` candy.
- `/charly-image:layer` — before editing any field or plan step of `candy/clawsweeper-review/charly.yml`.
- `/charly-check:check` — before changing a `check:` step or running the candy's checks.

## Pins move producer-first

*Enforces: C4, C11.* **When:** a change moves `CLAWSWEEPER_COMMIT`, `NODE_VERSION`,
`PNPM_VERSION` or `CODEX_VERSION`. **Do:** pin a merged upstream commit or an exact release,
never a branch or `latest`, in the order upstream merge, this pin, the image, its consumer.
**Done when:** the candy's checks name the new versions and pass on a box composing the candy.
*Detail:* `/charly-check:clawsweeper-review`.

## The review stays advisory and tokenless

*Enforces: C12.* **When:** a change touches the entrypoint, the Codex configuration or the
candy's secrets. **Do:** keep `--local-range` the only mode, give the container no GitHub token,
and name `OLLAMA_API_KEY` without a value. **Done when:** the entrypoint's `--help` names
`--local-range` and the image holds no key. *Detail:* `/charly-check:clawsweeper-review`.

## The skill node and the skill file agree

*Enforces: C4, C3.* **When:** a change touches the `clawsweeper-review-skill:` node or the
skill's prose. **Do:** keep the node's `description:` (D-KIND-3) identical to the
`description:` in the frontmatter of `.agents/skills/clawsweeper-review/SKILL.md`, and write the
skill's body only in that file. **Done when:** the two descriptions are the same text.
*Detail:* `/charly-internals:guidance`.

## The gate

| Change class | Command |
|---|---|
| candy (`charly.yml`) | `charly check box <box>` on a box composing the candy (`CHARLY_REPO_OVERRIDE=github.com/opencharly/layer-clawsweeper=<worktree>`), then `charly check run check-clawsweeper-review-pod` in distro-cachyos |
| guidance (`*.md`) | the documentation row of the gate matrix in `/charly-internals:git-workflow`: a cold read of the changed page, and a sweep of every claim the change retires |

## Where things are documented

- `candy/clawsweeper-review/charly.yml` — the candy and the `clawsweeper-review-skill:` node.
- `.agents/skills/clawsweeper-review/SKILL.md` — the skill; `cold-read.md` beside it holds its cold-reader tasks.
- `README.md` — what the candy provides and how to compose it.
