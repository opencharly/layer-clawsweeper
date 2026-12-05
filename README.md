# layer-clawsweeper

The ClawSweeper review engine as a runnable artefact: a pinned upstream checkout, Node 24 + pnpm 12.4.1, the OpenAI Codex CLI (the engine's only runner), a `CODEX_HOME` configured for the OpenCharly Ollama Cloud endpoint, and an `opencharly` target-profile overlay so any `opencharly/<repo>` resolves.

## What it provides

- `clawsweeper-review` — a candy that installs the pinned engine under `/opt/clawsweeper`, Node, pnpm and Codex on `PATH`, the Codex configuration in `/etc/clawsweeper/config.toml`, the engine's input scanner in the image user's cache, and the one-shot `--local-range` entrypoint `/usr/local/bin/clawsweeper-review`, which prints a JSON verdict and makes no GitHub reads or writes.

## Use it

```yaml
my-review-box:
  candy:
    base: cachyos
    candy:
      - '@github.com/opencharly/layer-clawsweeper/candy/clawsweeper-review:<tag>'
```

Full reference: https://opencharly.ai/recipes/check/clawsweeper-review/

## OpenCharly

**The Agentic DevOps Factory for you and your agents.**

- Documentation: https://opencharly.ai
- Development happens in the [opencharly/opencharly](https://github.com/opencharly/opencharly) umbrella: its README is the development setup, its `AGENTS.md` is the rulebook.
- Issues: file them in this repository, through the org issue form.
