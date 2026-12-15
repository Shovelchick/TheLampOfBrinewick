<div align="center">

  <h1>The Lamp of Brinewick</h1>

  ![RELEASE](https://img.shields.io/badge/Release\/Version-0.0.1-teal)&nbsp;
  ![STAGE](https://img.shields.io/badge/ALPHA-red)&nbsp;
  ![LICENSE](https://img.shields.io/badge/License-Apache-blue)&nbsp;
  ![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20MacOS%20%7C%20Linux-lightgrey)&nbsp;

  <h3>A small, funny point-and-click adventure about a lighthouse that has gone dark.</h3>

</div>

***

<h6 align="center">

  [MANUAL](docs/man/README.md)&nbsp;&bull;&nbsp;[CHANGELOG](docs/CHANGELOG.md)&nbsp;&bull;&nbsp;[ROADMAP](docs/ROADMAP.md)&nbsp;&bull;&nbsp;[KNOWN ISSUES](docs/KNOWN-ISSUES.md)

</h6>

***

| CONTENTS                                |
|-----------------------------------------|
| [About](#about)                         |
| [Getting started](#getting-started)     |
| [Running the game](#running-the-game)   |
| [Controls](#controls)                   |
| [Fancy mode](#fancy-mode)               |
| [Self-test](#self-test)                 |
| [Project layout](#project-layout)       |
| [Built with](#built-with)               |
| [License](#license)                     |

***

## About

*The Lamp of Brinewick* is a classic verb-based point-and-click adventure. You
arrive at the harbor of Brinewick just as the evening ferry leaves, and the
lighthouse above the cove is dark. To relight it you will talk to the locals,
collect and combine items (a knife and a rope make a wick cord, for example),
and work your way through the harbor, the cove, the tavern and the lighthouse.

The whole frame is software-rendered to a low-resolution canvas and scaled up
with crisp pixels, with a built-in pixel font and generated sound effects, so
the game ships with no external art or audio files.

## Getting started

### Requirements

| Requirement | Minimum version | Notes                                          |
|-------------|-----------------|------------------------------------------------|
| .NET SDK    | 11.0            | The project targets `net11.0`.                 |
| MonoGame    | 3.8.6.1         | `MonoGame.Framework.DesktopGL`, restored by NuGet. |

### Build

```powershell
dotnet build src/BrinewickLamp.csproj
```

## Running the game

```powershell
dotnet run --project src/BrinewickLamp.csproj
```

The window opens at 1280x800 and can be resized; the picture scales to fit.

## Controls

| Input             | Action                                                         |
|-------------------|----------------------------------------------------------------|
| Left-click        | Do the obvious thing (walk, talk, take, go)                    |
| Right-click       | Look at something                                              |
| `1`-`6`           | Pick a verb: Look, Take, Use, Open, Talk, Give                 |
| Inventory + click | Click an item, then click a target to use or give it           |
| `Space` / `Enter` | Skip text                                                      |
| `Esc`             | Cancel the current selection, or quit (asks to confirm)        |
| `F1`              | Show help                                                      |
| `F2`              | Show a hint for the current situation                          |
| `F10`             | Toggle Fancy mode (textured graphics) on or off                |
| `F11` / `Alt+Enter` | Toggle fullscreen                                            |

## Fancy mode

Press `F10` at any time (title screen included) to swap the pixel art for **Fancy**
graphics: rooms, characters and inventory items are shown as 4x resolution
textured images (stone, wood, sand, water, cloth, glowing lamplight) instead of
the procedural 320x200 pixel art. Press `F10` again to switch back. The game
plays identically in both modes; text and the interface stay in pixel style.

The images live in [`assets/fancy`](assets/fancy) and are copied next to the game
when it is built. If that folder is missing, `F10` just tells you so and the game
stays in pixel-art mode. To regenerate the images after changing any procedural
art:

```powershell
dotnet run --project src/BrinewickLamp.csproj -- --genfancy assets/fancy
```

See [`assets/fancy/README.md`](assets/fancy/README.md) for how the images are made
and their license.

## Self-test

The game includes a headless walkthrough that drives the real game logic
through the full puzzle chain and checks the dead ends along the way. It prints
`ok` / `FAIL` for each step and returns a non-zero exit code on failure.

```powershell
dotnet run --project src/BrinewickLamp.csproj -- --selftest
```

To also write PNG screenshots of key moments:

```powershell
dotnet run --project src/BrinewickLamp.csproj -- --selftest --shots screenshots
```

## Project layout

| Path                  | Contents                                                       |
|-----------------------|----------------------------------------------------------------|
| `src/Program.cs`      | Entry point, handles `--selftest` and `--genfancy`             |
| `src/GameApp.cs`      | MonoGame host: window, input, presenting the frame             |
| `src/Playthrough.cs`  | The headless self-test                                         |
| `src/Engine/`         | Canvas, renderer, pixel font, palette, rooms, world, sound     |
| `src/Story/`          | Rooms, items, sprites and the puzzle wiring                    |
| `src/Fancy/`          | Fancy mode: image generator, loader and compositor             |
| `assets/fancy/`       | The pre-rendered Fancy images (PNG)                            |
| `docs/`               | Manual, changelog, roadmap and other project documents         |

## Built with

* [.NET](https://dotnet.microsoft.com/) - Runtime and SDK.
* [MonoGame](https://monogame.net/) - Window, input and audio host.

## License

Distributed under the [Apache 2.0 License](LICENSE).

***

<h6 align="center">

  [FAQ](docs/FAQ.md)&nbsp;&bull;&nbsp;[DEVELOPMENT](docs/dev/README.md)&nbsp;&bull;&nbsp;[API](docs/api/README.md)&nbsp;&bull;&nbsp;[SUPPORT](docs/SUPPORT.md)&nbsp;&bull;&nbsp;[NOTICES](docs/NOTICES.md)

</h6>
