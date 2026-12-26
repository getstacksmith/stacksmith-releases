# Stacksmith

[Stacksmith](https://getstacksmith.app/) is a free CLI and local daemon for running
development stacks on Apple silicon Macs with macOS 14 or later. This repository
hosts release downloads, documentation and public issue tracking.

## Command-line tool

```sh
brew install getstacksmith/tap/stacksmith
```

Follow the [quick start](https://getstacksmith.app/docs#quick-start) to try a local
server and smoke test. For a new project, run `stacksmith init` to create a starter
`.stacksmith.yml`. Review its commands before running the stack.

In a project with a `.stacksmith.yml`, run these commands one at a time.

```sh
stacksmith validate
stacksmith up -d
stacksmith status
stacksmith logs
stacksmith diagnose
stacksmith down
```

The daemon starts on demand, manages processes across terminal sessions and exits
when idle. Use `stacksmith up` to stream logs in the foreground and press Ctrl-C
to stop the components it started. For other commands, run `stacksmith --help`
or read the [CLI documentation](https://getstacksmith.app/docs).

## Releases

Look for tags starting with `cli-v` on the
[Releases page](https://github.com/getstacksmith/stacksmith-releases/releases).
The CLI and daemon are the only supported product.

## Issues and support

[Report an issue](https://github.com/getstacksmith/stacksmith-releases/issues)
with the output of `stacksmith --version`, your macOS version and the smallest
example that reproduces the problem. Remove private data and secrets before
posting configurations or logs.

Support and maintenance are best effort. There is no guaranteed response time,
fix or release schedule. Stacksmith is provided as is to the extent permitted by
law. Your statutory rights are unaffected. See the
[terms of use](https://getstacksmith.app/terms).

## Legacy macOS GUI

The macOS GUI is discontinued. Historical tags beginning with `v` and the
existing update feed are retained for legacy installations. The
[archived agent instructions](agent-skill/) describe the discontinued GUI and
its bundled MCP server.
