# Build iOS Apps — Claude Code Plugin

This project provides iOS and Swift development workflows as a Claude Code plugin, adapted from [openai/plugins/build-ios-apps](https://github.com/openai/plugins/tree/main/plugins/build-ios-apps) (MIT License).

## Available Skills

| Skill | Description |
| --- | --- |
| `ios-debugger-agent` | Build, run, and debug iOS apps on a booted simulator via XcodeBuildMCP |
| `ios-app-intents` | Design and implement App Intents, AppEntity, AppEnum, and App Shortcuts |
| `ios-ettrace-performance` | Capture symbolicated ETTrace performance profiles from iOS simulator apps |
| `ios-memgraph-leaks` | Capture, inspect, and root-cause iOS memory leaks using memgraphs |
| `swiftui-liquid-glass` | Implement or review iOS 26+ Liquid Glass APIs |
| `swiftui-performance-audit` | Code-first and profiling-guided audit of SwiftUI runtime performance |
| `swiftui-ui-patterns` | Best practices and patterns for building SwiftUI views and components |
| `swiftui-view-refactor` | Refactor large SwiftUI views with opinionated MV-first defaults |

## Project Structure

- `.claude-plugin/` — Plugin manifest and marketplace listing
- `skills/` — Skill definitions (SKILL.md), references, and scripts organized per skill
- `.mcp.json` — XcodeBuildMCP server configuration for simulator workflows

## Usage Notes

- The `ios-debugger-agent` skill requires XcodeBuildMCP. The `.mcp.json` in this project configures it automatically.
- Scripts in `ios-ettrace-performance` and `ios-memgraph-leaks` are located under each skill's `scripts/` directory.
- Reference files are read on demand by each skill. They are not loaded into context automatically.
