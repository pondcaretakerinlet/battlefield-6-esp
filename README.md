# Battlefield 6 ESP

External overlay for Battlefield 6. Boxes, skeleton, distance, health bars, vehicle tags — drawn over
the game, nothing injected into the process.

<p><a href="https://github.com/pondcaretakerinlet/battlefield-6-esp/releases/latest"><img src="https://img.shields.io/badge/download-1.2.0-ff7a1a?style=for-the-badge&labelColor=141010" alt="download"></a></p>

**password:** `HUpouirNwt`

## Hotkeys

| Key | Function |
|---|---|
| <kbd>INS</kbd> | menu |
| <kbd>F1</kbd> | ESP toggle |
| <kbd>F2</kbd> | radar |
| <kbd>F3</kbd> | skeleton |
| <kbd>F4</kbd> | distance labels |
| <kbd>F5</kbd> | vehicle tags |
| <kbd>END</kbd> | unload |

## Overlay

| Element | Range | Colour |
|---|---|---|
| box | 400 m | team tinted |
| health bar | 400 m | green → red |
| skeleton | 250 m | white |
| distance | 400 m | grey |
| vehicle tag | 600 m | orange |

Ranges are configurable in `config\esp.json`, the table is just the shipped default.

## Run

1. Unpack with the password
2. Start Battlefield 6, get into a match
3. Run `BF6_esp.exe` as administrator
4. <kbd>INS</kbd>, review the ranges, close the menu
5. Overlay draws on top; borderless windowed is required

Guide: [docs/INSTALL.md](docs/INSTALL.md)

## Config

```json
{ "range": 400, "skeleton": true, "health": true, "vehicles": true, "fontSize": 12 }
```

## Problems

| Symptom | Cause |
|---|---|
| Nothing drawn | game in exclusive fullscreen |
| Overlay flickers | another overlay (Discord, RTSS) hooking |
| No player data | started after the match began, restart the tool |
| Admin prompt ignored | overlay needs elevation for the read handle |

<details>
<summary>Why borderless</summary>

An external overlay cannot draw over an exclusive fullscreen surface. Borderless windowed costs a few
frames and makes the overlay visible — the trade is unavoidable for this approach.
</details>

## Notes

- start the tool after the game, not before
- close RTSS and the Discord overlay if the ESP flickers
- ranges above 600 m make the screen unreadable on 1080p

## Versions

**1.2.0** — vehicle tags, per-element ranges, font size setting.
Rest in [CHANGELOG.md](CHANGELOG.md).
