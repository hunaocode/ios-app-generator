# Localization and Theme Guidelines

## Localization

Default languages:

- `zh-Hans`
- `en`

Rules:

- Put user-visible strings in `Localizable.xcstrings`.
- Use explicit keys with `String(localized: "key", defaultValue: "...")`.
- Do not rely on SwiftUI's automatic literal collection for new screens.
- Localize buttons, titles, empty states, alerts, tutorial copy, HUD labels, reward text, settings, notifications, widgets, and App Store copy drafts.
- Keep persisted enum raw values stable and language-neutral; expose localized display names through computed properties.

Recommended key style:

- `home.title`
- `game.tool.foam`
- `game.result.perfect`
- `settings.language.title`
- `theme.ocean.name`

## Theme System

Follow the LazyButNot style:

- Define `ThemePalette` with accent, secondary accent, screen background, card background, primary/secondary/subtle text, chip fill/text, border, and shadow.
- Define `AppTheme: String, CaseIterable, Codable, Identifiable`.
- Define `ThemeStore: ObservableObject` and persist the selected theme with `UserDefaults`.
- Inject `ThemeStore` into SwiftUI environment.
- Use theme palette in screens rather than scattered hard-coded colors.

For a car wash simulator:

- Provide at least two themes in MVP:
  - `bubbleBlue`: clean water, foam, fresh garage.
  - `sunsetGarage`: warm car-care studio.
- Keep game scene colors aligned with the selected theme when feasible.
- Avoid monochrome palettes; combine water blues, foam white, rubber/metal neutrals, and reward accents.

## UI Text Quality

- Chinese text should be concise and game-like, not enterprise-style.
- English text should be short enough for compact iPhone UI.
- Do not place long instructions in the primary game screen.
- Tutorial copy should be step-based and skippable.
