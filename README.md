<div align="center">

<img src="assets/nitrous-hero.jpg" alt="Nitrous" width="800">

### Pure hardware control for Acer Nitro laptops.
*No OEM service stack. No telemetry daemon. Just the firmware.*

**This is `@pra4u's fork` of Nitrous - version 0.24.0**, a personal build of
[jeremyaliparo/nitrous](https://github.com/jeremyaliparo/nitrous). Interface and resource-use
changes land here first; upstream remains the reference for the hardware layer.

[![Latest Release](https://img.shields.io/github/v/release/jeremyaliparo/nitrous?style=for-the-badge&logo=github&label=Download%20Latest&color=e60012&include_prereleases)](https://github.com/jeremyaliparo/nitrous/releases/latest)
[![GitHub Stars](https://img.shields.io/github/stars/jeremyaliparo/nitrous?style=for-the-badge&logo=github&label=Star%20Nitrous&color=ffb703)](https://github.com/jeremyaliparo/nitrous/stargazers)
[![Discord](https://img.shields.io/badge/Discord-Join%20Chat-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/PGWzb3mHbG)
[![Website](https://img.shields.io/badge/Website-nitrous-e60012?style=for-the-badge&logo=githubpages&logoColor=white)](https://jeremyaliparo.github.io/nitrous/)

[**Features**](#key-features) • [**Quick Start**](#quick-start) • [**Compatibility**](#compatibility) • [**Safety & Design**](#safety--non-destructive-design) • [**Troubleshooting**](#troubleshooting) • [**Build**](#building-from-source)

<br>

<p align="center">
  <a href="assets/showcase.png"><img src="assets/showcase.png" alt="Nitrous on an Acer Nitro ANV15-52: the Dashboard, GPU, Lighting and Setup tabs side by side" width="100%" /></a>
</p>

<p align="center">
  <sub><b>Dashboard</b> · <b>GPU</b> · <b>Lighting</b> · <b>Setup</b> — captured from an earlier build on a Nitro ANV15-52.</sub>
</p>

</div>

---

## Why Nitrous?

OEM control centers install heavy background service stacks, telemetry daemons, and wake your discrete GPU just to read a temperature sensor. **Nitrous** replaces all of it with a single portable executable:

- **Zero Idle dGPU Wake:** GPU telemetry is only polled while the GPU page is actively open, and sleeping (`D3`) GPUs are checked via free Windows PnP state queries so battery life is never tanked.
- **Reversible Changes:** CPU power limits, processor boost mode, and disabled Acer services are backed up before they are touched and restored with one click.
- **Portable & Lightweight:** Ships as a single framework-dependent `.exe` with silent tray boot, configurable global hotkeys, and SHA-256 verified updates.

---

## Key Features

| Subsystem | Capabilities |
| :--- | :--- |
| **Cooling** | • **Granular Fan Control:** Per-profile custom fan curves, manual control (**1% to 100%**), Auto, and Max. The FANS area draws a GPU fan in a rounded-square housing and a CPU fan in a hemispherical dome housing, each with a circular shroud ring, seven swept blades and a hub, labelled with its measured EC RPM; the CPU fan is drawn in the accent colour and the GPU fan in grey. The outer covers stay still and only the inner blades rotate. The rotors are integrated per rendered frame at the display's refresh rate (up to 240 Hz) with no timer, ease smoothly toward each new RPM reading, spin in proportion to the real RPM (3000 RPM = one turn per second, so the spin stays readable instead of strobing), brighten their ring and blades with speed, spin down smoothly to rest at zero RPM, pause while the dashboard is hidden or minimized, and stop with Visual Animations off.<br>• **Ramp Shaping:** Fans spin up instantly under load but step down gradually so short CPU bursts don't cause annoying revving.<br>• **CoolBoost:** one switch that works on Auto only: once the CPU holds about 70 °C or the GPU 65 °C (both smoothed over three polls), the fans get up to 10 % more on the CPU and 9 % on the GPU over what Auto would ask for, with the curve's ramp read 5 °C earlier so its ramp-up points arrive sooner and every target clamped to the fan's own bounds. Hysteresis is 5 °C with a six-second minimum hold, and because this chip idles at 72-73 °C a resting machine releases on load: a five-degree drop from the boost's own peak while the CPU rests, or a minute of CPU load averaging at or under 20 %, with a thirty-second re-arm so it cannot flicker on idle heat. Switching to Max or Custom pauses it while keeping the setting. It never touches a power limit or a clock, and it is not a full-speed lock - that is Max. On models whose firmware has no CoolBoost opcode this is the whole feature. <br>• **Per App Mode (SILICON GPU page):** pick a game's .exe and two drop-downs and an On/Off dot for CoolBoost say what it gets while it is open - a power mode (Eco through Turbo where supported), a fan mode (Auto, Max or Custom; Eco forces Auto) and CoolBoost on or off. All three are handed back when the app closes, and a value you change during the run stays where you put it. A meter on the card fills and then counts the seconds it has held. The CPU side of a boosted session is its own switch - see **Per App PL** below. Watched by the tray, so it works with the dashboard closed.<br>• **Curve Window Pin:** the curve editor pins beside the dashboard with a `PIN ON` / `PIN OFF` button in its top-right corner and follows the dashboard until unpinned; **Save & Apply** keeps the **Enable curve override** switch where you set it.  |
| **Power & EC** | • **Firmware Profiles:** Quiet, Balanced, Performance, Turbo, and - where the firmware lists it - **Eco**, applied directly through the EC so enforced GPU power limits follow. Eco is battery-only: the tile is hidden on AC and a saved Eco choice is clamped to Balanced; on battery the row is Eco / Quiet / Balanced, the power-mode key toggles Balanced <-> Eco, and the fans stay on Auto. The power-mode cycle follows the source: Quiet -> Balanced -> Performance -> Turbo on AC, and Balanced <-> Eco (or Balanced <-> Quiet where Eco is absent) on battery; a mode the source does not allow steps back to Balanced.<br>• **AMD Power Limits:** on an AMD CPU the POWER LIMITS card drives the three limits AMD has - **PPT** (sustained watts), **EDC** (peak amps) and **TDC** (sustained amps) - named as AMD names them rather than PL1 / PL2, driven through PawnIO the way Universal x86 Tuning Utility does. It writes the wattage to STAPM, the fast limit and the slow average together, because STT replaces the STAPM field with the fast limit on modern APUs, reads all three back from the SMU's power table, never raises a current above what the firmware reports, re-applies the saved wattage at logon and after resume even when the table cannot report current, can re-send the limits every second with **Auto-reapply** for firmware that puts its own back, and leaves a chip with no package-power messages unavailable. An **On / Off** toggle in the card's header is a master switch: off means Nitrous never writes the CPU's limits at all, for machines where ThrottleStop manages them.<br>• **CPU Tuning:** Per-profile CPU min/max limits and processor boost modes with automatic baseline backup and restore.<br>• **Per App PL:** hold the CPU at tight caps all day and let a picked app lift them back to the machine's own stock pair while it runs - battery-life limits with no performance tax in the game. On AMD the card uses the chip's **PPT**, **EDC** and **TDC** - the same three limits as the POWER LIMITS card - and Auto-reapply keeps that boost's triple in force while the app runs.<br>• **Battery Health:** Battery charge limiter, USB power delivery while the laptop is powered off, and a **Battery Calibration** card on Setup where the controller supports it - the pack drains to empty and charges back once to relearn its capacity, needs the adapter connected and the machine left alone for several hours, and can be stopped from the same card.<br>• **AC/DC Memory:** Optional separate power and fan modes for AC and battery, applied when the charger changes.<br> **Whisper Mode:** the NVIDIA Whisper Mode request follows Quiet and Eco only - releasing it no longer goes stale across the tray and dashboard, and the dashboard indicator is shown only in those two modes when it is actually requested.<br>**CPU Telemetry Table:** the CPU side of SILICON shows processor name, thread/vendor state, architecture badge, temperature, fan speed, a 60-second CPU load graph and family/model/status lines from existing EC and Windows samples, never waking the dGPU. The processor name wraps so the full CPU name is readable instead of being clipped. |
| **GPU** | • **Live Card:** name, model generation and driver state, core and memory clocks, power draw graphed over the last 2 / 5 / 15 minutes against the enforced cap, then load, VRAM and temperature with the thermal target and whatever is capping the clock right now.<br>• **Clock Offsets:** Core and memory frequency offsets with live clocks, utilization, and thermal readouts. **Tuning follows the GPU card, not the power mode:** offsets are saved under the profile that last applied them, and switching power modes no longer re-writes the clocks. Startup, resume and the watchdog keep re-asserting that tuning profile; APPLY/RESET on the GPU card, or turning clock management on, records it.<br>• **Opt-In Ownership:** Clock writes are **off by default** so external tools (like MSI Afterburner) are never overwritten unexpectedly. When enabled, a background watchdog automatically repairs driver clock drift.<br>• **Vendor Tools:** Opens the NVIDIA App, or the Control Panel where that is what is installed, from the GPU page or **Ctrl + Alt + N**. |
| **Display** | • **Dynamic Refresh Rate:** Switch to any refresh rate the display advertises - per monitor when more than one is attached, with the list taken from the monitor's own EDID timings and each display keeping its own rate. `Auto` uses your chosen rate on AC and 60 Hz on battery.<br>• **LCD Overdrive:** Panel response overdrive where the display reports support for it. |
| **Sound** | • **Acer TrueHarmony:** the DTS APO4 preset - Off, Music, Voice, Movies, Strategy, RPG, Shooter, Custom Audio and Automatic - driven through the DTS controller and kept on the output in use, so a preset never moves between speakers, headphones and external. The card names the device instead when Windows is playing somewhere DTS cannot reach. |
| **Lighting** | • **KB Breathe Light Modes:** Pulse, Sound Sync #1 (Vibe) and #2 (Beat), Fade out, Custom and Typing, all stepping the firmware's five brightness levels - the timed modes at five speeds or a per-step delay - with two hotkeys to cycle and start/stop them. Pulse breathes 0-1-2-3-4 and back, topping out at the power mode's own ceiling - Quiet 25%, Balanced 50%, Performance 75%, Turbo 100%. **Typing** steps its own sequence (default 1-2-3-4-3-2, set in its Sequence box) on every physical key press, glows for at most half a second - releasing the key drops it to 0 immediately, and a held key also goes dark after the window; a low-level hook in the tray counts the presses, and the same single loop still writes them. A power-mode or charger event takes the keys from Sound Sync, walks up one step at a time, holds, then hands them back, and the tray owns the only loop that writes them.<br>• **TOTAL LIGHTNING CONTROL:** Global and Area presets — four per-zone colours or one effect across all zones, with brightness and speed, driven through the keyboard's own HID controller.<br>• **Screen & Sound Sync:** Follow the screen's colours, run the active effect on the audio, or combine screen colours with an audio beat - with four-band Spectrum, bass Beat, the Vibe five-step engine, saturation and a silence floor.<br>• **Cover Logo:** The lid logo is driven too, with Static, Breathing and Neon effects and five speed steps.<br>• **Mode Flash:** The keyboard acknowledges a power-profile change in the mode's colour, as the OEM software does.<br>• **Fit to Hardware:** Single-colour keyboards get one Colour chip instead of four dead zones, and a model with no reachable controller gets no LIGHT tab at all. |
| **Appearance** | • **Accent:** Seven curated colours, `Auto` (follow Windows), or any custom colour - contrast-checked so a pick cannot make a label unreadable.<br>• **Backgrounds:** Five window presets - Midnight, Black, Graphite, Slate and Navy - each rebuilding the card, hover, border and toggle shades around the window colour.<br>• **Sections:** The card surface set on its own, so panels can stay grey on a black window or go darker still, with the edges derived from the chosen colour.<br>• **Font:** The UI font is picked from the families your PC actually has, code faces included; a font that is not installed is never offered, so a choice always applies.<br>**Corners & Motion:** **Corners** (Rounded, Soft or Square) applies app-wide through shared radius resources - outer frame, cards, inputs, dynamic swatches, scene cards and the curve editor - and buttons, toggles, checkboxes, nav tabs, dropdowns and title-bar controls use short hover, press and checked animations.<br>**Visual Animations:** a Setup toggle turns every animation off at once without a restart - smooth scrolling snaps, hover, press, toggle, nav, fog fill, page swipe and accent-rule sweep, chart motion (graphs switch to straight jagged segments without fills), dropdown slide and the tray toast animation all settle immediately when off. Page switches slide the new page in from the direction of travel and sweep the header accent rule left to right; the SETUP cogwheel rolls a full turn on hover while the other tabs keep their short pop/wiggle.<br>**In-App Wallpaper:** choose a PNG, JPG, BMP or GIF stored only in Nitrous's data folder (`%LOCALAPPDATA%\Nitrous\wallpapers`) to show behind the dashboard with translucent cards, removable in Setup; the Windows wallpaper is never changed.<br>**Selected Buttons:** the underline is replaced by a soft fog-like accent bloom that fills from the click point inside the rounded button and settles into a subtle 16% wash under a full-accent border, with no enlarging rectangle, hover shift or glow box.<br>**Dashboard & Setup Polish:** the Nitrous version hero card stays on DASH only, and the unused CoolBoost calibration card is gone. |
| **System & App** | • **Stats Box:** an always-on-top line of readings in a rounded pill - live FPS, 1% lows, Min FPS, Average FPS, Max FPS, 0.1% lows and Frametime read directly from Windows Event Tracing for the foreground app's DirectX 9/11/12 presents (no RTSS, no injected DLL, foreground only), plus CPU and GPU temperature, CPU package power, CPU clock, GPU power (TGP), GPU clock, RAM and VRAM. Its look (solid, transparent, shadow, text only), its corner (nine placements), its refresh interval (1s, 3s, 5s or 10s) and each value are chosen under **Setup -> STATS OVERLAY**; it starts with the FPS rows and CPU/GPU temperature and power, and earlier saved field lists get the new FPS rows enabled once. It is toggled by its own global hotkey (**Ctrl + Alt + O**) and nothing is sampled while it is closed; open, the ETW session runs only when an FPS row is enabled and QPC-timestamped frames are pushed from the consumer callback at up to 10 Hz independent of the sensor refresh interval with no polling loop, the foreground process is checked from the callback on a short throttle with no global hook so switching to or away from a game updates immediately, the sensor sampler skips disabled sources and no sensor timer runs when only FPS rows are enabled, it reuses the EC telemetry the fan engine already reads, re-asserts topmost so it does not vanish over fullscreen apps, reuses its token buffers, measurement arrays and pill path, and repaints only when a number, look or screen work area changes. The overlay adds no DLL injection, process memory access or global hooks.<br>• **Smooth Graphs:** the taller, zoomed main temperature graph and GPU power and CPU load graphs on SILICON draw thicker smooth monotone curves with a soft fill and glide left on the compositor between two-second samples, with no fade. Each series keeps one extra sample just past the left edge, so history slides out of the left edge exactly as smoothly as new samples enter on the right with no cut or jump when the history fills; CPU load gets a causal 0.35 EMA pass so its noisy samples stay smooth while older points stay put, the CPU graph glides too, and the power graph eases its vertical scale over 420 ms when a new peak changes the ceiling. Hovering any graph shows a vertical rule, dots on the lines and a readout with the sample's clock time, relative age and temperature, watts or usage at the pointer, and follows the curve during the glide. With Visual Animations off the curves become straight, jagged segments with no fill and new samples and scale changes jump to their final positions; no per-frame callbacks or timer-driven redraws.<br>• **Scenes:** the **SCENES** tab applies a saved bundle of power mode, fan mode, CoolBoost, CPU boost and power limits (with clamp on/off), GPU clock offsets (when Nitrous manages GPU clocks, never waking a sleeping dGPU) and a DTS TrueHarmony audio preset in one click - each part can be left unchanged, and there are three seeded cards plus NEW SCENE for up to 24 named scenes - with no extra timer; the tray carries out the stored request and records the active scene. The open bottom-rail tab highlights only its icon and label, and **DASH / SILICON / LIGHT / SCENES** give a slight one-shot Argus-style pop and rotation wiggle on hover that settles back to rest while **SETUP** rolls its cogwheel; Visual Animations off leaves the tabs still. Right-clicking the tray icon has **Power Mode** and **Fan Mode** submenus with the active choice checked for quick switching without opening the dashboard.<br>- **Smooth Scrolling:** mouse-wheel scrolling eases to its target with exponential damping instead of stepping, on every page including over text boxes, and with Windows animations off; high-resolution wheels and touchpads scale by their reported delta, the dashboard renders in hardware so it stays fluid, and no work runs while idle; with Visual Animations off a wheel notch snaps straight to its target.<br>• **Keep Awake:** the coffee toggle in the title bar holds a Windows execution-state request so the machine and screen stay awake - no timer, no service, and the tray keeps holding it after the dashboard is closed.<br>• **OEM Service Disabler:** One-click disable (and exact restore) of stock Acer background services.<br>• **Hardware Diagnostics:** Built-in redacted diagnostic bundler and read-only EC probe for comparing unsupported Nitro models.<br>**Corner Placement:** the dashboard opens 10 px into the work-area corner like G-Helper's tray flyout (top corner with a top taskbar), the tray snaps it back on open, and the tray menu has rounded corners.<br>**Startup Task Safety:** the `Nitrous` logon task is only written when the `Start with Windows` toggle is clicked; launching Nitrous or moving the exe never silently re-points it in the background. |

---

### Per App PL - variable CPU limits: the battery fix that costs you nothing

Nitrous can hold the CPU down at tight caps like **34 W sustained / 40 W burst** all day — that is the setting that keeps the machine cool, quiet and off the charger for hours — but those same caps are exactly what would wreck your frames the moment you launch a game. So Nitrous watches for the apps you pick and gets out of the way at precisely the right instant: open one and it writes the machine's own stock pair straight into MSR `0x610` — **55 W sustained / 115 W burst** on an ANV15-52, decoded from the value that register held before Nitrous ever wrote it — and the second that app closes, your tight limits snap right back. No reboot, no ThrottleStop, no kernel driver, no per-game profile juggling: aggressive everyday limits for battery and thermals, full stock power the moment it matters, and nothing left stretched afterwards. The clamp bit and the rest of the register are never touched, and the tray does the watching, so it keeps working with the dashboard closed.

**How to use it:**

1. On the **POWER LIMITS** card, set the caps you actually want day to day (say **34 W / 40 W**) and press **APPLY**.
2. On the **PER APP PL** card, turn the switch on and add the game's `.exe`.
3. Leave `PL1 · while boosted` and `PL2 · while boosted` on **STOCK** - or pick your own pair if the game wants something else (45 / 90 W, for example). On AMD the rows are `PPT · while boosted` in watts plus `EDC` and `TDC · while boosted` in amps.
4. Play. The card's **CPU VARIABLE PL** row reads `55 / 115 W · stock, until the app closes` while the game runs, and flips back to your own numbers the moment it exits.

> [!IMPORTANT]
> Close ThrottleStop first: both tools write MSR `0x610`, and two writers to the same register fight over it. If you want ThrottleStop to own the limits instead, set the **POWER LIMITS** card's **On / Off** switch to **Off**: Nitrous then writes nothing - no APPLY, no re-apply at logon or after resume, no Auto-reapply and no Per app PL - and RESTORE remains available to put the factory pair back.

---

## Quick Start

### 1. Check Requirements

| Component | Requirement |
| :--- | :--- |
| **OS** | Windows 10 or Windows 11 (x64) |
| **Runtime** | [**.NET 10 Desktop Runtime (x64)**](https://dotnet.microsoft.com/download/dotnet/10.0) *(Required — the app will not start without it)* |
| **Privileges** | Administrator (requested automatically via app manifest) |
| **Hardware** | Acer Nitro laptop with the gaming WMI interface (probed at startup; 2019 models confirmed) |

### 2. Download & Verify

Nitrous is completely portable and requires no installer.

1. Download `Nitrous.exe` and `SHA256SUMS` from the [**Releases**](https://github.com/jeremyaliparo/nitrous/releases) page.
2. *(Recommended)* Verify the executable checksum in PowerShell against `SHA256SUMS` or `Nitrous.exe.sha256`:
   ```powershell
   Get-FileHash .\Nitrous.exe -Algorithm SHA256
   ```
3. Move `Nitrous.exe` to a permanent folder (e.g., `C:\Tools\Nitrous`) and launch it.

> [!TIP]
> Nitrous runs silently in your system tray. Click the tray icon or press your dashboard hotkey (**Ctrl + Home** by default, rebindable on the Setup page) to summon the dashboard: it opens tucked 10 px into the work-area corner (the top corner when the taskbar is on top), like G-Helper's tray flyout, and opening it from the tray snaps it back there. The tray menu is rounded too. Starting Nitrous again while it is running also opens the dashboard. Configure AC/battery automation rules under **Setup**. The **coffee** toggle beside the title bar's close button keeps the machine and screen awake while it is on.

---

## Compatibility

Designed for Acer Nitro laptops that expose the gaming WMI classes and, on some models, an embedded-controller HID interface. The year does not decide it: a 2019 AN517-51 runs Nitrous the same way a 2025 16S does, and a feature the firmware does not answer simply stays hidden.

**Confirmed Models:**
- **Acer Nitro 5** (`AN517-51`, 2019)
- **Acer Nitro 16S** (`AN16S-61`)
- **Acer Nitro V 15** (`ANV15-41`<!--, `ANV15-52` — *Thanks [@Baymax0251](https://github.com/Baymax0251) for testing!* -->)

> [!NOTE]
> **Unlisted models work out of the box** if they follow the same Acer protocol—nothing is hardcoded to a model string. Nitrous inspects your SMBIOS tables, available WMI methods, and EC HID interfaces at startup, enabling every control your firmware supports and removing what it doesn't: no operating-mode channel means no POWER section, no fan write methods means no FANS section, and a CPU with no limit route at all (an unknown vendor, or a Ryzen part whose SMU has no package-power messages) means no POWER LIMITS or PER APP PL card - while on a supported Ryzen a missing PawnIO keeps the card visible, named PPT / EDC / TDC, with the reason in its status line and its controls disabled. Their entries disappear from the dashboard-card list as well, so nothing offers a switch for a section that cannot exist. If a feature you expect is missing, run **Setup → Diagnostics → EC PROBE** and open an issue.

---

## Safety & Non-Destructive Design

> [!CAUTION]
> Nitrous writes directly to your Embedded Controller (EC) firmware and GPU driver. It is an unofficial project not affiliated with Acer—use it at your own risk.

Nitrous is engineered so that every system change is clamped, isolated, or backed up before a single byte is written:

- **Hard Fan Floor (1%):** Manual speeds and custom curves are strictly clamped to a minimum of **1%** in both the UI and the WMI layer so stale registry values can never zero-out your fans.
- **CPU Limit Backups:** Original AC/DC min/max processor states are backed up in `HKCU\Software\Nitrous` (`CpuPowerBackup_<scheme>_{AC|DC}_{Min|Max}`) and restored on exit or recovery from an abrupt crash. Do not delete these keys while CPU limits are active. A backup whose power scheme has since been deleted is discarded automatically on the next restore (one log line says so) instead of failing on every exit.
- **Processor Boost Backups:** Backed up under `CpuBoostBackup_<scheme>_{AC|DC}` (deleted-scheme backups are discarded the same way). Since boost mode is a persistent preference, it stays active across reboots—use **Setup → Processor Boost Mode → RESTORE** to revert to Windows defaults.
- **Acer Service Snapshots:** Disabling OEM services is strictly opt-in. Before stopping anything, Nitrous snapshots the exact start types, delayed-auto flags, and running states to `%LOCALAPPDATA%\Nitrous\acer-services-backup.json`. Use **Setup → Acer Background Services → RESTORE** to revert. *(Note: Services already disabled prior to using Nitrous have no baseline and will not be touched).*
- **Opt-In GPU Clock Ownership:** **Nitrous manages GPU clocks** is **OFF by default** (including across updates).
  - *When OFF:* Nitrous is strictly read-only. Startup, profile switches, hotkeys, AC/DC transitions, resume, the 30-second watchdog, APPLY, and RESET perform zero GPU writes. Turning the switch off never writes on its own, though it will offer to clear offsets previously applied by Nitrous.
  - *When ON:* Saved per-profile P0 core/memory deltas (`0/0` = stock) are applied, verified, and maintained by the watchdog. Because Nitrous writes only P0 clock deltas and never voltage, it cannot preserve an external MSI Afterburner voltage/frequency curve—**run only one clock manager at a time**.
- **Honest Battery Telemetry:** The wattage indicator next to the power pill shows the live Windows battery charge/discharge rate, never a fabricated adapter wattage rating.

---

## Troubleshooting

<details>
<summary><b>CPU temperature sits at 25 °C or never moves</b></summary>

- On the ANV15-52 the EC CPU sensor (AcerGamingFunction 0x0101) answers a fixed 25 °C whatever the load, while the GPU sensor and both fan tachometers on the same interface are correct. The CPU tile, the graph and the peak footer read the EC value (the one Acer's software shows) and fall back to the CPU package sensor (IA32_PACKAGE_THERM_STATUS, MSR 0x1B1) through the PawnIO IntelMSR module when the EC value is missing or is that fixed 25 °C. The fan curve and CoolBoost read the package sensor where it is available, because those decisions must follow the die. A log line at startup says when the package sensor is in use.
</details>

<details>
<summary><b>GPU offsets keep resetting to 0</b></summary>

- Ensure the background tray process is running (the clock watchdog lives in the tray process).
- Verify **Nitrous manages GPU clocks** is turned **ON** on the GPU page.
- Check `%LOCALAPPDATA%\Nitrous\logs\nitrous.log` for `GPU OC`, `NVAPI`, or `NVML` warnings. Every write logs its trigger (`startup`, `watchdog`, `apply`, `reset`, `enable`) along with old and new offsets.
- **Note on sleeping GPUs:** A dGPU in `D3` sleep cannot be read or written. Nitrous checks the Windows PnP power state without waking the card and skips polling until the GPU wakes up, preventing false `0` overwrites.
- If another utility resets the P0 state, the Nitrous watchdog repairs it within 30 seconds.
</details>

<details>
<summary><b>MSI Afterburner sliders or mV curve reset when Nitrous starts</b></summary>

- Nitrous and Afterburner must not manage clocks simultaneously. Either turn **Nitrous manages GPU clocks** **OFF** in Nitrous, or zero out Afterburner's Core/Memory sliders and let Nitrous handle per-profile offsets.
- Nitrous writes a sparse P0 packet with `0` base-voltage entries, which replaces the driver's active P0 override and drops custom voltage/frequency curves.
- If an external voltage curve is present, `gpu.json` and the log flag `voltageOverridesDetected` to aid bug reporting.
</details>

<details>
<summary><b>Fans are not following my custom curve</b></summary>

- Custom curves only execute when the fan mode is set to **Custom/Medium** and curve mode is toggled on.
- Confirm Nitrous is running with Administrator privileges and your laptop exposes `AcerGamingFunction`.
- Check the log for WMI write failures; if a write fails, the engine automatically retries on the next 2-second tick.
</details>

<details>
<summary><b>Acer hotkeys or lighting stopped working</b></summary>

- Open **Setup → Acer Background Services** and click **RESTORE** to re-enable and restart the OEM services.
- If the status shows *already disabled; no Nitrous backup to restore*, the services were disabled outside of Nitrous—re-enable them via Windows Services (`services.msc`).
- If a restore is only partially successful, `%LOCALAPPDATA%\Nitrous\acer-services-backup.json` is retained so you can retry.
</details>

<details>
<summary><b>CPU min/max values look wrong or Boost Mode names differ</b></summary>

- **CPU Min/Max:** Nitrous restores the exact baseline captured before it modified your power scheme (not a hardcoded `5%/100%`). To reset manually, toggle the CPU power feature off, wait for the log confirmation, and exit Nitrous.
- **Boost Modes:** Available modes are queried directly from the active Windows power plan and system firmware, falling back to standard documented modes if Windows exposes none. Click **RESTORE** to return to your original AC/DC boost settings.
</details>

<details>
<summary><b>A control is greyed out / disabled</b></summary>

Nitrous disables controls when your firmware does not respond to them rather than failing silently. Hover over any disabled control to see the exact reason:
- **Keyboard Zones:** Requires a 4-zone RGB keyboard; single-colour models get one Colour chip instead.
- **LIGHT page:** A model with no reachable keyboard-lighting controller gets no tab at all. Its Fn keys may still change the backlight, but no user-mode interface exposes that.
- **Cover Logo:** Confirmed once with a test colour on the first visit. If the lid's "N" did not light up, the effect controls are replaced by an explanation and nothing further is written to that device.
- **Keyboard Auto-Off:** Requires the embedded-controller interface and now lives in **Setup → KEYBOARD**. On models without it Nitrous cannot reach the setting, even where the OEM software still offers it.
- **USB Charging While Off:** Requires an Acer WMI class that is only partially implemented on certain BIOS versions.
- **CoolBoost:** On firmware whose APGeAction function 7 is CoolBoost the switch drives that firmware feature. Everywhere else - including models that use function 7 for the power mode - it offers the fork's software CoolBoost instead: extra fan on Auto only, a tenth on the CPU fan and nine percent on the GPU fan once the CPU holds 70 °C or the GPU 65 °C, released 5 °C under each trigger after a six-second minimum hold, or once the chip rests - a 5 °C drop from its own peak with the CPU idle, or a minute of CPU load averaging at or under 20 % - so the card is never hidden just because the opcode is missing.

**LCD Overdrive** is the exception: it is a panel property, so where the display reports no support the control is hidden entirely rather than greyed out, and the refresh list fills the row.
</details>

<details>
<summary><b>Auto-update says "manual download required"</b></summary>

- The release did not publish a GitHub asset digest or checksum file. Visit the Releases page and download the update manually after checking the hash.
</details>

### Reporting Bugs & Diagnostics

If you encounter a bug or unsupported hardware control, attach a diagnostic bundle to your GitHub issue:

1. Open **Setup → Diagnostics** and click **Export Diagnostics**.
2. Nitrous saves a redacted ZIP to `%LOCALAPPDATA%\Nitrous\diagnostics` and highlights it in File Explorer.
3. Attach `Nitrous-Diagnostics-*.zip` to your issue.

> [!NOTE]
> **Privacy First:** Nothing is uploaded automatically. Usernames, machine names, user-profile paths, SIDs, emails, and IP/MAC addresses are scrubbed before the ZIP is created, and BIOS, motherboard and memory serial numbers plus system UUIDs are never collected at all. You can inspect `summary.txt` and `errors.txt` inside the archive before sharing.

### File & Registry Locations

| Path | Description |
| :--- | :--- |
| `%LOCALAPPDATA%\Nitrous\logs\nitrous.log` | Application logs (rotated at 1 MB, up to 3 archives; tagged by process role and PID). |
| `%LOCALAPPDATA%\Nitrous\diagnostics` | Exported diagnostic ZIP bundles. |
| `%LOCALAPPDATA%\Nitrous\acer-services-backup.json` | Snapshot of original Acer service start types and running states. |
| `HKCU\Software\Nitrous` | User preferences plus CPU power and boost baseline backups. |

---

## Building From Source

Requires the **.NET SDK 10.0.400** or newer on Windows (pinned via `global.json` with `rollForward: latestFeature`).

```powershell
# Restore and build Release
dotnet restore app/Nitrous.csproj
dotnet build app/Nitrous.csproj -c Release

# Publish a framework-dependent single-file executable
dotnet publish app/Nitrous.csproj `
  -c Release `
  -r win-x64 `
  --self-contained false `
  -p:PublishSingleFile=true `
  -p:DebugType=none `
  -p:DebugSymbols=false `
  -o dist
```

Visual Studio users can also publish directly using `app/Properties/PublishProfiles/win-x64.pubxml`.

<details>
<summary><b>Release Architecture & Auto-Updater Verification</b></summary>

> [!WARNING]
> `Nitrous.exe` is **not code-signed**. Always download from official GitHub Releases and verify the SHA-256 hash.

The release workflow supports both `MAJOR.MINOR.PATCH` and `vMAJOR.MINOR.PATCH` tags (numeric tags are used starting with `0.8.1` for backward compatibility with `0.7.2`'s `Version.TryParse` updater) and publishes `Nitrous.exe`, `SHA256SUMS`, and `Nitrous.exe.sha256`.

Before replacing the executable during an auto-update, Nitrous enforces a strict verification pipeline:
1. Queries the latest GitHub release for a `sha256:<hex>` asset digest.
2. Falls back to downloading and parsing `Nitrous.exe.sha256` or `SHA256SUMS` from the release assets.
3. Refuses the automatic update and prompts for manual download if neither checksum source is present.
4. Validates that the downloaded binary is a valid PE image, matches a plausible file size, and passes the SHA-256 check before renaming the active binary to `Nitrous.exe.old` and spawning the updated process with `--updated` (rolling back automatically if replacement fails).
</details>

---

## Licence

Nitrous is MIT licensed. Third-party components — the LGPL-3.0 NVIDIA API wrapper it ships, its
.NET dependencies and the site's fonts — are listed with their licence texts in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

<div align="center">
<sub>Unofficial open-source utility. Not affiliated with or endorsed by Acer Inc. Use at your own risk.</sub>
</div>
