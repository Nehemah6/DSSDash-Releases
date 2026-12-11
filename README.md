# DSSDash – test version

DSSDash is a digital dashboard for excavators and similar machines: engine speed, fuel level, temperatures, pressures, warning lamps and more. With the program on this page you can **design such dashboards on your PC and try them out** – no machine needed, the values are simulated.

![Example dashboard](screenshots/dashboard.png)

## 1. Download

Click the link for your computer. The download starts immediately and is always the newest version.

| Your computer | Download |
|---|---|
| **Windows** 10 or 11 | **[⬇ Download DSSDash for Windows](https://github.com/Nehemah6/DSSDash-Releases/releases/latest/download/DSSDash-windows.exe)** |
| **Linux** (64-bit) | **[⬇ Download DSSDash for Linux](https://github.com/Nehemah6/DSSDash-Releases/releases/latest/download/DSSDash-linux-x86_64)** |

It is a single file of about 15–20 MB. Nothing is installed, you do not need administrator rights, and it works without internet.

## 2. Start

### Windows

1. Open your **Downloads** folder and double-click **`DSSDash-windows.exe`**.
2. The first time, Windows shows a blue box: *“Windows protected your PC”*. This is normal for new programs. Click **More info**, then **Run anyway**.
3. A black window with text appears. **Leave it open** – this is the program.
4. After a few seconds your internet browser opens with DSSDash. That's it.

> Tip: your browser may ask whether to keep the downloaded file. Choose **Keep**.

### Linux

Open a terminal in the folder with the downloaded file and type:

```bash
chmod +x DSSDash-linux-x86_64
./DSSDash-linux-x86_64
```

Your browser opens with DSSDash. (Double-clicking the file does not work yet.)

## 3. Use

DSSDash opens in your browser, but everything runs on your own computer.

![The editor](screenshots/editor.png)

- **Middle:** the dashboard you are working on, with moving example values. Click an instrument to select it, drag it to move it, drag a corner to change its size.
- **Left:** add instruments with **+ By signal** (choose what to show, e.g. engine speed) or **+ By widget** (choose from a picture list). Below that are the pages of the dashboard.
- **Right:** settings of the selected instrument: what it shows, limits for warning and alarm, colours, text.
- **Top:** choose another example under the name of the dashboard, **save**, switch the **language** (English, Deutsch, 한국어), and **▶ Show dashboard** to see the result full-screen as on the machine.
- **▶ Test** (above the dashboard) lets you click the buttons of the dashboard to change pages.

The three examples (🔒) cannot be overwritten. If you change one, it is saved as your own copy.

### Closing

Click **⏻** at the top right, or simply close the browser tab – the program then stops by itself after a few seconds. Anything you have not saved is kept and offered again next time.

## Pictures

### Three styles

Every instrument exists in three styles. You can switch a single instrument or the whole dashboard with one click (**Neon / Industrial / Classic** on the right).

| Neon (for dark cabs) | Industrial (high contrast for sunlight) | Classic (analogue look) |
|---|---|---|
| ![Neon](screenshots/dashboard.png) | ![Industrial](screenshots/style-industrial.png) | ![Classic](screenshots/style-classic.png) |
| ![Neon](screenshots/page-bars.png) | ![Industrial](screenshots/style-industrial-bars.png) | ![Classic](screenshots/style-classic-bars.png) |
| ![Neon](screenshots/page-numbers.png) | ![Industrial](screenshots/style-industrial-numbers.png) | ![Classic](screenshots/style-classic-numbers.png) |

### Example “Neon Showcase” – all instruments, page by page

| Round gauges | Bars and levels |
|---|---|
| ![Round gauges](screenshots/dashboard.png) | ![Bars](screenshots/page-bars.png) |
| **Numbers, lists, trend** | **Lamps and warnings** |
| ![Numbers](screenshots/page-numbers.png) | ![Warnings](screenshots/page-warnings.png) |
| **Buttons and camera** | |
| ![Controls](screenshots/page-controls.png) | |

### Example “Sport” – small 7-inch screen

| Main page | Detail page |
|---|---|
| ![Sport main page](screenshots/sport.png) | ![Sport detail page](screenshots/sport-details.png) |
| **Industrial style** | **Classic style** |
| ![Sport industrial](screenshots/sport-industrial.png) | ![Sport classic](screenshots/sport-classic.png) |

### Example “Portrait” – upright touch screen

| Overview | Engine | Hydraulics | Industrial style |
|---|---|---|---|
| ![Overview](screenshots/portrait.png) | ![Engine](screenshots/portrait-engine.png) | ![Hydraulics](screenshots/portrait-hydraulics.png) | ![Industrial](screenshots/portrait-industrial.png) |

## Connecting your own sensors

Many values (engine speed, coolant temperature, fuel rate, fault codes …) come straight from the engine and are already built in. Your **own sensors and switches** – a pressure sensor, a Pt100 temperature probe, a filter switch – are connected through a small **CAN input module** (I/O module). The module measures the sensor and puts the value on the machine's CAN bus. DSSDash only reads the bus; it never sends anything.

```mermaid
flowchart LR
    subgraph S["Sensors and switches"]
        P["Pressure sensor<br/>4–20 mA / 0.5–4.5 V"]
        T["Temperature probe<br/>Pt100 / Pt1000"]
        F["Fuel sender, NTC<br/>resistance"]
        W["Switch<br/>on / off"]
        Q["Speed or flow sensor<br/>pulses, PWM"]
    end
    M["CAN input module<br/>(I/O module)"]
    E["Engine and other<br/>control units"]
    B(["CAN bus · J1939"])
    D["DSSDash<br/>reads only"]
    C[/"Signal list<br/>what is where,<br/>how to convert"/]
    I["Instrument on<br/>the dashboard"]
    P --> M
    T --> M
    F --> M
    W --> M
    Q --> M
    M --> B
    E --> B
    B --> D
    C -.-> D
    D --> I
```

**What happens to a Pt100 value, step by step**

| Step | Example |
|---|---|
| 1. The probe changes its resistance with temperature | 80 °C → 130.9 Ω |
| 2. The input module measures it and sends a number on the CAN bus | `13090` (0.01 Ω per step) |
| 3. DSSDash converts the number back to ohms | 13090 × 0.01 = 130.9 Ω |
| 4. DSSDash converts ohms to °C with the built-in Pt100 curve (IEC 60751) | 130.9 Ω → 80 °C |
| 5. The instrument shows it, with your warning and alarm limits | **80 °C** |

If the cable breaks or is shorted, the value is far outside the curve and the instrument shows a **sensor fault** instead of a wrong temperature. The same applies to 4–20 mA sensors (below 3.6 mA = cable break).

### In the editor (no file editing needed)

1. Click **+ By widget**, then **By input**.
2. Choose the kind of input:

   | Group | Kinds | Typical use |
   |---|---|---|
   | Analogue | Current 4–20 mA · Voltage 0–10 V / 0.5–4.5 V · Resistance · **Pt100** · **Pt1000** | pressure, level, temperature, fuel sender |
   | Digital | Switch | oil pressure, filter, seat or brake switch → warning lamp |
   | Pulse | Frequency / speed · PWM · Pulse counter | speed pick-up, flow meter |

3. Fill in where the module sends the value. These four numbers are in the **data sheet of the input module**: message number (PGN), address of the module, start byte and length – plus the step size (e.g. 0.01 Ω).
4. For current and voltage: enter what the sensor measures, e.g. *4 mA = 0 bar, 20 mA = 400 bar*. For Pt100 and Pt1000 nothing more is needed.
5. Choose instrument and style – done. The new signal can be used like any built-in one, and changed later with **Edit input**.

In this test version there is no real module, so a new input shows “no data”. Use the **Simulation** tab on the right to set its value by hand and see the instrument react.

<details>
<summary>For technical readers: the same input as text</summary>

Inputs created in the editor are stored in `DSSDash-Daten/signals/custom.yaml` and can also be edited by hand:

```yaml
signals:
  # Pt100: hydraulic oil in the tank, module sends 0.01 Ω per bit
  - id: hydraulic.tank_temp
    name: Hydrauliköl Tank
    name@en: Hydraulic tank oil
    name@ko: 유압유 탱크
    unit: °C
    pgn: 65292          # message of the I/O module (Proprietary B)
    source: 0x80        # address of the I/O module
    byte: 1             # start byte, counted from 1 as in the data sheet
    length: 16          # bits
    scale: 0.01         # raw value → ohms
    range: [0, 120]     # range shown on the instrument
    timeout_ms: 1000    # no message for this long → "no data"
    input:
      type: analog.pt100      # or analog.pt1000

  # 4–20 mA pressure sensor, 0–400 bar
  - id: hydraulic.pump_pressure
    name: Pumpendruck
    name@en: Pump pressure
    name@ko: 펌프 압력
    unit: bar
    pgn: 65290
    source: 0x80
    byte: 1
    length: 16
    scale: 0.001        # µA → mA
    timeout_ms: 500
    input:
      type: analog.current
      to: [0, 400]      # 4 mA = 0 bar, 20 mA = 400 bar
```

Other types: `analog.voltage`, `analog.resistance` (with `curve: [[ohms, value], …]`), `digital.switch`, `pulse.frequency`, `pulse.pwm`, `pulse.count`. Thermocouples are usually converted to °C by the module itself and are then added like a normal value, without `input`.

</details>

## What to try

- Does the program start, and does the browser open?
- Look at the three examples. Do the buttons change the pages in **▶ Test** and in **▶ Show dashboard**?
- Add an instrument, move it, change its colour, switch its style, save under a new name.
- Create an input (e.g. a Pt100) under **+ By widget → By input** and move its value in the **Simulation** tab.
- Switch the language to Korean: are the texts understandable and correct?

If something goes wrong, please send a short description and a screenshot – and, if there is an error, the text from the black window.

## Questions and problems

| Problem | What to do |
|---|---|
| Windows warns *“Windows protected your PC”* | Click **More info → Run anyway**. The program is not digitally signed yet. |
| The browser does not open | Open your browser yourself and type `localhost:8765/config/` into the address bar. |
| I closed the black window | That stops the program. Start it again with a double-click. |
| Where are my dashboards? | In the folder **`DSSDash-Daten`** next to the program file. |
| How do I update? | Download the new file and use it instead of the old one. The folder `DSSDash-Daten` with your dashboards stays. |
| How do I remove it? | Delete the program file and the folder `DSSDash-Daten`. Nothing else was installed. |
| Is my machine affected? | No. This test version only shows simulated values and is not connected to any machine. |

## For technical readers

- The program starts a small web server that is only reachable from your own computer (`localhost:8765`), so no firewall question appears. If the data folder cannot be created next to the program, `%LOCALAPPDATA%\DSSDash` (Windows) or `~/.local/share/dssdash` (Linux) is used.
- On a machine the values come from the CAN bus (SAE J1939). The bus is **only read**; nothing is ever sent to the machine. Which message contains which value is defined in `DSSDash-Daten/signals/*.yaml`. Sensors on a CAN I/O module (current, voltage, resistance, Pt100/Pt1000, switch, pulse) can be added in the editor.
- Instruments: round gauges, rings, bars, bar groups, target-range bars, numbers with min/max, lists, trend curves, counters, fuel level with remaining time, service reminder, tilt, fault list (J1939 DM1), warning banners, and warning lamps with 21 standard symbols. Each shows normal, warning (amber), alarm (red, pulsing) and “no data” (dimmed).
- Screen sizes from 7 inch (800 × 480) to 16 inch (1920 × 720), landscape and portrait; touch buttons or keys on the edge of the screen.
- The display in the vehicle runs a separate, lightweight program that reads the same dashboard files (**Export for device** in the layout menu). It is not part of this test version.
- Version number: shown at the top left of the editor. All versions: [Releases](https://github.com/Nehemah6/DSSDash-Releases/releases).

**Known limitations:** not signed and no installer yet; on Linux start from a terminal; all values are simulated; the camera instrument is only a placeholder on the PC; English and Korean texts have not been proofread yet.

---

© 2026. Test version for evaluation only. All rights reserved; redistribution is not permitted.
