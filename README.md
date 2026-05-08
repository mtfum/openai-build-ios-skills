# Build iOS Apps — Claude Code Plugin

> Redistribution of OpenAI's [build-ios-apps](https://github.com/openai/plugins/tree/main/plugins/build-ios-apps) Codex plugin, adapted for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

Provides 8 iOS / Swift / SwiftUI development skills as a Claude Code plugin.

## Installation

```bash
# 1. Add the marketplace
/plugin marketplace add mtfum/openai-build-ios-skills

# 2. Install the plugin
/plugin install build-ios-apps@openai-build-ios-skills
```

Or from the CLI:

```bash
claude plugin marketplace add mtfum/openai-build-ios-skills
claude plugin install build-ios-apps@openai-build-ios-skills
```

For local development:

```bash
claude --plugin-dir /path/to/openai-build-ios-skills
```

## Skills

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

## What It Covers

- Designing App Intents, app entities, and App Shortcuts for system surfaces
- Building and refactoring SwiftUI UI using current platform patterns
- Reviewing or adopting iOS 26+ Liquid Glass APIs
- Auditing SwiftUI performance and guiding profiling workflows
- Capturing symbolicated ETTrace simulator profiles for focused app flows
- Capturing and comparing iOS memgraphs to root-cause leaks
- Debugging iOS apps on simulators with XcodeBuildMCP-backed flows
- Restructuring large SwiftUI views toward smaller, more stable compositions

## Prerequisites

- **XcodeBuildMCP**: Used by `ios-debugger-agent`. Configured automatically via `.mcp.json`
- **ETTrace**: Used by `ios-ettrace-performance`. Install with `brew install emergetools/homebrew-tap/ettrace`
- **Apple leaks tool**: Used by `ios-memgraph-leaks`. Included with Xcode

## Plugin Structure

```
.claude-plugin/
  plugin.json             # Plugin manifest
  marketplace.json        # Marketplace listing
.mcp.json                 # XcodeBuildMCP server configuration
skills/
  ios-debugger-agent/     # Simulator build/run/debug workflow
    SKILL.md
  ios-app-intents/        # App Intents design and implementation
    SKILL.md
    references/           # Code templates, checklists, example patterns
  ios-ettrace-performance/  # ETTrace profiling workflow
    SKILL.md
    scripts/              # dSYM collection, flamegraph analysis
  ios-memgraph-leaks/     # Memory leak investigation
    SKILL.md
    scripts/              # Memgraph capture, leak summarization
  swiftui-liquid-glass/   # Liquid Glass API guidance
    SKILL.md
    references/           # API reference
  swiftui-performance-audit/  # Performance audit workflow
    SKILL.md
    references/           # Code smells, profiling guides, WWDC session notes
  swiftui-ui-patterns/    # SwiftUI component patterns
    SKILL.md
    references/           # 30+ component pattern references
  swiftui-view-refactor/  # View refactoring workflow
    SKILL.md
    references/           # MV pattern guide
```

## Credits

Original plugin by [OpenAI](https://github.com/openai/plugins) under MIT License.

## License

MIT
