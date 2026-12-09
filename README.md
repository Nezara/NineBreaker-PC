<h1 align="center">NineBreaker PC</h1>

<p align="center"><i>Armored Core: Nine Breaker rebuilt as a native PC game: new engine, new looks, 16-AC Versus and network play</i></p>

<p align="center">
  <img src="docs/img/hero.jpg" alt="An 8 v 8 battle on Marine Base" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Nezara/NineBreaker-PC/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/Nezara/NineBreaker-PC?label=download&color=c08a2a"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows-3a5a8a">
  <img alt="Requires your own copy" src="https://img.shields.io/badge/requires-your%20own%20PS2%20disc-8a3a4a">
  <img alt="Regions" src="https://img.shields.io/badge/regions-USA%20%7C%20Europe%20%7C%20Japan%20%7C%20Korea-5a4a8a">
  <img alt="Disc images" src="https://img.shields.io/badge/disc%20image-ISO%20%7C%20CHD-5a4a8a">
  <img alt="Renderer" src="https://img.shields.io/badge/renderer-Vulkan%20%2B%20SDL3-3a8a5a">
</p>

---

> [!NOTE]
> **The first release is out: [download it here](https://github.com/Nezara/NineBreaker-PC/releases/latest).** You need your own copy of the game. This is an early release, so expect some rough edges.

> [!TIP]
> **Keyboard support is now included.** A controller is still the recommended way to play.

**NineBreaker PC** is a ground-up rewrite of **Armored Core: Nine Breaker** (PS2, 2004) for PC. It is not an emulator and not a patched copy of the game: the game's logic was decompiled and then written again on a new engine (Vulkan + SDL3). That engine runs the original rules, ACs and maps, adds a modern renderer, and makes room for things the PS2 never had.

This is a hobby project made by one person with AI assistance. It isn't affiliated with or endorsed by FromSoftware or Agetec.

> [!IMPORTANT]
> **The game itself is not included, and never will be.** On first launch, NineBreaker PC imports the ACs, maps, menus and sound from a disc image of your own copy of the game.

<p align="center"><img src="docs/img/original_vs_modern.jpg" alt="The same frame in ORIGINAL (left) and MODERN (right)" width="100%"></p>

## Versus, up to 16 ACs

The original Versus mode allowed two ACs. NineBreaker PC allows up to **16** on the field.

- **Free-for-all or up to 4 teams**, with Elimination, Deathmatch and Duel rules.
- **COM ACs** drawn from the game's ranked Arena pilots, so every slot can be filled.
- **Observer slots** with a free camera and a follow camera.

<p align="center"><img src="docs/img/battles.jpg" alt="1 v 1, 8 v 8 and a four-team battle" width="100%"></p>

<p align="center"><img src="docs/img/sixteen.jpg" alt="Sixteen ACs on Marine Base" width="100%"></p>

## Duel

Two ACs fight while everyone else watches and waits in line. The winner stays on, the next pilot steps in, and the map resets every round. Duel works with COM ACs and over the network.

## Replay viewer

Your last 10 battles are recorded automatically. **ACNB Replay Viewer** plays them back with free, follow and pilot cameras: pause, slow motion, fast forward, rewind, and a timeline you can jump around in.

<p align="center"><img src="docs/img/replay_viewer.jpg" alt="The replay viewer following an AC in an eight-AC battle" width="100%"></p>

## Network play

Host or join a lobby from the **MULTIPLAYER** menu. Lobbies on your network are found automatically, and the lobby list shows each one's map, mode, player count and ping. Inside a lobby you get chat, READY states, optional passwords and late joining.

- **LAN** and **ONLINE**. Online play runs over Epic Online Services: no account and no port forwarding needed.
- **Hold SELECT** in Deathmatch and Duel for the scoreboard: kills, deaths and ping.
- Lockstep and rollback netcode, chosen per lobby.

<p align="center"><img src="docs/img/lobby_list.jpg" alt="The LOBBY LIST with six LAN lobbies" width="100%"></p>

## Expanded painting

The garage painter is expanded, with more ways to colour your AC, all previewed live in the garage.

<p align="center"><img src="docs/img/painter.jpg" alt="Four paint schemes in the garage painter" width="100%"></p>

**Weathering:** wear your AC in with rust or black rust, from light wear to heavy.

<p align="center"><img src="docs/img/weathering.jpg" alt="Clean, rust and black rust weathering" width="100%"></p>

## Decals and emblems

Place your emblem anywhere on your AC's body, then scale and rotate it. Build your own emblems in the emblem editor, or start from the presets.

<p align="center"><img src="docs/img/decals.jpg" alt="Placing an emblem decal on the core" width="100%"></p>

## Every Versus map

All of the game's Versus maps, drawn by the new engine.

<p align="center"><img src="docs/img/maps.jpg" alt="Four Versus maps" width="100%"></p>

## Also included

- Higher frame rates (60, 90, 120 or uncapped) with smooth interpolation.
- Named save files, each with its own autosave.
- Controller and keyboard support, with every battle button rebindable.
- A check for new versions at startup, which can install them for you.

## Every region, ISO or CHD

| Your copy | Works |
| --- | --- |
| USA | ✅ |
| Europe | ✅ |
| Japan (Japanese text) | ✅ |
| Korea (Korean text) | ✅ |

Disc images can be **ISO** or **CHD**. Players with copies from different regions can play together.

## Getting started

**You need**

- **Windows 10 or 11** (64-bit) and a graphics card with **Vulkan 1.3**.
- A disc image of **your own copy** of Armored Core: Nine Breaker for PS2, from [any region, as ISO or CHD](#every-region-iso-or-chd).
- A **controller** (recommended) or a keyboard.

**To play**

1. Download the zip from the [latest release](https://github.com/Nezara/NineBreaker-PC/releases/latest) and unzip it anywhere.
2. Run `NineBreaker.exe`. Windows may warn about an unknown publisher, because the program isn't signed.
3. Pick your disc image when asked. The import runs once.

## Feedback and community

Feedback is always welcome. Nine Breaker means a lot to the people who play it, and the aim is to do it justice.

- **Competitive communities:** if you run or play in an Armored Core competitive scene, I'm glad to provide support and make improvements that help your matches and events. Please reach out or post an issue.
- **Contributing:** if you'd like to help with the project, please reach out on the Armored Core Discord.
- **Bugs:** [open an issue](https://github.com/Nezara/NineBreaker-PC/issues) and attach the newest file from the `logs` folder (`Run-ACNB-Log.bat` opens it for you when you quit). Logs can contain folder names from your PC, so have a look before posting one.

## About the source code

NineBreaker PC is closed source for now. That is a deliberate choice to keep the project in one piece while it is still taking shape, and the plan is to open source the project once all major bugs and issues have been addressed.

## Support the people who made it

Armored Core is FromSoftware's series. If you enjoy this, please support them:

- 🛒 **Play [Armored Core VI: Fires of Rubicon](https://store.steampowered.com/app/1888160/ARMORED_CORE_VI_FIRES_OF_RUBICON/)** on Steam. It's the best way to tell them there's a PC audience for the series.

## Made with AI assistance 🤖

> [!IMPORTANT]
> **NineBreaker PC is being built with help from AI.** Much of the code and the reverse-engineering behind it is written by **Claude**, Anthropic's AI model. **Nezara** leads the project: sets the direction, decides what goes in, and tests, hunts bugs and diagnoses problems on every build.

---

<sub>Armored Core and Armored Core: Nine Breaker are trademarks of their respective owners. This project is not affiliated with or endorsed by FromSoftware, Agetec or Sony. All screenshots are from NineBreaker PC running on content imported from a personal copy of the game.</sub>
