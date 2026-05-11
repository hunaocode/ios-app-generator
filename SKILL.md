---
name: ios-app-generator
description: "End-to-end AI workflow for generating native iOS apps from an idea. Use when the user asks Codex to create an iOS app, iOS game, SwiftUI app, SpriteKit game, App Store-ready MVP, PRD, UI spec, implementation plan, localized copy, ASO metadata, screenshots copy, update logs, or an AI app-generation workflow. Supports Step 1 PRD, Step 2 UI direction, Step 3 Swift/SwiftUI/SpriteKit code generation, Step 4 App Store copy, and a placeholder for Step 5 automated release."
---

# iOS App Generator

## Default Workflow

Use this skill to convert an app idea into a production-minded iOS MVP package. If the user provides only a concept, make conservative defaults and continue; ask questions only when a missing answer would change the app category, monetization, or core mechanic.

Run the workflow in order unless the user asks for a specific step:

1. **PRD**: Generate or update `docs/PRODUCT_REQUIREMENTS.md`. Read `references/prd-workflow.md`.
2. **UI**: Produce a concrete UI direction, screen list, interaction model, and visual system. Use Figma tools if the user provides a Figma target; otherwise write a buildable SwiftUI/SpriteKit UI spec.
3. **Code**: Implement a native iOS project. Read `references/ios-implementation.md` and `references/localization-theme.md`.
4. **App Store Assets**: Generate app description, ASO keywords, screenshot captions, promotional text, release notes, and privacy notes. Read `references/app-store-copy.md`.
5. **Release Automation Placeholder**: Create a TODO release checklist only. Read `references/release-placeholder.md`.

## Product Research Rules

For PRD or market-positioning work, browse current App Store / Google Play / official product pages when the user asks for "current", "popular", "App Store style", or a specific category. Extract patterns, do not clone exact wording, art, branding, levels, or monetization flows.

For a car wash simulator iOS game, treat the default product direction as:

- Casual simulator / satisfying cleanup game.
- Core loop: choose car -> apply foam -> scrub dirt -> rinse -> dry -> wax/polish -> customize -> earn stars/coins -> unlock next vehicle/tool.
- Build with SwiftUI shell plus SpriteKit game scene unless the user explicitly wants another approach.
- Prioritize tactile interaction, visible progress, particles, sound/haptics, and short sessions over complex economy.

Read `references/car-wash-simulator.md` when the app idea is a washing, cleaning, repair, makeover, ASMR, or simulator game.

## Native iOS Defaults

- Prefer SwiftUI for app shell, screens, settings, onboarding, store/upgrade flows, and dashboards.
- Prefer SpriteKit for 2D game interaction, collision, particles, masks, and game loop.
- Use local-only persistence first: `UserDefaults` for small preferences, JSON files for user progress, or SwiftData only when relational persistence is materially useful.
- Minimum deployment target: iOS 17 unless the user explicitly requires older support or newer APIs.
- No server, login, analytics, ads, or IAP unless explicitly requested in PRD.
- Keep App Store-compliance, privacy, and child-safety implications visible for game/kids categories.

## Reference Project Style

When the user asks to follow the local AI-generated iOS style, use the patterns observed in:

`/Users/kl/Desktop/kunlunLibray/flutter/懒人不懒`

Important style constraints:

- Keep a PRD under `docs/PRODUCT_REQUIREMENTS.md` and update it when behavior changes.
- Use SwiftUI app structure with `App`, `Models`, `Stores`, `Services`, `ViewModels`, `Views`, and `Shared` folders.
- Use `ThemeStore`, `AppTheme`, and `ThemePalette` style environment-driven themes.
- Use `LanguageStore`, `Localizable.xcstrings`, `String(localized:defaultValue:)`, and explicit localization keys for all user-visible strings.
- Provide zh-Hans and en text from the first version.
- Run localization checks or document equivalent manual checks after UI text changes.

## Output Contract

For a full app-generation request, deliver:

- `docs/PRODUCT_REQUIREMENTS.md`
- `docs/UI_SPEC.md`
- `docs/APP_STORE_METADATA.md`
- `docs/RELEASE_TODO.md`
- Working iOS source code or a concrete implementation patch
- Verification commands and results

For code work, do not stop after documents. Implement the MVP if the repository is available and the request is executable.
