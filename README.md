# zachshallbetter/tap

**Install Creative MCP servers on macOS with Homebrew.** This tap distributes formulae for connecting AI assistants to Adobe applications and Blender.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Created and maintained by [Zach Shallbetter](https://zachshallbetter.com/) ·
[creativemcp.com](https://creativemcp.com) · [Docs](https://creativemcp.com/docs/) ·
[Series repo and catalogue](https://github.com/zachshallbetter/creative-mcp)

## Status

Homebrew installs the pinned source by default. The Creative MCP and Blender MCP formulae also support
`--HEAD` to build from `main`. Adobe MCP installs from npm.

| Formula | Pinned version | Source |
| --- | --- | --- |
| [`creative-mcp`](Formula/creative-mcp.rb) | `cli-v0.2.3` | [creative-mcp](https://github.com/zachshallbetter/creative-mcp) tag archive |
| [`adobe-mcp`](Formula/adobe-mcp.rb) | `0.3.0` | [`adobe-mcp-suite`](https://www.npmjs.com/package/adobe-mcp-suite) on npm |
| [`blender-mcp`](Formula/blender-mcp.rb) | `v0.5.2` | [blender-mcp-rs](https://github.com/zachshallbetter/blender-mcp-rs) tag archive |

These are 0.x tools; expect changes between versions.

## Install

```sh
brew tap zachshallbetter/tap
brew trust zachshallbetter/tap   # Homebrew 7+ asks you to trust third-party taps

# Everything that matches your apps: detects them, then installs, registers and verifies
brew install zachshallbetter/tap/creative-mcp
creative-mcp setup

# Or pick tools yourself:
# Adobe InDesign, Illustrator, Photoshop, Premiere Pro, After Effects
brew install zachshallbetter/tap/adobe-mcp

# Blender
brew install zachshallbetter/tap/blender-mcp
```

## What each formula installs

### `creative-mcp`

The series installer ([source](https://github.com/zachshallbetter/creative-mcp/tree/main/cli)). `creative-mcp setup` detects your creative apps and MCP clients, shows the plan, installs the matching formulae below, registers their servers with your clients and checks each answers MCP `initialize`. It only registers what is missing, so it is safe to run again. For everyday use: `creative-mcp doctor` (servers, running apps and client registrations, with a fix for each problem), `creative-mcp update`, `creative-mcp add <tool>` and `creative-mcp remove <tool>`. Every command takes `--dry-run`.

### `adobe-mcp`

Installs the [`adobe-mcp-suite`](https://www.npmjs.com/package/adobe-mcp-suite) npm package
(source: [zachshallbetter/adobe-mcp](https://github.com/zachshallbetter/adobe-mcp)) on Homebrew's
Node, and links these stdio MCP servers into `$(brew --prefix)/bin`:

| Command | Purpose |
| --- | --- |
| `adobe-mcp-suite` | Coordinator for cross-app workflows (e.g. place Illustrator artwork in InDesign) |
| `adobe-mcp-indesign` | Adobe InDesign server |
| `adobe-mcp-indesign-uxp-bridge` | HTTP + WebSocket bridge to the InDesign UXP plugin (ports 3000/3001) |
| `adobe-mcp-illustrator` | Adobe Illustrator server |
| `adobe-mcp-photoshop` | Adobe Photoshop server |
| `adobe-mcp-premiere` | Adobe Premiere Pro server |
| `adobe-mcp-aftereffects` | Adobe After Effects server |

The matching Adobe application must be installed and running when a tool is called.

### `blender-mcp`

Builds the `blender-mcp` CLI from [zachshallbetter/blender-mcp-rs](https://github.com/zachshallbetter/blender-mcp-rs)
with Cargo. It needs Blender 4.0 or newer plus its companion add-on, which the CLI installs:

```sh
blender-mcp addon install   # install and turn on the add-on for every Blender version (quit Blender first)
blender-mcp addon status    # check which Blender versions have it
```

Nothing to enable by hand: the add-on starts with Blender and listens on 127.0.0.1:9876.

## Register with an MCP client

Claude Code:

```sh
claude mcp add --scope user adobe-suite -- adobe-mcp-suite
claude mcp add --scope user indesign    -- adobe-mcp-indesign
blender-mcp client add claude-code      # also: cursor, codex, gemini, antigravity
```

Any client that takes a JSON config (Claude Desktop, Cursor, ...):

```json
{
  "mcpServers": {
    "adobe-suite": { "command": "/opt/homebrew/bin/adobe-mcp-suite" },
    "blender": { "command": "/opt/homebrew/bin/blender-mcp", "args": ["serve"] }
  }
}
```

Use the full path from `brew --prefix` (`/opt/homebrew` on Apple silicon, `/usr/local` on Intel)
because GUI apps often do not inherit your shell's `PATH`. `blender-mcp client generate-config <client>`
prints a ready-made snippet.

## Update

```sh
creative-mcp update     # brew update, upgrade every installed tool and creative-mcp, refresh registrations
```

Or by hand:

```sh
brew update
brew upgrade zachshallbetter/tap/adobe-mcp
brew upgrade zachshallbetter/tap/blender-mcp   # add --HEAD at install time to track main instead
```

## Uninstall

```sh
creative-mcp remove adobe blender   # removes their servers from every MCP client, then uninstalls them
```

Or by hand:

```sh
blender-mcp addon status                 # note add-on paths if you want to remove them too
brew uninstall adobe-mcp blender-mcp
brew untap zachshallbetter/tap
```

Uninstalling by hand does not remove the Blender add-on or the entries in your MCP client configs; `creative-mcp remove` takes care of the client entries.

## Licenses

`creative-mcp`: MIT. `adobe-mcp`: MIT. `blender-mcp`: MIT OR Apache-2.0.

The tap's own formulas are MIT (see [LICENSE](LICENSE)).

## Author

Creative MCP, Adobe MCP and Blender MCP are created by [Zach Shallbetter](https://zachshallbetter.com/)
([GitHub](https://github.com/zachshallbetter) · [LinkedIn](https://linkedin.com/in/zachshallbetter)).
Learn more at [creativemcp.com/about](https://creativemcp.com/about.html).
