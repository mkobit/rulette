# Rulette

> **Status: paused since 2026-12-22.**
> There is no published release and no planned work.

Rulette is a Rust command-line compiler for AI-agent rules and skills.
It reads native files from one tool, reports what a target cannot represent, and stages the output for review before it writes to a destination.
It can also read and write [Agent Plugins](https://agent-plugins.org/specification) 1.0.0 packages.

## Why it is paused

- [Agent Plugins 1.1](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.1.0.md) adds portable hooks to skills and MCP servers, so one manifest could serve many tools as support grows.
  Support is incomplete: on 2026-12-22, [Codex rejected 1.1 packages](https://github.com/openai/codex/issues/68670) and Claude Code ignored the portable hooks.
- [Rulesync](https://github.com/dyoshikawa/rulesync) converts many more tools and can write to a separate build directory.
- The dotfiles that motivated this project already build, install, and pin their plugins without a converter.

Two capabilities remain distinct: Rulette fails on conversion loss unless `--allow-lossy` is set, and it publishes only from a reviewed plan.

## When to resume

Resume if there is a real need to transform skill content that templates and current tools cannot do well.
Restore the Dependabot limits in `.github/dependabot.yml`.
Keep the scope to native files in, a build directory or tar stream out, and an error on loss.
Do not try to match the number of tools that Rulesync supports.

## Known gaps

- The Agent Plugins reader accepts only the 1.0.0 schemas.
- Lowering to Agent Plugins skips hook packages without a loss finding.

## Build from source

```bash
mise install
mise run check
cargo run -- transform --help
```

See the [command reference](docs/2026-04-11-man-page.md) for options.
The tracker uses [Beads](https://github.com/gastownhall/beads); all unfinished issues are deferred.
