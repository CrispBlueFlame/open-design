# OSRS GUI Recreation Specification
### Everything except the playing screen

**Purpose.** A complete, data-driven specification for rebuilding the Old-School
RuneScape interface chrome — minimap, tab bar, every side panel, the chat box,
context menus, tooltips, cursor, fonts, colors, borders, and all interaction
states. The 3D game viewport is explicitly **out of scope**; only its boundary
is defined so the surrounding GUI can be anchored to it.

**Convention.** All measurements are expressed twice: as a **fraction/ratio**
of the client (the source of truth, so the UI scales correctly) and as a
**reference pixel value at 1×** (the canonical 765×503 fixed-mode client).
Ratios are what you implement against; pixel values are only for sanity checks.

---

## 0. Scaling model

- Reference resolution **1× = 765 × 503** (classic fixed-mode client).
- The GUI is **not** stretched. It is scaled by an integer factor (1×, 2×, 3×)
  using nearest-neighbour / `image-rendering: pixelated` so the pixel-art
  edges stay hard.
- Logical layout is computed at 1×, then the whole canvas is multiplied.
- Nothing inside the GUI is resized independently in X and Y.

---

## 1. Global layout & section ratios

```
┌────────────────────────────────────────┬───────────────┐
│                                        │               │
│          PLAYING SCREEN                │    MINIMAP    │
│          (out of scope)                │               │
│                                        ├───┬───────────┤
│                                        │tab│  ACTIVE   │
│                                        │col│  INTERFACE│
│                                        │   │           │
├────────────────────────────────────────┼───┤           │
│                                        │   │           │
│                  CHAT                  │   │           │
│                                        │   │           │
└────────────────────────────────────────┴───┴───────────┘
```

### 1.1 Horizontal split (width)

| Section | Fraction of client width | 1× px |
|---|---|---|
| Left region (game + chat) | 512 / 765 = **0.669** | 512 |
| Divider (carved edge) | 4 / 765 = **0.005** | 4 |
| **Right HUD** | 249 / 765 = **0.325** | 249 |

- The right HUD is a **fixed-width vertical column**: its width is
  `0.325 × ClientWidth` and never changes regardless of content.
- The left region takes the remainder (`0.669`). Its internal split (game vs
  chat) is defined in §1.3.

### 1.2 Right HUD vertical split (height)

The right HUD (249 wide × 503 tall) is split top-to-bottom into three bands:

| Section | Fraction of HUD height | 1× px | Note |
|---|---|---|---|
| Minimap | 165 / 503 = **0.328** | 165 | ≈ 1/3 |
| Tab + interface region | 338 / 503 = **0.672** | 338 | ≈ 2/3 |

The **tab + interface region** (the lower 2/3) is itself split horizontally:

| Sub-section | Fraction of HUD width | 1× px |
|---|---|---|
| Tab icon column | 33 / 249 = **0.133** | 33 |
| Active interface panel | 216 / 249 = **0.867** | 216 |

So the tab icons are a **vertical column on the left edge** of the HUD,
running from just under the minimap down to the bottom of the client; the
selected interface fills everything to the right of that column.

### 1.3 Left region vertical split (height)

| Section | Fraction of client height | 1× px | Note |
|---|---|---|---|
| Game viewport | 334 / 503 = **0.664** | 334 | boundary only, out of scope |
| Divider | 4 / 503 = **0.008** | 4 | |
| Chat box | 165 / 503 = **0.328** | 165 | permanent, never hidden |

**Key relationships to keep invariant when scaling:**

- `RightHUD.width ≈ ClientWidth / 3`  (actually 0.325, not exactly 1/3)
- `Minimap.height ≈ RightHUD.height / 3` (0.328)
- `Chat.height ≈ ClientHeight / 3` (0.328) — chat and minimap are the **same
  height**, which is a defining visual cue of the fixed-mode layout.
- `TabColumn.width ≈ RightHUD.width / 7.5` (0.133)

---

## 2. Frame & chrome (the carved border system)

Every panel is a physical-looking carved stone/metal assembly, **not** a flat
rectangle. A panel is rendered as concentric layers, outermost first:

1. **Dark outline** — 1 px near-black `#15120E`, the outer silhouette.
2. **Olive/gold trim band** — 2 px olive `#454D11` (highlight face `#4B5314`,
   shadow face `#3A4010`). This is the signature OSRS trim that frames the
   minimap, chat, and every panel edge.
3. **Bevel** — a 1 px light edge on the **top + left** (`#4C4439`) and a 1 px
   dark edge on the **bottom + right** (`#2E2922`). Light-upper-left /
   dark-lower-right is the universal OSRS lighting convention.
4. **Stone body** — the panel fill, `#494034` base with a subtle top-to-bottom
   darkening (`#564D42` → `#463D32`).
5. **Recessed well** — where content sits (inventory grid, map disc), a darker
   inset `#3B342C` with an inner top/left dark edge and bottom/right light edge
   (the bevel is inverted for insets).

**Rule:** light always comes from top-left. Raised = light top/left, dark
bottom/right. Recessed = dark top/left, light bottom/right. Every panel, button,
slot, and scrollbar obeys this.

---

## 3. Right HUD

### 3.1 Minimap

A circular radar in the top-right corner. Occupies `249 × 165` (full HUD width
× 1/3 HUD height).

**Structure (outer → inner):**

1. **Ornate stone ring** — a thick, deliberately irregular (not geometrically
   perfect) stone circle, ~150 px outer diameter, centred in the 249×165 area.
   Uses the olive trim + bevel treatment of §2, so the ring reads as carved.
2. **Recessed circular well** — inside the ring, a near-black disc
   (`#191512`) onto which the map is clipped (circular clip, not rectangular).
3. **Compass** — a small circular compass integrated into the ring at the
   12-o'clock position, ~40 px diameter. A cardinal-direction tick mark points
   north and **rotates relative to the player's facing**. Four direction ticks
   (N/E/S/W) sit just outside the map disc.
4. **Map content** — flat, high-contrast top-down tiles inside the disc:
   green = land/grass, grey = stone/road, blue = water, light = structure.
   *(In the Errata client this region is an abstract node graph, not terrain —
   see the project's own map rule.)*
5. **Player indicator** — a small directional marker at the disc centre,
   indicating position + facing. Always centred when the player is the map
   origin.
6. **Markers** — small coloured dots for POIs: red = hostile, yellow =
   interactable/NPC/object, blue = friendly. Rendered over the map, clipped to
   the disc.

**Interaction:** left-click = walk-to / marker action; right-click = context
menu (§7); hover = cursor changes to a walk/use state (§9).

**Ratios (internal):**
- Ring outer diameter ≈ `0.60 × MinimapWidth` (≈150 / 249).
- Map disc diameter ≈ `0.48 × MinimapWidth` (≈120).
- Compass diameter ≈ `0.24 × ring diameter` (≈40).
- The ring is vertically centred; the compass hangs slightly into the disc.

### 3.2 Tab bar (icon column)

A vertical column `33 × 338` (1/7.5 of HUD width × the full tab+interface
height), directly below the minimap, flush against the HUD's left edge.

- Each tab is a **square icon button**, `~30 × 30 px` (≈ slot size, see §4.1),
  stacked vertically with a 1 px seam between them.
- Icons are **pixel-art**, drawn with `currentColor` monoline strokes — never
  emoji, never modern icon fonts.
- Tabs in order (classic fixed mode):

  1. Combat styles (crossed swords)
  2. Skills (bar-graph)
  3. Quest (scroll)
  4. Inventory (sack)
  5. Equipment (armour)
  6. Prayer (sun/star)
  7. Magic (open book)
  8. Friends (two faces)
  9. Ignore (crossed faces)
  10. Account/settings (wrench)
  11. Emotes (face)
  12. Music (note)
  13. Logout (door)

  *(For the Errata client the tabs are I / E / C / S / J — inventory,
  equipment, character, spells, journal — but the geometry and states below
  are identical.)*

**States (per tab):**

| State | Visual |
|---|---|
| Unselected | dark stone fill, light top/left + dark bottom/right bevel |
| Hover | bevel lightens 1 step; icon brightens |
| Selected | raised/lightened stone (`#8A7D63` → `#73675A`), inner top highlight, icon in full color; distinct from all unselected |
| Pressed | bevel inverts (recessed) for the frame of the click |
| Disabled | flat, dimmed 40%, no hover response |

Exactly **one** tab is Selected at a time. Selecting a tab swaps the active
interface panel (§3.3); the tab bar itself never changes size.

### 3.3 Active interface (shared shell)

The panel region to the right of the tab column: `216 × 338`.

- A shared carved-stone shell (border + bevel per §2) that every interface
  reuses. Only the **content** inside changes.
- A small panel **title** sits at the top in tiny yellow/orange pixel caps
  (e.g. `INVENTORY`, `SKILLS`).
- Content area is dense, minimal padding (`~6–8 px`), scrolls vertically when
  the panel content exceeds the area (custom pixel scrollbar, §5.1).

---

## 4. Interface panels

### 4.1 Inventory — **5 × 8 = 40 slots**

The inventory is a grid of item slots inside the active-interface shell.

**Grid geometry (the ratio you asked for):**

Let `S` = slot size (square), `G` = gap between slots. Define `G = S / 8`.

- `GridWidth  = 5·S + 4·G = 5.5·S`
- `GridHeight = 8·S + 7·G = 8.875·S`

The **grid aspect ratio is 5.5 : 8.875 ≈ 0.62 (w:h)** — i.e. the grid is
noticeably taller than it is wide, because it is 5 slots across and 8 down.

- Slots are **square** (`Sx = Sy = S`); the 5:8 ratio lives in the *count* of
  slots, not in stretched cells.
- Slot and gap scale together: any multiple of `S` scales the whole grid
  uniformly. Never scale columns and rows independently.

**Solving S at 1×.** The interface content width is `216` minus shell border
(`~6 px` each side) minus inner margin (`~10 px` each side) ≈ `184` px usable:

```
5.5·S = 184  →  S ≈ 33 px,  G = S/8 ≈ 4 px
GridWidth  = 5×33 + 4×4 = 181 px
GridHeight = 8×33 + 7×4 = 292 px   (fits the ~338 px panel with margins)
```

**Slot anatomy:**

```
┌────────────────┐
│ qty  (top-left)│
│      ITEM      │
│      icon      │
│      centred   │
└────────────────┘
```

- **Item icon** is centred, pixel-art, transparent background, with its own
  shadow/highlight. Icon occupies ~`0.8 × S`.
- **Quantity / stack text** anchors to the slot's bottom-right, in small
  yellow pixel text (`#FFFF00`-family); white/cyan variants for special states.
- **Empty slots** are the plain recessed dark well — **no visible box** drawn
  around individual empty slots (authentic OSRS only hints at the grid via the
  subtle seams between wells).
- Rarity/effect states (Errata extension): a thin 1 px slot border can be
  tinted (grey/green/blue/purple/orange) and the icon can carry an engine-driven
  glow (fire/cold/protect) or an anomaly fringe. This is the **only** place
  colored borders/glows appear.

**Interaction:** left-click = primary action; right-click = context menu with
the item's actions (e.g. `Use`, `Examine`); hover = tooltip with the first
action (§8).

### 4.2 Equipment (paper doll + bonuses)

Two zones side by side inside the interface shell:

- **Left — paper doll:** a central character model silhouette (or model
  viewer), surrounded by **equipment slots** positioned at the body locations:

  ```
           [head]
      [cape]  [neck]
  [main][body][off-hand]
        [legs]
      [hands]
        [feet]
  [ring] [ammo]
  ```

  Each slot is a small square (`≈ 0.5 × S`), showing a **pixel silhouette of
  the slot type** (helmet outline for head, sword for main-hand, etc.) when
  empty, replaced by the equipped item sprite when filled.

- **Right — stats:** dense columns of tiny yellow/orange numbers:

  | Group | Rows |
  |---|---|
  | Attack bonuses | Stab · Slash · Crush · Magic · Ranged |
  | Defence bonuses | Stab · Slash · Crush · Magic · Ranged |
  | Other bonuses | Strength · Prayer |

  Numbers are small pixel text; group headers are tiny uppercase labels. The
  layout is deliberately dense — no whitespace between rows.

**Ratios:** paper doll ≈ `0.62` of panel width, stats ≈ `0.38`. Stat rows are
`~14 px` tall, numbers right-aligned in a fixed-width column.

### 4.3 Skills

A dense **icon + level** grid. Each entry = a pixel skill icon with a small
numeric level beside/below it (e.g. `[icon] 1`). Compact, no cards.

- Grid ≈ 2–3 columns of skill rows, or a 3×N icon matrix depending on the era.
- Hover tooltip shows: skill name, current level, experience, XP to next level.
- Levels render in a small off-white pixel numeral; the icon is the dominant
  visual element.

### 4.4 Combat

Dynamic — generated from the equipped weapon's combat definition. Contains:

- Attack-style selector (icons: accurate/aggressive/defensive/controlled).
- Weapon attack options (varies by weapon).
- Auto-retaliate toggle.
- Special-attack control (if the weapon has one) with a charge/percentage bar.

**Not** a static screen — it is rendered from data (§15). The aesthetic stays
icon-grid + tiny text, consistent with the other panels.

### 4.5 Prayer

An **icon matrix** of prayers, each with:

| State | Visual |
|---|---|
| Inactive | dark icon |
| Hover | icon lightens + tooltip |
| Active | bright/glowing icon (clearly distinct from inactive) |
| Unavailable | dimmed, greyed-out |

Left-click toggles a prayer. Prayer points are shown in the HUD stat area.
Drains on active prayers are engine-side.

### 4.6 Magic

A **spell grid** (icon matrix) with availability gating:

- Available: normal icon.
- Unavailable (level/rune requirement unmet): muted/darkened.
- Hover tooltip: spell name, level requirement, rune costs.
- Left-click casts; right-click shows context options.

### 4.7 Quest

Text-oriented (unlike the icon grids). Contains:

- A scrollable list of quest names, colour-coded by state: **completed
  (green), started (yellow), available (white), unavailable (grey), locked
  (red)**.
- Selecting a quest opens its details (objectives, requirements, rewards) as
  prose on parchment.

### 4.8 Social (Friends / Ignore / Clan)

Compact text rows, not cards:

- Player name, online/offline state (green/red dot or coloured name), world,
  status line.
- Related: private-message and clan/community sub-lists.
- Row height `~18 px`; names in small pixel text.

### 4.9 Settings / Account, Emotes, Music, Logout

- **Settings/Account:** wrench icon panel; toggle rows for game settings,
  each a small stateful control (on/off) with tiny text.
- **Emotes:** grid of emote icons; click to play an animation in the game
  viewport (engine-side).
- **Music:** track list with a play state and volume; rows with the current
  track highlighted.
- **Logout:** a confirmation panel (not a modal) with a `Logout` button and a
  `Cancel` return.

---

## 5. Chat interface

The bottom permanent region: `519 × 165` (spans the left region + divider, but
not under the tab column — it runs the full client width except the tab column
in the classic layout; see the ASCII in §1 for the exact boundary).

### 5.1 Message area

- **Parchment background** `#BBAA92` (main) with the darker `#B9A581` for the
  text band; a subtle weathered/dirty tone rather than a flat fill.
- A 2 px dark-brown border + bevel per §2.
- **Custom scrollbar** on the right edge: narrow track + a carved stone thumb
  with the OSRS bevel, plus up/down arrow buttons at the ends. It must look
  like the interface, not a browser scrollbar.
- Text is rendered directly on the parchment, small pixel font.

**Text colours by message type:**

| Type | Colour |
|---|---|
| Normal player chat | off-white `#E8DECA` |
| Private message | cyan/blue |
| Game/system message | pale yellow |
| NPC dialogue | pale yellow |
| Skill/advancement | green |
| Damage / combat | red |
| Item/action | muted brown/grey |

### 5.2 Chat tabs & channel filters

Along the bottom of the chat box, a row of compact tabs:

`All · Game · Public · Private · Clan · Trade · Report`

Each tab is a small carved button with a **stateful label**:

| Control | States |
|---|---|
| Public | `On` (green) · `Friends` (yellow) · `Off` (red) |
| Private | `On` · `Friends` · `Off` |
| Trade | `On` · `Friends` · `Off` |

The state text is colour-coded and changes when the player left-clicks the
tab (cycling through states) — right-click opens the full channel options.
`All`/`Game` are plain on/off.

---

## 6. Bottom-right utility icons

A small cluster of pixel-art buttons embedded in the bottom-right corner of
the frame (outside the chat box): report/emote/settings/logout quick-access.
Each is a tiny carved button (~`20 × 20 px`), same bevel/state system as tabs.

---

## 7. Context menus

Opened on **right-click** of any interactive element (world object, NPC,
player, inventory item, spell, equipment slot, chat entry).

- Rectangular, dark-brown/black (`#15120E`), 1 px light border.
- Vertically stacked pixel-text entries, no padding waste.
- First/default entry is visually distinguished (yellow).
- Hovering an entry highlights it (lightens the row).
- Structure:

  ```
  Choose Option
  Walk here
  Use
  Examine
  Cancel
  ```

- **Dynamic sizing:** menu width = longest entry text width + 2×padding;
  menu height = entries × row height. It sizes to its content, never a fixed
  box.
- Positioned at the mouse, clamped to the client bounds (flips to keep fully
  visible).

---

## 8. Tooltips

Small dark rectangular labels near the cursor after a short hover delay
(`~300 ms`). Content is an action description, e.g. `Chop down Tree`,
`Attack Goblin (level-2)`, `Wear Iron platebody`, `Eat Lobster`.

- Dark background `#15120E`, 1 px border, minimal padding (`~3 × 2 px`).
- Small pixel text, single line, left-aligned.
- Anchored to follow the cursor (offset ~8 px down-right), clamped to screen.
- Only one tooltip visible at a time.

---

## 9. Mouse cursor states

The cursor is context-sensitive (not the OS arrow):

| State | Cursor |
|---|---|
| Default | classic arrow |
| Walk / move | pointing/step cursor |
| Use (item selected) | item-targeting cursor |
| Attack | crosshair |
| Interact / talk | talk/examine cursor |
| Spell cast | spell-targeting cursor |
| Disabled / no-action | plain arrow (no highlight) |

Cursor state is driven by what is under the pointer and any active
targeting mode (an item selected with "Use", a spell being cast, etc.).

---

## 10. Colour palette (measured from reference screenshots)

| Role | Token | Hex |
|---|---|---|
| Stone base | `--chrome` | `#494034` |
| Stone raised | `--chrome-2` | `#564D42` |
| Stone shadow | `--chrome-low` | `#463D32` |
| Bevel highlight (top/left) | `--bevel-hi` | `#4C4439` |
| Bevel shadow (bottom/right) | `--bevel-lo` | `#2E2922` |
| Recessed well | `--well` | `#3B342C` |
| Seam / outline | `--seam` | `#15120E` |
| Olive trim | `--olive` | `#454D11` |
| Olive highlight | `--olive-hi` | `#4B5314` |
| Olive bright | `--olive-bright` | `#6D7A1C` |
| Gold trim (alt era) | `--gold` | `#6E5D0B` |
| Parchment (chat bg) | `--parchment` | `#BBAA92` |
| Parchment text band | `--parchment-2` | `#B9A581` |
| Message input cream | `--parchment-in` | `#FFE5B0` |
| Ochre interactive | `--ochre` | `#8A5000` |
| Text on stone | `--ink-on-stone` | `#E8DECA` |
| Ink on parchment | `--fg` | `#241D12` |
| Muted ink | `--muted` | `#6D5D48` |
| Accent (interactive) | `--accent` | `#8296B8` |
| Success | `--success` | `#2E7D4F` |
| Warn | `--warn` | `#A3661A` |
| Danger | `--danger` | `#A03A26` |

**Palette rules:**

- Backgrounds are dark brown/charcoal/grey stone. Avoid saturated modern
  colors except where the game content demands them.
- The **olive trim is the single most recognizable OSRS cue** — it must frame
  the minimap, chat, and panel edges. Keep it, don't flatten it.
- One accent colour, used sparingly (max ~2 visible uses per screen).
- No pure black / pure white anywhere except text extremes.

---

## 11. Typography

- A small **pixel/bitmap font** for all chrome, labels, numbers, chat, and
  menus (m5x7 / monogram-style; a pixel face such as "Pixelify Sans" is an
  acceptable runtime substitute, bundled at build).
- Characteristics: bitmap appearance, very small size (11–15 px at 1×),
  tight spacing, no anti-aliasing, high legibility.
- A readable **serif/sans body face** is permitted only for long-form prose
  (e.g. quest text, an Archivist/transcript block) — never for chrome.
- Uppercase labels require **positive letter-spacing ≥ 0.06em**.
- Colour is used as the "weight" hierarchy (white/yellow/red/green/cyan)
  rather than bolding — there are few font weights.

---

## 12. State model (enum, per component)

| Component | States |
|---|---|
| Tab | `unselected · hover · selected · pressed · disabled` |
| Interface panel | `visible · hidden` |
| Inventory slot | `empty · filled · hovered · targeted · context-menu-open` |
| Item icon | `normal · selected-for-use · dragged` |
| Prayer / spell icon | `inactive · hover · active · unavailable` |
| Skill entry | `normal · hover` |
| Chat tab | `on · friends · off` (+ `hover`) |
| Context menu entry | `normal · hover` |
| Cursor | `default · walk · use · attack · interact · spell-target` |
| Button | `normal · hover · pressed · disabled` |

Every component implements its state set; the "aesthetic" of OSRS comes from
the tiny pixel-shading differences between states, not from animation.

---

## 13. Interaction model

- **Left-click** = primary action (select tab, use item, toggle prayer, cast
  spell, send chat).
- **Right-click** = context menu (§7) on any interactive element.
- **Hover** = tooltip (§8) after `~300 ms` + cursor change (§9).
- **Click-to-walk** on the minimap; the destination marker follows the mouse.
- **Scrolling** via the custom scrollbar or mouse-wheel inside scrollable
  panels; never native browser scrollbars.
- An "use/cast targeting" mode is entered by selecting an item or spell;
  the cursor changes and the next click consumes the targeting.

---

## 14. Responsive / scaling behaviour

- Integer scaling only (1×, 2×, 3×). No fractional stretch, no independent
  X/Y resize.
- The right HUD width, minimap/chat height, and tab column width are all
  **ratios** of the client — they stay proportional at any scale.
- The inventory grid is derived from `5.5·S × 8.875·S` (§4.1) and never
  reflows to fewer/more columns.
- If the target resolution is larger than 765×503, scale the whole client
  (integer multiple), do **not** add more padding or reposition sections.

---

## 15. Component hierarchy (data-driven)

```
RuneScapeClient
├── Frame (carved chrome border)
├── GameViewport            [boundary only — OUT OF SCOPE]
├── RightHUD
│   ├── Minimap
│   │   ├── MapRenderer     (tiles / abstract graph)
│   │   ├── Compass
│   │   ├── PlayerMarker
│   │   └── MapMarkers
│   ├── TabBar
│   │   ├── CombatTab … LogoutTab
│   └── ActiveInterface
│       ├── InventoryInterface    (5×8 grid, 40 slots)
│       ├── EquipmentInterface    (paper doll + bonuses)
│       ├── SkillsInterface
│       ├── CombatInterface
│       ├── PrayerInterface
│       ├── MagicInterface
│       ├── QuestInterface
│       └── SocialInterface / Settings / Emotes / Music / Logout
├── ChatInterface
│   ├── MessageArea  + ScrollBar
│   ├── ChatTabs
│   └── ChatFilters
├── ContextMenu
├── Tooltip
└── MouseCursor
```

**Data contract.** The GUI renders from data, not from screenshots:

```
Inventory  = [ slot0, slot1, …, slot39 ]      // 40 slots, 5×8
Equipment  = { head, cape, neck, main, body, off, legs, hands, feet, ring, ammo }
Skills     = [ { id, level, xp } … ]
Prayer     = [ { id, levelReq, state } … ]
Spells     = [ { id, levelReq, runeCost, state } … ]
Combat     = derived from equipped weapon
Chat       = [ { message, channel, color } … ]  + channel state
```

The renderer is dumb to game values; it lays out authentic chrome around the
data it is handed. This is what lets the same GUI be re-skinned for a
different game (e.g. Errata) without touching the chrome.

---

## 16. Summary of section ratios (quick reference)

| Relationship | Ratio | 1× px |
|---|---|---|
| Right HUD width : client width | 0.325 | 249 : 765 |
| Left region width : client width | 0.669 | 512 : 765 |
| Minimap height : HUD height | 0.328 | 165 : 503 |
| Chat height : client height | 0.328 | 165 : 503 |
| Tab column width : HUD width | 0.133 | 33 : 249 |
| Interface width : HUD width | 0.867 | 216 : 249 |
| Inventory grid aspect (w : h) | 5.5 : 8.875 | 181 × 292 |
| Inventory slot : gap | 8 : 1 | 33 × 4 |
| Inventory columns : rows | 5 : 8 | 40 slots |
| Paper doll : stats width | 0.62 : 0.38 | — |
| Bevel width | 1 px | — |
| Trim band width | 2 px | — |

---

### Play screen boundary (the only in-scope fact about the viewport)

The playing screen occupies the top-left `512 × 334` region. Its only
relevance to this spec is that the **right HUD abuts its right edge** and the
**chat box sits directly below it**, sharing the same carved divider. The
viewport's contents (world, player, NPCs, terrain, models) are out of scope
and are rendered by the engine, not by this GUI.

## Provenance

Formalized by Open Design from candidate 818da3cb-a09b-474f-8119-b420b3d06da7.
