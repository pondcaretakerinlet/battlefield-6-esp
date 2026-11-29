# Install

## Need

- Windows 10 22H2 / 11 x64
- Battlefield 6 in borderless windowed mode
- administrator rights for the tool

## Steps

1. Unpack with the README password
2. Launch the game, join a match
3. Run `BF6_esp.exe` as administrator
4. <kbd>INS</kbd> for the menu, adjust ranges
5. Close the menu, the overlay stays until <kbd>END</kbd>

## Config

`config\esp.json`

```json
{ "range": 400, "skeleton": true, "health": true, "vehicles": true, "fontSize": 12 }
```

Element ranges are independent: `range` for boxes, distance and health, a scaled value for skeleton
and vehicles.

## Problems

- Nothing drawn: exclusive fullscreen, switch to borderless
- Flicker: second overlay hooked, close RTSS and Discord
- No data: tool started mid-match, restart it
- Handle error: run as administrator
