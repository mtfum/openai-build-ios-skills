---
description: "Best practices and example-driven guidance for building SwiftUI views and components including navigation, sheets, tabs, grids, lists, scroll views, and 30+ component patterns."
---

# SwiftUI UI Patterns

## Quick start

### Existing project
- Identify the feature or screen and the primary interaction model.
- Find a nearby example in the repo with `rg "TabView\("` or similar.
- Apply local conventions: prefer SwiftUI-native state, keep state local when possible, and use environment injection for shared dependencies.
- Choose the relevant component reference from `references/components-index.md` and follow its guidance.
- Build the view with small, focused subviews and SwiftUI-native data flow.

### New project scaffolding
- Start with `references/app-wiring.md` to wire TabView + NavigationStack + sheets.
- Add a minimal `AppTab` and `RouterPath` based on the provided skeletons.
- Choose the next component reference based on the UI you need first.
- Expand the route and sheet enums as new screens are added.

## General rules

- Use modern SwiftUI state (`@State`, `@Binding`, `@Observable`, `@Environment`) and avoid unnecessary view models.
- If the deployment target includes iOS 16 or earlier, fall back to `ObservableObject` with `@StateObject`/`@ObservedObject`.
- Prefer composition; keep views small and focused.
- Use async/await with `.task` and explicit loading/error states. For restart/cancellation/debouncing, read `references/async-state.md`.
- Keep shared app services in `@Environment`, but prefer explicit initializer injection for feature-local dependencies.
- Prefer the newest SwiftUI API that fits the deployment target.
- **Sheets**: Prefer `.sheet(item:)` over `.sheet(isPresented:)` when state represents a selected model.
- **Scroll-driven reveals**: Prefer deriving a normalized progress value from scroll offset.

## State ownership summary

| Scenario | Preferred pattern |
| --- | --- |
| Local UI state owned by one view | `@State` |
| Child mutates parent-owned value state | `@Binding` |
| Root-owned reference model on iOS 17+ | `@State` with an `@Observable` type |
| Child reads/mutates injected `@Observable` model | Pass explicitly as stored property |
| Shared app service or configuration | `@Environment(Type.self)` |
| Legacy reference model on iOS 16 and earlier | `@StateObject` at root, `@ObservedObject` when injected |

## Cross-cutting references

- `references/navigationstack.md`: navigation ownership, per-tab history, enum routing
- `references/sheets.md`: centralized modal presentation and enum-driven sheets
- `references/deeplinks.md`: URL handling and routing external links
- `references/app-wiring.md`: root dependency graph and app shell wiring
- `references/async-state.md`: `.task`, `.task(id:)`, cancellation, debouncing
- `references/previews.md`: `#Preview`, fixtures, mock environments
- `references/performance.md`: stable identity, observation scope, render-cost guardrails

## Anti-patterns

- Giant views that mix layout, business logic, networking, routing, and formatting in one file.
- Multiple boolean flags for mutually exclusive sheets, alerts, or navigation destinations.
- Live service calls directly inside `body`-driven code paths.
- Reaching for `AnyView` to work around type mismatches.
- Defaulting every shared dependency to `@EnvironmentObject` without a clear ownership reason.

## Workflow for a new SwiftUI view

1. Define the view's state, ownership location, and minimum OS assumptions.
2. Identify which dependencies belong in `@Environment` vs explicit initializer inputs.
3. Sketch the view hierarchy, routing model, and presentation points. **Build and verify no compiler errors before proceeding.**
4. Implement async loading with `.task` or `.task(id:)`, plus explicit loading and error states.
5. Add previews for the primary and secondary states.
6. Validate with a build: confirm no compiler errors, check that previews render, verify state propagation.

## Component references

Use `references/components-index.md` as the entry point. Each component reference includes intent, minimal usage pattern, pitfalls, and performance notes.
