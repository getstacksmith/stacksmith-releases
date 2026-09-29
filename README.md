# Stacksmith

[![Nice](https://api.nice.sbs/badge/n_Ie7NsW1dtjQ6.svg)](https://nice.sbs/button?id=n_Ie7NsW1dtjQ6)

This public repository hosts release downloads and public issue tracking for
[Stacksmith](https://getstacksmith.app/), a macOS app for running and inspecting
local development stacks.
It also hosts releases of the free `stacksmith` command-line tool.

The application source code is not published here.

## Downloads

Use the latest release from the
[Releases](https://github.com/getstacksmith/stacksmith-releases/releases) page,
or download Stacksmith from [getstacksmith.app](https://getstacksmith.app/).
App releases are tagged `v…`; command-line tool releases are tagged `cli-v…`.

## Updates

Release archives are Developer ID signed and notarized by Apple. Stacksmith may
also use release assets from this repository for in-app update delivery.

## Command-line tool

`stacksmith` runs the same stacks from the terminal, with no need for the app.
It is free. It needs an Apple silicon Mac running macOS 14 or later.

```sh
brew install getstacksmith/tap/stacksmith
```

Then, in a folder with a `.stacksmith.yml`:

```sh
stacksmith up          # start the stack and stream its logs; Ctrl-C stops it
stacksmith up -d       # start it in the background
stacksmith status      # component state
stacksmith logs -f     # follow logs
stacksmith down        # stop it
```

Run `stacksmith --help` for everything else, including `run`, `diagnose`,
`secrets`, and `init`.

Stacks run in a background daemon that starts on first use and exits when
nothing is running, so any terminal can check on them or stop them. The app
and the CLI share projects and Keychain secrets. A project can be run by
only one of them at a time.

CLI releases are tagged `cli-v…`. Direct downloads are on the
[Releases](https://github.com/getstacksmith/stacksmith-releases/releases) page;
they are Developer ID signed and notarized.

## Agent skill (Claude & Codex)

The [`agent-skill/`](agent-skill/) folder contains an installable skill that teaches AI
coding agents to author `.stacksmith.yml` files and control a running Stacksmith app through
its MCP server. It covers both Claude Code (an Agent Skill) and Codex CLI (an `AGENTS.md`).
See [agent-skill/README.md](agent-skill/README.md) for install steps.

## Issues

Use
[GitHub Issues](https://github.com/getstacksmith/stacksmith-releases/issues) for
public bug reports, feature requests, and release-specific problems.

Do not post licence keys, order details, private project files, logs containing
secrets, or other sensitive information in public issues.

## Support

For product information, purchase links, documentation, and support, visit
[getstacksmith.app](https://getstacksmith.app/).
