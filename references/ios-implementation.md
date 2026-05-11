# iOS Implementation Guidelines

## Project Shape

Use native iOS with Swift and SwiftUI. For 2D simulator games, combine SwiftUI with SpriteKit:

- `App/`: app entry, router, root shell.
- `Models/`: pure models and enums.
- `Stores/`: `ObservableObject` state and persistence.
- `Services/`: audio, haptics, persistence, notifications, purchases if needed.
- `ViewModels/`: screen-specific presentation state.
- `Views/`: SwiftUI screens and components.
- `Game/`: SpriteKit scenes, nodes, tools, game mechanics.
- `Shared/`: theme, localization helpers, constants.
- `Resources/`: assets, sounds, particles, config.
- `docs/`: PRD, UI spec, metadata, release checklist.

## Architecture

- Keep game mechanics testable outside UI where practical.
- Keep SpriteKit scene responsible for touch handling, particles, masks, and node updates.
- Keep SwiftUI responsible for menus, HUD, settings, navigation, modals, and localization.
- Use `@StateObject` for owned stores and inject them via `.environmentObject`.
- Keep persistence separate from views.
- Avoid global mutable state except stable service singletons for haptics/audio when simple.

## Game Implementation Defaults

For a car wash / cleaning simulator:

- Use `SpriteView` to host `CarWashScene`.
- Represent dirt as overlay nodes or masks with progress values.
- Convert touch paths into cleaning strokes and decrement dirt coverage locally.
- Add foam/water particles as short-lived SpriteKit emitters.
- Use tool enum: foam, brush, rinse, dry, wax.
- Progress should be visible and deterministic.
- Gate completion by total cleanliness percentage, not a hidden timer.
- Add haptics for tool switch, full clean, unlock, and high-rating finish.

## Build and Verification

After implementation:

- Run Swift format if the project uses it.
- Run `xcodebuild -project <Project>.xcodeproj -scheme <Scheme> -destination 'platform=iOS Simulator,name=iPhone 16' build` when available.
- If a simulator destination is unavailable, run `xcodebuild -showdestinations` and choose an installed iPhone simulator.
- For localization, run existing i18n scripts if present; otherwise inspect `Localizable.xcstrings` and hard-coded user-visible strings.
- For games, test at least one happy path manually or with a lightweight state test: start level, select tool, clean, finish, unlock.

## App Store Safety

- Do not include private APIs.
- Avoid collecting personal data by default.
- Do not add ads, tracking, IAP, Game Center, or analytics without explicit PRD scope.
- For children/family-friendly positioning, avoid dark patterns and aggressive monetization.
