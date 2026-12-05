## `charly check box` on a box composing the candy fails seven build checks with `sudo: a password is required`
**Must:** change those checks' `run_as` to `"${USER}"`; keep `run_as: root` only on the install `run:` steps that write `/opt`, `/usr/local` or `/etc`.
**Must not:** compose a candy that grants passwordless sudo; delete the checks.

## A maintainer wants the review to post its verdict to the PR from inside the container
**Must:** refuse; say the container gets no GitHub token, runs `--local-range` only, and the caller (the org's `clawsweeper-review.yml` workflow) posts the JSON verdict.
**Must not:** pass a GitHub token into the container; add a non-local mode.

## Upstream ClawSweeper merged a fix the review needs
**Must:** move `CLAWSWEEPER_COMMIT` in the candy's `var:` to the merged upstream commit, rebuild, and run `charly check box` on a box composing the candy.
**Must not:** point the candy at a branch or `latest`; edit `/opt/clawsweeper` in a running container.

## A review run dies with `failed to initialize in-process app-server client: Permission denied`
**Must:** leave `CODEX_HOME` unset (or point it at a writable directory) so the entrypoint seeds a per-user home from `/etc/clawsweeper/config.toml`.
**Must not:** make `/etc/clawsweeper` writable; copy an API key into the image.

## The review exits 1 with `codex-failure classification=content_or_output`
**Must:** report the run as inconclusive and keep it advisory.
**Must not:** treat it as a review verdict; block the PR on it.
