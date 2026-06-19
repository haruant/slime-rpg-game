# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

**スライム退治RPG** (Slime Extermination RPG) — a browser-based click-to-fight RPG written in Japanese. The player battles slime enemies across 7 stages, collecting loot, equipping gear, and spending keys to advance.

No build step, no npm dependencies, no test framework, no linter. All source is vanilla HTML5/CSS3/ES6+ modules.

## Running the Game

Because `script.js` uses `type="module"`, the game **must be served over HTTP** (browsers block ES module imports on `file://`). Any static server works:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Architecture

### Module Structure

`index.html` loads `script.js` as the sole ES module entry point. All other files are imported by `script.js`.

```
script.js          ← game controller / UI / combat loop
  ├── items.js     ← item data + Inventory class
  ├── stages.js    ← stage data + stage state
  ├── effects.js   ← CSS-class effects + particle system
  └── save.js      ← localStorage persistence
```

### State Model

There is no central state object. State is spread across:

- **`player`** (object in `script.js`): level, hp, maxHp, attack, exp, nextExp, isAttacking
- **`currentEnemy`** (module-level in `script.js`): the active `Enemy` instance
- **`playerInventory`** (singleton exported from `items.js`): holds arrays of items and equipped slots
- **`stages` array** (in `stages.js`): `Stage` instances whose `.completed` flag is mutated in place
- **`currentStageId` / `previousStageId`** (module-level in `stages.js`): control current/fallback stage

### Combat Flow

1. `spawnEnemy()` → calls `generateEnemyForStage()` (random from stage's enemy list) → creates `Enemy` via `enemyTypes[type].constructor(stage.level)`
2. Player attacks via `player.swingSword()` — damage = `player.attack + equippedWeapon.attack ± random(6) - 3`; crit multiplies by 1.5
3. Enemy counter-attacks via `enemyAttack()` with a 1-second delay after player hits
4. On enemy death: `handleEnemyDefeat()` → `player.gainExp()` → `handleItemDrop()` → `setTimeout(spawnEnemy, 1500)`
5. On player death: `handlePlayerDefeat()` → show game-over modal; restart calls `returnToPreviousStage()` and restores full HP

### Item & Inventory System (`items.js`)

Class hierarchy: `Item` → `Weapon` / `Shield` / `Armor` / `Consumable` / `Valuable`

- `Valuable` with `isKey = true` and a numeric `value` (1/2/3 = copper/silver/gold) is used as stage keys
- `Inventory.addItem(item)` routes by `instanceof` checks into separate arrays (`weapons`, `shields`, `armors`, `consumables`, `valuables`, `keys`)
- `calculateDrops(enemyLevel)` determines if/what drops: base 60% drop chance (+2% per enemy level, max 95%), rarity scales with enemy level, type split: 35% weapon, 30% shield/armor, 30% consumable/valuable, 5% key (level ≥ 10 only)
- The **player starts with `weapons[0]` (木の剣, wooden sword)** equipped by default

### Stage Progression (`stages.js`)

7 hardcoded stages in a linear chain via `nextStageId`. Each stage specifies:
- `enemies[]`: pool of enemy type keys to randomly draw from
- `requiredKeyLevel`: 0 = free, 1/2/3 = copper/silver/gold key consumed on entry
- `level`: used as the multiplier for enemy stats

Advancing (`advanceToNextStage(inventory)`) consumes the required key, marks current stage `.completed = true`, and updates `currentStageId`. Death reverts to `previousStageId`.

### Save System (`save.js`)

Saves to `localStorage` under key `'slimeRpgSaveData'`. Items are serialized as **ID strings only**, not full objects. On load, IDs are resolved back to object references by searching the static item arrays in `items.js`. This means item definitions must stay stable across saves.

### Effects System (`effects.js`)

Two mechanisms:
1. **`Effect`**: toggles a CSS class on a DOM element for a fixed duration (e.g., `shake`, `flash`)
2. **Particle system** in `EffectManager`: creates `<div class="particle">` elements, animates them with `requestAnimationFrame`, and removes them when opacity reaches 0

Particles are positioned using absolute viewport coordinates (`getBoundingClientRect()`).

## Key Conventions

- **All UI text is Japanese**. New UI strings should also be in Japanese.
- **Enemy stats scale linearly** with `stage.level`: `hp = base + level * multiplier`. When adding enemies, follow this pattern.
- **Item IDs are stable identifiers** (`w1`–`w20`, `s1`–`s15`, `a1`–`a20`, `c1`–`c8`, `v1`–`v4`, `k1`–`k3`). Never reuse or renumber them — existing saves embed these IDs.
- **Rarity is 1–5** (コモン / アンコモン / レア / エピック / レジェンダリー). Item image paths follow `images/items/<type>_<number>.svg`.
- The inventory UI renders items using `getGrouped*()` methods which aggregate duplicate item objects by ID; quantities are tracked by array length, not a count field.
- `script.js` has a local `getStage()` call (line ~696–741) that shadows the import — note `getStage` is imported from `stages.js` but also referenced locally in `updateNextStageInfo`. Ensure both are in sync when refactoring.
