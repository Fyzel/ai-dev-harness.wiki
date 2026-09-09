# ai-dev-harness

A personalized, security-hardened harness for running **Claude Code** inside a
container: a default-deny egress firewall, blocked telemetry, and persistent
authentication — published as a ready-to-run image on GHCR, plus helper scripts
for building it, verifying the firewall, and opening AI-assisted pull requests.

For the canonical, always-current docs see the repo:
[`README.md`](https://github.com/Fyzel/ai-dev-harness/blob/main/README.md) and
[`.devcontainer/README.md`](https://github.com/Fyzel/ai-dev-harness/blob/main/.devcontainer/README.md)
(the authoritative firewall / allowlist / persistent-auth reference).

## What it gives you

Claude Code runs as the non-root `node` user with:

- **Default-deny egress firewall** — only an allowlist (GitHub, npm, Anthropic
  APIs, VS Code, Ubuntu mirrors, the Claude Code updater, PyPI, MDN, npm docs,
  raw GitHub content) is reachable; IPv6 is locked down; telemetry endpoints
  are deliberately excluded.
- **Manual egress overrides** — set `FIREWALL_EXTRA_RULES` (via `--env-file`)
  to reach hosts specific to your own setup (e.g. a LAN Ollama instance)
  without editing the image; every entry requires an explicit protocol and
  port, no wildcards.
- **Telemetry off at the source** — `DISABLE_*` env vars enforced at highest
  precedence via `managed-settings.json`, so they can't be re-enabled from inside.
- **Persistent authentication** — `~/.claude` (`CLAUDE_CONFIG_DIR`) and
  `~/.config/gh` (`GH_CONFIG_DIR`, for `gh auth login`) each on their own named
  volume; logins survive rebuilds and `--rm` runs.
- **Firewall enforced on every start** — an `ENTRYPOINT` programs the firewall
  before running your command (fail-closed), whether launched via the dev
  container or a raw `podman`/`docker run`. Requires `NET_ADMIN` + `NET_RAW`.

## Quick start

**VS Code dev container:** install the *Dev Containers* extension + a container
engine (Docker or Podman), open the repo, run *Dev Containers: Rebuild Container*,
then `claude` in a terminal. To use **Podman**, set
`"dev.containers.dockerPath": "podman"` in VS Code settings (no repo change). In
this path the firewall is programmed via `postStartCommand`.

**Podman** (recommended — daemonless, rootless by default; no long-lived
root-owned socket like Docker's):

```bash
podman run --rm -it \
  --cap-add=NET_ADMIN --cap-add=NET_RAW \
  -v claude-code-config:/home/node/.claude \
  -v gh-config:/home/node/.config/gh \
  -v "$PWD:/workspace:Z" \
  ghcr.io/fyzel/ai-dev-harness:latest
```

**Docker** — same invocation, swap the binary (drop `:Z` if your platform's
Docker doesn't need SELinux relabeling, e.g. Docker Desktop on Windows/macOS):

```bash
docker run --rm -it \
  --cap-add=NET_ADMIN --cap-add=NET_RAW \
  -v claude-code-config:/home/node/.claude \
  -v gh-config:/home/node/.config/gh \
  -v "$PWD:/workspace:Z" \
  ghcr.io/fyzel/ai-dev-harness:latest
```

`$PWD:/workspace` bind-mounts your current host directory — the repo you want
Claude Code to work on — to `/workspace` inside the container. Run this from
that repo's root (`cd` there first); nothing mounted at `/workspace` means no
code to work on.

The entrypoint programs the firewall, then drops you into bash as `node`. The
`claude-code-config` and `gh-config` volumes persist your Claude Code and `gh`
logins across runs. To skip the firewall (debugging), add
`--entrypoint /bin/bash`.

## Tooling

- `bin/build-image [--push]` — build / push the image to GHCR.
- `bin/verify-firewall` — build + run the firewall standalone; exit 0 = enforced.
- `bin/create-pr [base-branch]` — draft a PR from your commits + diff with a local
  Ollama model, then open it via `gh` (config: copy `ollama-dev.sample.json` to the
  gitignored `ollama-dev.json`).

## CI

`build-image.yml` builds on every PR and pushes on merges to `main` / tags.
`lint-actions.yml` runs `actionlint` on workflow changes. Third-party actions are
pinned to commit SHAs (Dependabot keeps them current).
