<h1>Undecember Menu Cheatz — tabs, config and setup</h1>

[![Download Undecember Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Affix filters, price checks and map layers — the maths an ARPG asks for.**

A menu for Undecember: a loot filter that reads affixes, a build calculator that matches what is on screen, and a map layer for layouts, objectives and price references.

## Tab overview

| Tab | What it covers | Options |
|---|---|---|
| 🎯 Aim | FOV, smoothing, hitbox priority, visibility | 8 |
| 👁️ Vision | Boxes, skeletons, distance, loot markers | 8 |
| 💰 Loot & filter | menu with loot filter and build layers specifics | 8 |
| 🎛️ Menu & profiles | Profiles, hotkeys, logs, panic key | 8 |

<details>
<summary><b>🎯 Aim</b> — 8 options</summary>

- Instant disable key that overrides every tab at once
- Per-weapon aim profiles switched with a hotkey
- Aim key remap with a live conflict check against game binds
- Silent aim option that lands hits without a visible snap
- Humanized micro-movement instead of a hard snap
- Maximum engagement distance in metres with a slider
- Target switching behaviour — nearest, lowest health, first seen
- Hold or toggle activation, bound to a side mouse button

</details>

<details>
<summary><b>👁️ Vision</b> — 8 options</summary>

- Grenade and utility markers with a fuse readout
- Last-known-position ghosts that fade after a few seconds
- Name labels with team and enemy colour separation
- Draw distance slider instead of one fixed range
- Skeleton rendering with joint points
- Streamproof rendering so the overlay stays out of captures
- Skeleton distance scaling for long-range readability
- Loot and objective highlighting with per-category filters

</details>

<details>
<summary><b>💰 Loot & filter</b> — 8 options</summary>

- Stash tab scanning summary
- Crafting base highlighting
- Per-league filter profiles
- Filter rules editable as plain text
- Price reference from a local snapshot
- Unique and set item alerts
- Per-slot value estimate
- Affix highlighting with tier colouring

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Portable folder layout — move it, back it up, delete it
- Automatic config backup before every update
- Log rotation so long sessions stay readable
- Menu FPS counter with a toggle
- Panel repositioned per monitor and remembered
- Clean exit with no background process left behind
- Menu opened with one key, no injection dialog
- Menu scale, opacity and theme controls

</details>

## How it works

ARPGs are decided in the filter and the build screen, not in the fight. A filter that misses a rare affix costs more than a slow reaction ever will, and a build that looks fine in a planner can be wrong for the content you are running. The menu puts both numbers where you can see them.

The menu is a separate process. It reads what it needs, draws over the game window, and writes only to `config/` and `logs/` inside its own folder. Nothing is injected into Undecember and no game file is replaced — which is why removal is a directory delete.

## Setup

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Undecember and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

**After the first launch:** open the config, set the tabs you actually use, save a profile. Every session after that restores the same layout instead of asking again.

## Files on disk

```text
undecember-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 8 GB | 16 GB |
      | GPU | Any DirectX 11 capable | Any dedicated GPU |

## Fixes

| Problem | Fix |
|---|---|
| Menu does not open | Run as Administrator; add to exclusions |
| Overlay invisible | Start the menu first, then the game |
| Aim overshoots | Raise smoothing, lower FOV, add deadzone |
| Frames drop | Lower vision range, turn off skeletons |
| Nothing after a patch | Check for a refreshed build |

## Keywords

undecember menu cheatz, undecember menu cheats, undecember cheat menu, undecember mod menu, undecember menu, undecember cheats, undecember hacks, undecember cheat panel, undecember cheat download, undecember menu download 2026, undecember cheats 2026, undecember esp, undecember esp download, undecember loot filter, undecember loot filter download, undecember price check

undecember price check download, undecember map overlay, undecember map overlay download, undecember stash helper, undecember stash helper download, undecember trainer, undecember trainer download, undecember cooldown tracker, undecember cooldown tracker download, undecember auto loot, undecember auto loot download, undecember mod menu download, undecember cheat panel download, undecember external tool, undecember external tool download, undecember affix filter

undecember affix filter download, undecember cheat features, undecember menu tabs, undecember cheat overlay, undecember external overlay, undecember cheat config, undecember cheat profile, undecember menu settings, undecember cheat guide, undecember cheat setup, undecember cheat tutorial, undecember cheat not working, undecember cheat update, undecember cheat reddit, undecember cheat github, undecember cheat working

undecember menu cheatz download, undecember best cheats, undecember cheat pc, undecember cheat windows 10, undecember cheat windows 11, undecember cheat system requirements

[![Download Undecember Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)
