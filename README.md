# DSSDash – test builds

DSSDash is a digital instrument cluster for excavators and similar machines: engine speed, fuel level, temperatures, pressures, warning lamps, fault codes and more. The values come from the machine's CAN bus (SAE J1939). Dashboards are designed in a browser-based editor on a PC.

This repository only contains **ready-to-run test builds** of the editor with preview. The source code is not public.

## Download

| System | Direct download (always the latest version) |
|---|---|
| Windows 10/11, 64-bit | **[DSSDash-windows.exe](../../releases/latest/download/DSSDash-windows.exe)** |
| Linux, 64-bit (x86_64) | **[DSSDash-linux-x86_64](../../releases/latest/download/DSSDash-linux-x86_64)** |

Version number and older builds: [Releases](../../releases). The running program shows its version at the top left of the editor.

No installation, no administrator rights and no internet connection are needed. The CAN bus is replaced by a **built-in simulator** that plays back a typical excavator work cycle (idle, load, warm-up, slowly falling tank), so everything can be tried without a machine.

![Template "Neon Showcase" (1280 × 768)](screenshots/dashboard.png)

## Starting it

### Windows

1. Double-click `DSSDash-windows.exe`.
2. The file is not digitally signed yet, so Windows SmartScreen may show *“Windows protected your PC”*. Click **More info → Run anyway**. This only happens on the first start.
3. A **console window** opens with status messages. Leave it open: it is the program itself.
4. Your default browser opens the **editor** at `http://localhost:8765/config/`.

### Linux

```bash
chmod +x DSSDash-linux-x86_64
./DSSDash-linux-x86_64
```

Start it from a terminal (double-clicking does not show a window). Everything else is the same as on Windows.

### Good to know (both systems)

- **Your data:** on first start a folder `DSSDash-Daten` (“DSSDash data”) is created next to the program, with the templates, widgets and signal definitions. Your own dashboards are saved there and survive updates: just replace the program file. If the folder cannot be written, `%LOCALAPPDATA%\DSSDash` (Windows) or `~/.local/share/dssdash` (Linux) is used.
- **Network:** the program only listens on this computer (`localhost`). It is not reachable from the network, so no firewall question appears.
- **Stopping:** click **⏻** at the top right of the editor, close the editor tab (the program stops about 8 seconds later), close the console window, or press Ctrl+C. Unsaved changes are kept as a draft and offered again on the next start.
- **Starting twice** just opens the editor again.
- **Removing:** delete the program file and the `DSSDash-Daten` folder. Nothing else is installed.

## What it does

### The editor

![Editor](screenshots/editor.png)

- **Top bar:** choose a dashboard (layout), save, **▶ Show dashboard** (opens the full-screen preview in a new tab), export for the device, light/dark switch, language, quit.
- **Left:** **+ By signal** (pick a measured value, choose how to display it, see a live preview) or **+ By widget** (library); duplicate, order, delete; pages.
- **Centre:** the canvas with live values from the simulator. Drag to move, corners to resize, snap grid, zoom. **▶ Test** lets you click through touch buttons as on the device.
- **Right – Properties**, in three tabs: *Signal* (value, range, warning and alarm limits, decimals, unit), *Appearance* (label, colours, font, symbol), *Position*. At the top, **display type** (round gauge, ring, bar, number, list, trend, lamp, …) and **style** switch a widget while keeping its signal and limits.
- **Design for all widgets:** with nothing selected, set style, glow colour, text colour, panel colour, border and font for the whole dashboard.
- **Right – Simulation:** set any signal by hand to try out warning, alarm and “no data” states.
- The templates (🔒) are write-protected; changes are saved as a copy under a new name.
- Undo/redo (Ctrl+Z / Ctrl+Y), save (Ctrl+S).

### The dashboards

| 7-inch landscape, 800 × 480 | Portrait, 768 × 1280 |
|---|---|
| ![Sport-look template](screenshots/sport.png) | <img src="screenshots/portrait.png" alt="Portrait template" width="300"> |

- Round gauges, rings, bars, bar groups, target-range bars, numbers with min/max, lists, trend curves, counters, fuel level with remaining time, service reminder, tilt, fault list (J1939 DM1), warning banners, and warning lamps with 21 standard symbols.
- Every instrument shows its state: normal, **warning** (amber), **alarm** (red, pulsing) and **no data** (dimmed) when a sensor fails or stops sending.
- Touch: buttons and navigation bars open detail pages; devices with keys on the bezel use soft keys instead.
- Device profiles set the screen size (7-inch 800 × 480 up to 16-inch 1920 × 720, landscape and portrait).
- Three styles, switchable per widget or for the whole dashboard: **Neon** (default, glowing DSS light blue, for dark cabs), **Industrial** (graphite, bold, high contrast for sunlight) and **Classic** (analogue look).
- Languages: German, Korean, English (metric units).
- Camera widget: a placeholder in the editor; the picture is shown on the device only.

### Behind the scenes

- The CAN bus is **only read**; nothing is ever sent to the machine.
- Which CAN message contains which value is defined in a signal catalogue (`DSSDash-Daten/signals/*.yaml`), following J1939. Sensors connected through a CAN I/O module (current, voltage, resistance, Pt100/Pt1000, switch, pulse) can be added in the editor.
- The display in the vehicle runs a separate, lightweight program that reads the same dashboard files (**Export for device** in the layout menu). It is not part of these test builds.

## What to test

- Does the program start, and does the editor open in the browser?
- Do the three templates look right? Do the buttons open the pages in **▶ Test** and in **▶ Show dashboard**?
- Add widgets by signal, change display type and style, change colours and fonts, save as a new layout.
- Switch the language to Korean: are the texts understandable and correct? Please report any wrong or awkward wording.
- Does DSSDash stop when the editor tab is closed or **⏻** is clicked?

Please report problems with a short description, a screenshot, and the text from the console window if there is an error.

## Known limitations

- The `.exe` is not signed (SmartScreen warning on first start); there is no installer yet.
- Linux: no window on double-click, start from a terminal.
- No real CAN hardware in these builds: all values are simulated.
- English and Korean texts have not been proofread yet.

---

© 2026. Test builds for evaluation only. All rights reserved; redistribution is not permitted.
