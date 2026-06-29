# Nuramem CLI — `nura`

Cross-model memory from the terminal. This repo hosts the **release binaries**
for the `nura` command-line client (used by Homebrew and Scoop). The CLI source
lives in the main Nuramem repository.

## Install

```sh
# Homebrew (macOS / Linux)
brew install nuramem/tap/nura

# Scoop (Windows)
scoop install nura

# Python (any platform)
pipx install nuramem      # or: uvx nuramem

# Universal installer
curl -fsSL https://get.nuramem.ai | sh
```

The Homebrew/Scoop channels install a standalone binary (no Python toolchain
required), published here from the release pipeline. `pipx`/`uvx` install the
[`nuramem`](https://pypi.org/project/nuramem/) distribution from PyPI.

## What `nura` does

Capture into your memory (`nura save`), recall it (`nura search`, `nura briefing`,
`nura schema`), wire Nuramem's MCP server into your AI clients (`nura connect`),
and install the memory skill (`nura skill install`) — all backed by
[Nuramem](https://nuramem.ai), your cross-model memory layer.
