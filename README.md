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

Values from the engine (speed, coolant temperature, fuel rate, fault codes …) are already built in. Your **own sensors and switches** are wired to a **CAN input module** (I/O module). The module measures them and transmits the readings cyclically on the machine's CAN bus. DSSDash is a pure listener on the bus: it never transmits.

```mermaid
flowchart LR
    P["Pressure transmitter<br/>4–20 mA, 2-wire loop"]
    V["Pressure sensor<br/>0.5–4.5 V ratiometric, 5 V supply"]
    T["Pt100 / Pt1000<br/>2-, 3- or 4-wire"]
    F["Fuel sender / NTC<br/>resistance to ground"]
    W["Switch<br/>to ground or to +24 V"]
    Q["Pick-up / flow meter<br/>frequency, PWM, pulses"]
    M["CAN input module<br/>analogue, digital and pulse inputs"]
    E["Engine ECU and<br/>other control units"]
    D["DSSDash display<br/>listen only"]
    R1(["120 Ω"])
    R2(["120 Ω"])
    P -- "AI current" --> M
    V -- "AI voltage" --> M
    T -- "AI resistance" --> M
    F -- "AI resistance" --> M
    W -- "DI" --> M
    Q -- "FI / PI" --> M
    R1 --- BUS
    M == "CAN_H / CAN_L" ==> BUS{{"CAN bus · SAE J1939<br/>250 or 500 kbit/s"}}
    E == "CAN_H / CAN_L" ==> BUS
    BUS == "CAN_H / CAN_L" ==> D
    BUS --- R2
```

The bus is a twisted pair (CAN_H, CAN_L) with a 120 Ω terminating resistor at each end; module and display are connected with short stubs. The display must be set to the bit rate of the machine.

### Supported inputs

| Input | Signal | Conversion in DSSDash | Fault detection |
|---|---|---|---|
| Current | 4–20 mA (also 0–20 mA) | linear, e.g. 4 mA = 0 bar, 20 mA = 400 bar, or your own curve | below 3.6 mA / above 21 mA (NAMUR NE 43) → sensor fault |
| Voltage | 0.5–4.5 V, 0–5 V, 1–5 V, 0–10 V | linear or your own curve | adjustable limits, e.g. below 0.25 V / above 4.75 V |
| Resistance | fuel sender 10–180 Ω or 240–33 Ω, NTC | your own curve from the sensor data sheet (points Ω → value) | adjustable limits |
| **Pt100 / Pt1000** | resistance | built-in curve to IEC 60751, −200 … +850 °C | open circuit and short circuit → sensor fault |
| Switch | on / off, active high or active low, adjustable threshold | 0 / 1 → warning lamp | – |
| Frequency | Hz | pulses per revolution → rpm, or linear | – |
| PWM | duty cycle 0–100 % or 10–90 % | linear or your own curve | – |
| Pulse counter | pulses | pulses per unit, e.g. per litre | – |

Thermocouples (type K etc.): most modules linearise them themselves and send °C. Such a value is added like any other, without conversion.

### What the input module must be able to do

- Transmit its measured values **cyclically by itself** on the CAN bus, with 29-bit identifiers as used by J1939 (usually a manufacturer-specific message, “Proprietary B”). DSSDash does not poll the module.
- A documented data layout: which message, which bytes, which resolution (for example Pt100 in steps of 0.01 Ω, current in µA).
- For Pt100/Pt1000 it is enough if the module sends the **resistance**; DSSDash does the conversion to °C. If the module already sends °C, the value is added like a normal measured value instead.

### The path of a Pt100 reading

| Step | Example |
|---|---|
| 1. Probe at 80 °C | 130.90 Ω |
| 2. Module transmits the resistance, resolution 0.01 Ω | value `13090` in bytes 1–2 of its message |
| 3. DSSDash applies the resolution | 13090 × 0.01 = 130.90 Ω |
| 4. DSSDash applies the IEC 60751 curve | 80.0 °C |
| 5. Instrument shows the value with your warning and alarm limits | **80 °C** |

With an open or shorted sensor line the resistance is far outside the curve; the instrument then shows a sensor fault instead of a wrong temperature. If the module stops transmitting, the instrument is dimmed (“no data”) after an adjustable time.

### Setting it up in the program

No programming and no editing of files is needed; everything is entered in a form.

1. Click **+ By widget**, then **By input**, and choose the kind of input (Analogue: current, voltage, resistance, Pt100, Pt1000 · Digital: switch · Pulse: frequency, PWM, counter).
2. Under **CAN (I/O module)** enter where the module sends the value. All of it is in the module's data sheet:

   | Field | Meaning | Example |
   |---|---|---|
   | PGN | number of the message the module transmits | 65292 |
   | Source address | address of the module on the bus | 0x80 |
   | Start byte, Length (bits) | position of the value inside the message | byte 1, 16 bit |
   | Factor (under *Bit, factor, offset, timeout*) | resolution: raw value × factor = ohms, mA or V | 0.01 |

3. Enter the conversion: for current and voltage the measuring range and what it stands for (*4 mA = 0 bar, 20 mA = 400 bar*), for resistance the curve from the data sheet. For Pt100 and Pt1000 only the scale of the instrument (*Scale from / to*).
4. Choose the instrument and its style. The new value can now be used like a built-in one and changed later with **Edit input**.

This test version has no connection to a real bus, so a new input first shows “no data”. In the **Simulation** tab on the right you can set its value by hand and watch the instrument, including warning, alarm and sensor fault.

<details>
<summary>For programmers: the same input as a text file</summary>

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

## For IT staff and programmers

- The program starts a small web server that is only reachable from your own computer (`localhost:8765`), so no firewall question appears. If the data folder cannot be created next to the program, `%LOCALAPPDATA%\DSSDash` (Windows) or `~/.local/share/dssdash` (Linux) is used.
- On a machine the values come from the CAN bus (SAE J1939). The bus is **only read**; nothing is ever sent to the machine. Which message contains which value is defined in `DSSDash-Daten/signals/*.yaml`. Sensors on a CAN I/O module (current, voltage, resistance, Pt100/Pt1000, switch, pulse) can be added in the editor.
- Instruments: round gauges, rings, bars, bar groups, target-range bars, numbers with min/max, lists, trend curves, counters, fuel level with remaining time, service reminder, tilt, fault list (J1939 DM1), warning banners, and warning lamps with 21 standard symbols. Each shows normal, warning (amber), alarm (red, pulsing) and “no data” (dimmed).
- Screen sizes from 7 inch (800 × 480) to 16 inch (1920 × 720), landscape and portrait; touch buttons or keys on the edge of the screen.
- The display in the vehicle runs a separate, lightweight program that reads the same dashboard files (**Export for device** in the layout menu). It is not part of this test version.
- Version number: shown at the top left of the editor. All versions: [Releases](https://github.com/Nehemah6/DSSDash-Releases/releases).

**Known limitations:** not signed and no installer yet; on Linux start from a terminal; all values are simulated; the camera instrument is only a placeholder on the PC; English and Korean texts have not been proofread yet.

---

© 2026. Test version for evaluation only. All rights reserved; redistribution is not permitted.
