# Changelog

All notable changes to this addon are documented here, following [Keep a Changelog](https://keepachangelog.com/) conventions.

## [2026-12-02]

### Added

- A Frames tab in the options window, to turn the block on or off separately for the player, target and focus frames, target of target, pets, party frames, raid frames and friendly nameplates. The nameplates setting moved there from the Block tab.
- Blocks on pet frames (yours, and party and raid pets) and on target-of-target and focus-target frames, on Blizzard's frames, EllesmereUI and ElvUI.
- A Custom preset: shift-click it to store your current look (the Block, Outline & effects and Text settings) for one click later.

### Fixed

- On Blizzard's default player, target, focus and party frames, the block no longer spills onto the gold border above and below the health bar.

### Removed

- The General tab of the options window, with its "Toggle test blocks" button, and `/dil test` from the command list.

## [2026-11-24]

### Fixed

- EllesmereUI frames could show a second block on the power bar.
- With high latency, the block of a HoT cast in combat could stay out of step with its ticks.
- On a druid's EllesmereUI player frame, out of Cat Form, the block now covers the full height of the health bar.

## [2026-11-22]

First release.

### Added

- A block on health bars showing the healing your Rejuvenation and Regrowth still have to do, after current health and incoming heals. Wild Growth, Renew and Riptide are supported but untested.
- Works on EllesmereUI frames. Blizzard, BetterBlizzFrames and ElvUI/oUF frames, and friendly nameplates (EllesmereUI, Platynator, Threat Plates, Blizzard and others), are supported but untested.
- Crits counted at their average, with an option to show only the healing you're sure of.
- Options window (`/dil`) with a live preview and four presets: Minimal, Classic, Juicy and Debug.
