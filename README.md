<h1 align="center">NineBreaker PC</h1>

<p align="center"><i>Armored Core: Nine Breaker rebuilt as a native PC game: new engine, new looks, 16-AC Versus and network play</i></p>

<p align="center">
  <img src="docs/img/hero.jpg" alt="An 8 v 8 battle on Marine Base" width="100%">
</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-coming%20soon-c08a2a">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows-3a5a8a">
  <img alt="Requires your own copy" src="https://img.shields.io/badge/requires-your%20own%20PS2%20disc-8a3a4a">
  <img alt="Renderer" src="https://img.shields.io/badge/renderer-Vulkan%20%2B%20SDL3-3a8a5a">
</p>

---

> [!NOTE]
> **Coming soon.** This page is a preview. There is no download yet and no code here yet. Watch or star the repository to hear when the first release is out.

**NineBreaker PC** is a ground-up rewrite of **Armored Core: Nine Breaker** (PS2, 2004) for PC. It is not an emulator and not a patched copy of the game: the game's logic was decompiled and then written again on a new engine (Vulkan + SDL3). That engine runs the original rules, ACs and maps, adds a modern renderer, and makes room for things the PS2 never had.

It follows [ACNB-Decomp](https://github.com/Nezara/ACNB-Decomp), the earlier proof of concept that ran the decompiled Versus mode on PC.

This is a hobby project made by one person with AI assistance. It isn't affiliated with or endorsed by FromSoftware or Agetec.

> [!IMPORTANT]
> **No game files are included, and none will ever be.** On first launch, NineBreaker PC imports the content it needs from a disc image of your own copy of the game.

## Two looks: MODERN and ORIGINAL

Switch any time between a **MODERN** renderer (physically based lighting and materials, new water, sharper effects) and an **ORIGINAL** mode that keeps the PS2 picture: same lighting, same colours, same screen effects.

<p align="center"><img src="docs/img/original_vs_modern.jpg" alt="The same frame in ORIGINAL (left) and MODERN (right)" width="100%"></p>

## Versus, up to 16 ACs

The original Versus mode allowed two ACs. NineBreaker PC allows up to **16** on the field.

- **Free-for-all or up to 4 teams**, with Elimination and Deathmatch rules.
- **COM ACs** drawn from the game's ranked Arena pilots, so every slot can be filled.
- **Observer slots** with a free camera and a follow camera.
- **Split screen** for two players on one PC, each with their own save and garage.

<p align="center"><img src="docs/img/battles.jpg" alt="1 v 1, 8 v 8 and a four-team battle" width="100%"></p>

<p align="center"><img src="docs/img/sixteen.jpg" alt="Sixteen ACs on Marine Base" width="100%"></p>

## Network play

Host or join a lobby from the **MULTIPLAYER** menu. Lobbies on your network are found automatically, and the lobby list shows each one's map, mode, player count and ping. Inside a lobby you get chat, READY states, optional passwords and late joining.

- **LAN** works today.
- **ONLINE** (lobbies over the internet, peer-to-peer matches) is in testing.
- Lockstep and rollback netcode, chosen per lobby.

<p align="center"><img src="docs/img/lobby_list.jpg" alt="The LOBBY LIST with six LAN lobbies" width="100%"></p>

## Expanded painting

The garage painter is expanded, with more ways to colour your AC, all previewed live in the garage.

<p align="center"><img src="docs/img/painter.jpg" alt="Four paint schemes in the garage painter" width="100%"></p>

**Weathering:** wear your AC in with rust or black rust, from light wear to heavy.

<p align="center"><img src="docs/img/weathering.jpg" alt="Clean, rust and black rust weathering" width="100%"></p>

**Booster flame colours:** pick the colour of your boosters' exhaust.

<p align="center"><img src="docs/img/booster_flame.jpg" alt="Six booster flame colours" width="100%"></p>

## Decals and emblems

Place your emblem anywhere on your AC's body, then scale and rotate it. Build your own emblems in the emblem editor, or start from the presets.

<p align="center"><img src="docs/img/decals.jpg" alt="Placing an emblem decal on the core" width="100%"></p>

## Every Versus map

All of the game's Versus maps, drawn by the new engine.

<p align="center"><img src="docs/img/maps.jpg" alt="Four Versus maps" width="100%"></p>

## Also in the works

- Higher frame rates (60, 90, 120 or uncapped) with smooth interpolation.
- Named save files, each with its own autosave.
- Gamepad support through SDL3.

## What you will need

- A PC running **Windows** with a Vulkan-capable graphics card.
- A disc image of **your own copy** of Armored Core: Nine Breaker (US PS2 release).

## Support the people who made it

Armored Core is FromSoftware's series. If you enjoy this, please support them:

- 🛒 **Play [Armored Core VI: Fires of Rubicon](https://store.steampowered.com/app/1888160/ARMORED_CORE_VI_FIRES_OF_RUBICON/)** on Steam. It's the best way to tell them there's a PC audience for the series.

## Made with AI assistance 🤖

> [!IMPORTANT]
> **NineBreaker PC is being built with help from AI.** Much of the code and the reverse-engineering behind it is written by **Claude**, Anthropic's AI model. **Nezara** leads the project: sets the direction, decides what goes in, and tests, hunts bugs and diagnoses problems on every build.

---

<sub>Armored Core and Armored Core: Nine Breaker are trademarks of their respective owners. This project is not affiliated with or endorsed by FromSoftware, Agetec or Sony. All screenshots are from NineBreaker PC running on content imported from a personal copy of the game.</sub>
