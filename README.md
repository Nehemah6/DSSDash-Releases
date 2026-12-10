# DSSDash – test builds

DSSDash is a digital instrument cluster for excavators and similar machines: engine speed, fuel level, temperatures, pressures, warning lamps and more, shown full-screen on a small Linux PC with a display (touch optional). The values come from the machine's CAN bus (SAE J1939). A browser-based editor is used to design the dashboards.

This repository only contains **ready-to-run test builds**. The source code is not public.

**Current version: 0.1build5** – download from [Releases](../../releases/latest):

| File | For |
|---|---|
| `DSSDash-0.1build5-windows.exe` | Windows 10/11, 64-bit |
| `DSSDash-0.1build5-linux-x86_64` | Linux, 64-bit (x86_64) |

No installation, no administrator rights and no internet connection are needed. In these test builds the CAN bus is replaced by a **built-in simulator** that plays back a typical excavator work cycle (idle, load, warm-up, slowly falling tank), so you can try everything without a machine.

![Dashboard (800 × 480, 7-inch display)](screenshots/dashboard.png)

## What's new in 0.1build5

- Example dashboards redesigned for 7-inch displays (800 × 480); detail pages open by tapping the instruments.
- New default glow colour: DSS light blue. DSS logo in the editor, light/dark switch.
- Round gauge: long labels no longer cover the scale numbers.

## What happens when you start it

### Windows

1. Double-click `DSSDash-0.1build5-windows.exe`.
2. The file is not digitally signed yet, so Windows SmartScreen may show *“Windows protected your PC”*. Click **More info → Run anyway**. This only happens on the first start.
3. A **black console window** opens. It shows status messages (for example where the data folder is). Leave it open: it is the program itself.
4. On first start a folder **`DSSDash-Daten`** (“DSSDash data”) is created **next to the .exe**, containing the example dashboards, widgets, signal definitions and 3D models. If that folder cannot be written (e.g. the .exe is in `C:\Program Files`), `%LOCALAPPDATA%\DSSDash` is used instead.
5. A small web server starts on **this computer only** (`http://localhost:8765`). It is not reachable from the network, so Windows does not ask about the firewall.
6. Your default browser opens the **editor** at `http://localhost:8765/config/`.
7. When you **close the editor tab**, DSSDash stops by itself after about 8 seconds. You can also click **⏻ Quit** in the top-right corner of the editor, or close the console window. Unsaved changes are kept as a draft and offered again on the next start.

If DSSDash is already running, starting it again just opens the editor in the browser.

### Linux

```bash
chmod +x DSSDash-0.1build5-linux-x86_64
./DSSDash-0.1build5-linux-x86_64
```

Start it from a terminal (double-clicking does not show a window). Everything else is the same as on Windows; the data folder is `DSSDash-Daten` next to the file (fallback `~/.local/share/dssdash`). Stop it with **⏻ Quit**, by closing the editor tab, or with Ctrl+C.

### Removing it

Delete the program file and the `DSSDash-Daten` folder. Nothing else is installed, no registry entries are written.

## What it does

### The dashboard (on the device)

Open **▶ Show dashboard** in the editor, or `http://localhost:8765/` in the browser. On the real device this page runs full-screen in a kiosk browser.

- Round gauges, bar graphs (vertical and horizontal), digital values, trend curves, operating-hours counter, warning lamps with 21 standard symbols (engine check, oil pressure, coolant, battery, glow plug, DPF, AdBlue/DEF, hydraulics, seat belt …), and an optional 3D view of the machine.
- The example dashboards are designed for a **7-inch display with 800 × 480 pixels** (the size of the planned target device); new dashboards start with this size too.
- Every instrument shows its state: normal, **warning** (amber), **alarm** (red, flashing) and **no data / stale** (dimmed) when a sensor fails or stops sending.
- Touch support: tap an instrument to open its detail page (e.g. engine speed → *Engine*, hydraulic oil → *Hydraulics*); a back button returns to the overview.
- Two visual styles: **Neon** (default, glowing in DSS light blue, for dark cabs) and **Industrial** (graphite, white scales, high contrast for sunlight).
- Languages: German, Korean, English (metric units).

![Industrial style example](screenshots/industrial.png)

### The editor (on a laptop)

![Editor](screenshots/editor.png)

- **Top bar:** choose a dashboard (layout), save, **Show dashboard**, **Send to device** (makes the layout the one the device shows), light/dark switch (☀/☾), language menu, **Quit**.
- **Left:** *Add* opens the widget library (filter by type and style); delete, duplicate, bring forward/backward; manage pages.
- **Centre:** the canvas with live values from the simulator. Drag to move, corners to resize, snap grid, zoom, alignment guides. **▶ Test** lets you click through touch buttons as on the device.
- **Right – Properties**, in three tabs:
  - *Signal*: which value the instrument shows (e.g. engine speed), range, warning and alarm limits, decimals, unit.
  - *Appearance*: label, colours, font, lamp symbol.
  - *Position*: x, y, width, height (update live while dragging).
- **Design for all widgets:** with nothing selected, set a glow colour, text colour and font for the whole dashboard, or use *Apply to whole layout* on a widget.
- **Right – Simulation:** set any signal by hand to try out warning, alarm and “stale” states.
- The example dashboards (🔒) are write-protected; changes to them are saved as a copy under a new name.
- Undo/redo (Ctrl+Z / Ctrl+Y), save (Ctrl+S).

### Behind the scenes

- The program reads the CAN bus **only** (it never sends anything to the machine).
- Which CAN message contains which value is defined in a signal catalogue (`DSSDash-Daten/signals/*.yaml`), following the J1939 standard. Analogue sensors (4–20 mA, 0.5–4.5 V, resistance) connected through a CAN I/O module are supported too.
- On the real device it runs on Linux with SocketCAN (`--source socketcan --iface can0`). The Windows build is meant for designing dashboards and testing with the simulator.

## What to test

- Does the program start, and does the editor open in the browser?
- Do the example dashboards look right (*Demo Bagger Touch*, *Beispiel Industrie*, *Demo klassisch*)? In *Demo Bagger Touch*, does tapping the instruments open the detail pages?
- Add, move and resize widgets, change colours and fonts, save as a new layout, *Send to device*, then *Show dashboard*.
- Switch the language to Korean: are the texts understandable and correct? Please report any wrong or awkward Korean wording.
- Does DSSDash stop when the editor tab is closed or **Quit** is clicked?

Please report problems with a short description, a screenshot, and the text from the console window if there is an error.

## Known limitations

- The `.exe` is not signed (SmartScreen warning on first start).
- No real CAN hardware connected in these builds: all values are simulated.
- Page names in the example layouts are German only.
- The 3D view (optional widget) needs WebGL in the browser; on very weak hardware it may be slow.

---

© 2026. Test builds for evaluation only. All rights reserved; redistribution is not permitted.
