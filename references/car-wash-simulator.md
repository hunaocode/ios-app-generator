# Car Wash Simulator Blueprint

## Product Direction

Build a small, satisfying, family-friendly iOS game where players clean dirty cars through tactile tools and short loops.

## MVP Loop

1. Pick an available car.
2. Inspect dirt coverage.
3. Spray foam.
4. Scrub dirt.
5. Rinse with water.
6. Dry the car.
7. Wax/polish for bonus shine.
8. Receive stars/coins.
9. Unlock the next vehicle, color, sticker, or tool.

## MVP Screens

- Launch / splash
- Home garage
- Vehicle select
- Game scene
- Result / reward
- Customization
- Settings
- Language/theme debug entry if useful during development

## Core Mechanics

- `Cleanliness`: 0-100.
- `DirtLayer`: tracks remaining dirt by zones or grid cells.
- `Tool`: foam, brush, rinse, dry, wax.
- `Vehicle`: id, name, silhouette/asset set, dirt difficulty, unlock cost.
- `Reward`: stars and coins based on cleanliness and optional time bonus.

## Controls

- Drag finger to apply current tool.
- Tool bar uses icon buttons and labels.
- Progress ring or bar shows cleaning percentage.
- Haptic taps on tool switch and completion thresholds.

## MVP Assets

Use generated or simple placeholder assets first:

- 3 vehicle silhouettes.
- Dirt overlay texture.
- Foam particles.
- Water spray particles.
- Sponge/brush icon.
- Garage background.
- Completion sparkle.

If high-quality bitmap art is needed, use the image-generation workflow separately and save assets into `Assets.xcassets`.

## Acceptance Criteria

- A new player can finish one wash without reading instructions longer than one short hint.
- Dirt visibly decreases under touch.
- Completion triggers result screen and reward.
- At least one vehicle unlock path exists.
- App runs offline.
- zh-Hans and en UI text exist from v1.
- No deletion, purchase, tracking, or data collection behavior is hidden.
