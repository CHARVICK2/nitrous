# Changelog

All notable changes to Nitrous are documented here. The GitHub release for a version is published from the matching section of this file.

## 0.24.0 - 2026-12-21

### Power limits

- **PL2 updates while the slider moves.** The PL2 readout did not refresh when the wattage changed, so dragging the PL2 slider left the number stale; changing the value now raises the text update immediately, matching PL1.

### Whisper Mode

- **Whisper Mode stays in step with the power mode.** The tray and dashboard run as separate processes, and a per-process cache could skip releasing the NVIDIA driver request, leaving `WhisperActive` stuck on and the indicator showing on every mode. Releasing or requesting now also checks the saved state, and the dashboard only shows the indicator when the active mode is Quiet or Eco and the flag is on.

### Scrolling

- **Every wheel scroll eases.** The smooth-scroll handler no longer falls back to the stock 48 px snap over text boxes (the LIGHT page's hotkey and hex fields sit in its lower half): it walks past non-scrolling inner text-box and combo-box scroll viewers to the page's own, ignores layout-driven ScrollChanged events that used to cancel the glide, and re-clamps its target to the live scrollable range each frame. With Visual Animations off a wheel notch snaps straight to its target instead of easing.

### Appearance

- **Selected action buttons fill with a soft fog bloom from the click point.** The underline is removed. A soft-edged radial accent wash blooms out from where the mouse clicked behind the button face, clipped inside its rounded corners, so there is no enlarging rectangle or box outline; it settles into a uniform 16% accent fill while the selected border becomes full-strength accent so it pops against the softer inner surface. Hover no longer shifts the button by a pixel or adds a blurred glow box around the selected tile.
- **Visual Animations switch.** Setup -> Appearance has a `Visual Animations` toggle (saved as `VisualAnimations`, on by default). Turning it off disables every animation in the app without a restart: smooth wheel scrolling snaps straight to the target, hover, press, toggle, checkbox, radio and nav motion jump to their final state, the action fog fill appears instantly, page fades and chart motion are cancelled, dropdown popups do not slide and the tray toast skips its fade and slide.
- **In-app dashboard wallpaper.** Setup -> Wallpaper lets you choose a PNG, JPG, BMP or GIF stored inside Nitrous's own data folder (`%LOCALAPPDATA%\Nitrous\wallpapers`) and paints it behind the dashboard, with translucent card surfaces so it shows through; REMOVE clears it. The Windows wallpaper is never read or changed.
- **Encoding damage repaired.** Corrupted separators and dashes in the dashboard title, monitor list, sound/display tooltips and diagnostics text, and the curve editor's close glyph, now render correctly.
- **Tab hover wiggle and SETUP cog roll.** Hovering **DASH / SILICON / LIGHT / SCENES** plays a short one-shot Argus-style pop with a slight rotation wiggle (320 ms) and settles back to rest instead of staying zoomed at 1.12x; hovering **SETUP** rolls its cogwheel a full turn instead. Visual Animations off leaves the tabs still.
- **Page swipe transitions.** Switching pages slides the new page in from the side it came from (200 ms ease-out) and sweeps the header accent rule left to right (220 ms); both are one-shot compositor animations and snap when Visual Animations is off.

### Graphs

- **Argus-style live graphs.** The main temperature graph and the GPU power and CPU load graphs on SILICON are taller and zoomed with thicker lines and a soft translucent fill. Every graph slides smoothly across its full width with no fade: each series keeps one extra sample just past the left edge and glides the whole history left by one two-second step, so history leaves the left edge exactly as smoothly as new samples enter on the right, with no cut or jump when the history fills. CPU load gets a causal 0.35 EMA pass before the curve is drawn so its noisy two-second samples stay smooth without older points shifting while the chart glides. Hovering any graph shows a vertical rule, a dot on each line and a readout with the sample's clock time, relative age and temperature, watts or usage at the pointer, and follows the curve during the glide. With Visual Animations off the curves are straight, jagged segments with no fill and no glide.

### Fan curve window

- **Pinned beside the dashboard.** The curve editor has a `PIN ON` / `PIN OFF` button in its top-right corner (saved as `FanCurvePinned`, on by default). While pinned the title bar cannot drag it and it follows the dashboard's moves and resizes, snapping to the left, or right when the left side has no room; unpinning frees it again.
- **Saving respects Enable curve override.** Pressing Save & Apply no longer turns the override switch back on: the saved value of the switch is kept, while saving still selects the custom fan profile.

### Stats box

- **Leaner redraws.** The overlay keeps its token list, measurement widths, signature builder, pill path and fill brushes between samples instead of rebuilding them each tick, and the screen's work area is part of the repaint key so taskbar or resolution changes still move the pill even when no reading changed.
- **DirectX FPS over ETW.** Setup -> STATS OVERLAY adds **FPS**, **1% lows**, **Min FPS**, **Average FPS**, **Max FPS**, **0.1% lows** and **Frametime**, captured directly from Windows Event Tracing for the foreground app's DirectX 9/11/12 present-start events (Microsoft-Windows-D3D9 and Microsoft-Windows-DXGI). No RTSS, no injected DLL, no global hooks and no polling loop: the real-time ETW session exists only while the box is visible with an FPS row enabled, frames are timestamped with QPC and pushed from the ETW consumer callback at up to 10 Hz independent of the sensor refresh interval, and the foreground process is checked from the callback on a short throttle (no WinEvent hook) so switching to or away from a game updates immediately. Saved field choices from before this build get the new FPS rows enabled once.
- **Only enabled sensors are read.** The sampler skips the EC, NVML, RAM and MSR reads whose values are switched off, and the overlay still samples only on its chosen interval while visible; with only FPS rows enabled no sensor timer runs at all.
- **No anti-cheat surface added.** The overlay uses standard Windows ETW tracing and a layered click-through window; it does not inject DLLs, open other processes, read process memory or install global hooks.

### Dashboard and Setup

- **The Nitrous hero card appears only on DASH.** Removed the duplicate version banner from SETUP, GPU, CPU and LIGHT; DASH keeps the version and tagline card.
- **CoolBoost calibration removed.** Setup no longer shows the COOLING calibration card and toggling CoolBoost Auto on never starts a sweep. Software CoolBoost keeps its fixed 45% / 4,900 RPM noise line and 90% ceiling, and the old `CoolBoostKneePercent`, `CoolBoostCalibrationRpmCurve` and `CoolBoostCalibrationSummary` keys are deleted at engine start.

### Scenes

- **Tray quick choices.** Right-clicking the tray icon now has **Power Mode** and **Fan Mode** submenus with the active choice checked; power modes follow the AC/battery allowed list, fan modes offer Auto, Max and Custom (disabled while Eco locks fans), and picking one applies it with the same OSD and saved settings as the hotkeys.
- **Scenes are full bundles.** The editor now supports leaving the power mode or fan mode unchanged and adds optional CoolBoost, CPU boost mode, CPU power limits with clamp on/off (PL1/PL2 watts on Intel; PPT watts, EDC and TDC amps on AMD), GPU core/memory offsets, and a DTS TrueHarmony audio preset. New scenes default to Balanced + Auto fans with the optional parts off.
- **The tray applies every part.** Scene apply now runs CPU boost and power-limit writes (respecting the POWER LIMITS master switch and the saved clamp choice), saves and applies GPU offsets only when Nitrous manages GPU clocks and without waking a sleeping dGPU, switches the audio preset, then still applies power mode, CoolBoost and fans with the existing ramp resets. `CpuPlClamp` is saved per scene and shown in its summary; the unused GPU thermal/clock fields no longer appear in summaries or diagnostics claims.

### Cooling

- **Best Fan-Curve Finder removed.** The `FIND BEST CURVE` and `BEST AUTO CURVE` buttons, the sweep code and its fan lease are gone; the curve editor keeps its manual waypoints, Reset to Defaults and Save & Apply.
- **Animated fan rotors.** The FANS area draws a GPU fan in a rounded-square housing and a CPU fan in a hemispherical dome housing (both with a small side tab and no screw-hole cage), each with a circular shroud ring, seven swept blades and a hub, labelled with its measured EC RPM. The CPU fan is drawn in the accent colour and the GPU fan in grey. The outer covers stay still and only the inner blades rotate. The rotors are integrated per rendered frame on `CompositionTarget.Rendering`, so they run at the display's refresh rate (up to 240 Hz) with no timer; the displayed RPM eases toward each new telemetry reading so speed changes ramp smoothly, the spin is proportional to the real RPM (3000 RPM reads as one turn per second so the motion stays readable instead of strobing), and ring and blade brightness rise with speed. A zero reading spins the rotor down smoothly and stops it, the loop pauses while the dashboard is hidden or minimized, and Visual Animations off resets the rotors to rest. Auto, Max and Custom sit below the rotors, and the Custom card keeps the CPU and GPU % sliders, UNIFIED and the FAN CURVE button.
- **Dashboard stays put on focus loss.** The dashboard no longer minimizes itself to the tray when another window takes focus; it only closes to the tray when its close button is pressed.

### Silicon

- **CPU telemetry table.** The CPU side of SILICON now mirrors the GPU card: processor name, threads/vendor state, architecture badge, temperature and fan speed, CPU load with a 60-second usage graph, and family/model/status lines. It reads the existing Acer EC and Windows CPU-time samples, never wakes the dGPU, and updates in both Celsius and Fahrenheit. The processor name wraps to show the full CPU name instead of trimming it with an ellipsis.

### Startup

- **No silent scheduled-task rewrite at launch.** The tray no longer re-points the existing `Nitrous` logon task at the running executable every time it starts, which antivirus behavior heuristics could flag as persistence (`Behavior:Win32/Persistence.A!ml`). The startup task is only created, updated or removed when the `Start with Windows` toggle is used, and moving the exe no longer changes the task in the background.

### Build

- **This build names itself 0.24.0**, and the clean source folder is refreshed as `Nitrous-0.24.0-source`. The DirectX FPS capture uses only the built-in Windows ETW APIs - no package was added.

## 0.23.0 - 2026-12-20

### Stats box

- **A line of stats stays on top while you play.** One rounded pill with the readings side by side - CPU and GPU temperature, power and clock, RAM and VRAM - drawn from the sensors Nitrous already reads: the EC for CPU and GPU temperature, NVML for GPU power, clock and VRAM, the RAPL package counter for CPU power, `IA32_PERF_STATUS` for CPU clock, and the memory status for RAM. It is closed until its hotkey is pressed (**Ctrl + Alt + O** by default) and the same key closes it. Nothing is sampled while it is hidden, so it costs nothing at idle; while it is open the timer runs at the chosen refresh interval, reuses the EC reading the fan engine already takes instead of asking the EC again, keeps its fonts, brushes and layered surface between samples, and only repaints when a shown value or look changes. Topmost is re-asserted when the pill is shown, becomes visible, finishes a paint, and when a sample finds nothing to repaint, so a fullscreen app or desktop switch cannot leave it hidden behind other windows. It starts with CPU temperature and power and GPU temperature and power, and Setup can add CPU/GPU clock, RAM and VRAM.
- **FPS rows are removed.** The FPS, AVG, MIN, MAX and 1% low readings, the RivaTuner shared-memory reader and the DXGI frame fallback are gone: the box no longer hooks, polls or duplicates a frame counter, and has no FPS rows to enable.
- **Setup chooses the look, the corner, the refresh and the values.** The **STATS OVERLAY** section picks one of four looks - **Solid** (the dark pill), **Transparent** (the game shows through it), **Shadow** (text only, with a shadow behind it) or **Just text** - and places the line **Top**, **Center** or **Bottom** and **Left**, **Center** or **Right** of the primary screen: nine corners, no dragging. A new **Refresh** drop-down sets **1s**, **3s**, **5s** or **10s** between samples. Below that is a switch per value - CPU temp, CPU power (TDP), CPU clock, GPU temp, GPU power (TGP), GPU clock, RAM and VRAM. The choices are saved as `StatsStyle`, `StatsVertical`, `StatsHorizontal`, `StatsRefresh` and `StatsFields`, and take effect in the open box within one refresh tick.
- **Its hotkey is rebindable like the rest.** **Stats Box** joins the Global Hotkeys card, defaulting to Ctrl + Alt + O.

### Window and navigation

- **The dashboard is slimmer, and its title bar loses the accent slash and gets its close button back.** The fixed window is now 350 x 620 logical pixels (was 375 x 660), and the placement, reset, scale-fit checks and scale options all use that size. The skewed accent slash before the title is removed, the title's left margin moves with it, and the close button's corrupted glyph is replaced with a proper `✕`; repaired the same encoding damage on the PL card separators and tooltip dashes. Model names still replace `/` with a space and collapse repeated whitespace, so the title reads `The Nitro ANV15-52`.
- **Power modes use their own logos instead of speedometers.** Quiet shows a moon, Balanced a set of balance scales, Performance a lightning bolt and Turbo a flame; Eco keeps its leaf.
- **CPU and GPU share one SILICON tab, and SCENES joins the rail.** The bottom rail is now DASH, SILICON, LIGHT, SCENES and SETUP. The CPU and GPU pages each start with an in-page CPU / GPU selector built from the existing action buttons; the page interiors are unchanged. SILICON remembers whichever of CPU or GPU was last open, and switching still keeps NVML GPU polling scoped to the GPU page while the dashboard is visible.
- **The open tab highlights only its icon and label.** The full-tile tint and the accent underline are gone; the active tab's icon and text take the accent colour while the button background stays transparent.
- **The nav icons answer the pointer with a short zoom.** Hovering a rail tab scales its icon and label to 1.12x over 110 ms and back over 140 ms with an ease-out curve, using a WPF compositor transform with no timer or per-frame redraw. The page fade-in also stays on the compositor, so animation cost does not grow with the display refresh rate.
- **Corners apply app-wide.** The **Corners** choice (Rounded, Soft or Square) now publishes shared radius resources used by the outer window frame and its clipped content, cards, inputs, toggles, buttons, dynamic colour swatches and scene cards, the fan-curve editor and any authored-square surfaces the runtime walker finds - including the LIGHT page without editing its frozen XAML. Square restores every square surface to zero; the choice is still saved as `CornerStyle`.
- **Controls answer with subtle motion.** Buttons, toggles, checkboxes, radio dots, navigation tabs, dropdowns, swatches and the title-bar coffee, pin and close controls use short ease-out WPF transform/opacity animations (60-160 ms) for hover, press and checked changes, while the existing slider thumb and nav-label animations stay as they were. Nothing runs while idle.
- **The dashboard always opens in the work-area corner.** Like G-Helper's tray flyout, it sits 10 physical pixels from the right and bottom edge (top edge when the taskbar is on top) instead of restoring a dragged position. Opening it from the tray snaps it back to that corner, and **Reset Dashboard Position** returns it there. Old `WindowTop`/`WindowLeft` values are ignored and cleared on reset.
- **The tray menu has rounded corners.** The tray context menu uses G-Helper's topmost menu style with DWM rounded-corner preference 3 (`DWMWCP_ROUNDSMALL`) where Windows supports it.

### Scenes

- **SCENES saves a power mode and fan mode as one clickable bundle.** The new tab lists the three seeded cards - Quiet occasion (Quiet + Auto fans), Daily occasion (Balanced + Custom fans) and Gaming occasion (Balanced + Max fans) - and every card offers APPLY, EDIT and DELETE. NEW SCENE adds up to 24 scenes with a name, an optional description, a power mode and an Auto / Max / Custom fan choice; duplicate names are rejected and deleting the active scene clears it cleanly.
- **The tray applies the scene in one pass.** APPLY writes the active scene and bumps a cross-process request value; the tray's existing fan-engine tick picks it up without a new timer, saves `LastPowerMode` and `LastFanMode`, applies the power profile and fan mode through the normal firmware/CPU-limit path (Eco keeps its Auto-fan lock), and logs the apply. The scenes are stored as JSON in `Scenes` under `HKCU\Software\Nitrous`.

### Scrolling

- **Mouse-wheel scrolling eases instead of stepping.** The window installs upstream's `SmoothWheel` handler: a wheel notch sets a clamped target offset and the view glides toward it with frame-rate-independent exponential damping (`1 - exp(-9 * dt)`), snapping and stopping when it arrives or an external scrollbar move cancels it. It does not defer to Windows' animation switch, which is off on this machine and was silently disabling the easing, and only a wheel over a text box keeps stock scrolling - pages that contain text boxes ease everywhere else. High-resolution wheels and touchpads scale the distance by their reported delta. The dashboard renders in hardware so the compositor keeps up instead of stuttering on the software rasteriser, and no work runs while idle.

### Graphs

- **The temperature and GPU power graphs glide instead of jumping.** Each new sample shifts the plotted points one step left and starts them one step right, then a WPF compositor animation lets them slide back to their real positions over the two-second polling interval; the newest point enters from the clipped right edge, the guides stay still, and no timer or per-frame code runs. When the GPU power ceiling changes, the power curve and dashed cap ease from the old vertical scale to the new one over 420 ms with a cubic ease-out, so a higher peak no longer pops the whole graph downward. Switching the power window resets the motion cleanly.

### Build

- **This build names itself 0.23.0**, and the clean source folder is refreshed as `Nitrous-0.23.0-source`.

## 0.21.0 - 2026-12-05

### Window

- **The dashboard opens at the bottom right, like a tray flyout.** A first run, or the new **Reset Dashboard Position** menu entry, places the panel above the tray instead of in the middle of the screen. An install carrying a position from 0.20.0 is moved there once and then remembers wherever it is dragged, as before. The panel is still a fixed 375 x 660 with no resize frame.
- **A coffee toggle sits between the power pill and Pin to Top.** It holds a Windows execution-state request, so the machine and its screen stay awake while it is on - and the tray keeps that request after the dashboard is closed. There is no timer and no service: one `SetThreadExecutionState` call when the switch flips, and nothing in between. The preference is `KeepAwake` under the same `HKCU\Software\Nitrous` key the rest of the app uses.
- **Starting Nitrous while it is already running opens the dashboard.** The second process signals the running tray over a local named event and exits; the tray restores the window if it was minimised and brings it to the front without un-maximising anything (the panel cannot maximise). If the exe that launched the tray has been replaced or deleted, the tray says so and offers to quit instead of silently failing to open a window.
- **Run on startup follows the exe.** At startup the tray reads the scheduled task's command and re-points it at the current `Nitrous.exe` when it has moved - a test build, or a new folder - so the login entry cannot keep launching an old binary. The task is left alone when run-on-startup is off.

### Power

- **Eco is now one of the modes.** On firmware whose controller or WMI mask lists Acer's fifth profile, an **Eco** tile joins the power row on battery. It is an ordinary firmware write through the same channel as the other four: the controller owns its limits, and apps that pick Eco get it when running on battery. On AC the tile is hidden and an Eco request from Per app mode or a saved AC/DC choice is clamped to Balanced rather than written. Eco keeps the fans on Auto - Max and Custom are disabled while it is active, and Per app mode overrides its fan choice to Auto - and WhisperMode is asserted in Eco the same way it is in Quiet. A five-mode controller exposes Eco as its fifth value; the WMI mask uses bit 6.
- **The power-mode cycle follows the power source.** On AC the hotkey walks Quiet -> Balanced -> Performance -> Turbo (Turbo only where supported); on battery it toggles Balanced <-> Eco where Eco exists, otherwise Balanced <-> Quiet, and any other current mode steps back to Balanced first. A mode the source does not allow is never written: the saved choice is clamped when it is read, so an Eco choice from battery becomes Balanced on AC and Performance/Turbo from AC becomes Balanced on battery.
- **Older gaming firmware with no mode list gets the Nitro baseline.** Where the gaming WMI class answers the mode set and read but returns an empty supported-profiles list (an AN515-55 on gaming interface 2.77 answers 1), Nitrous used to offer Quiet/Balanced only and clamp every click to Quiet. It now assumes Quiet/Balanced/Performance for that interface and writes through the existing payload, leaving Turbo out because the firmware never confirmed it.

### Lighting

- **Typing mode steps the keyboard on every key press.** A sixth LIGHT MODE entry, it advances a configurable sequence (default 1-2-3-4-3-2; 0 off to 4 full) as you type. Each step now glows for at most half a second: releasing the key drops it to dark immediately, and a key held past the window also goes dark - a held key no longer keeps the keyboard lit. The Sequence box appears when Typing is selected. A low-level keyboard hook in the tray counts physical presses only - auto-repeat from a held key and injected input are ignored - while the tray's existing light-mode loop remains the only writer, so reactions, Sound Sync and every other mode keep working exactly as before. It uses the same five-step backlight path as the other modes, so it works on both the four-zone controller and the EC / firmware backlight. Start it with START like any other mode.

### Power limits

- **The POWER LIMITS card can be switched off.** A toggle switch in the card's header is a master switch for Nitrous's CPU limits: off means nothing is written at all - no APPLY, no re-apply at logon or after resume, no Auto-reapply and no Per app PL - so a tool such as ThrottleStop can own the register without two writers fighting over it. The sliders, the APPLY button and the status line follow the switch, the Per app PL boost refuses with a reason in the log instead of writing, and RESTORE still works because that is the way back to the factory pair. The choice is saved as `CpuPlEnabled` and survives a restart; it is on, as before, until it is turned off. The clamp choice below the sliders is now an On / Off dot pair, matching the two-way choices elsewhere on the dashboard.
- **Per app PL works on AMD and drives PPT / EDC / TDC.** On a Ryzen the card reads **PPT · while boosted** plus, where the power table can report them, **EDC · while boosted** and **TDC · while boosted** in amps - the same three limits as the POWER LIMITS card above, so a CPU-bound game can raise current as well as wattage. Intel keeps its PL1 / PL2 pair unchanged. The CPU Variable row reads `55 W PPT`, `applied, until the app closes` and `back to 34 W PPT` instead of pairing a wattage with an ampere value in a unit the card does not show. Stock is taken from the SMU's recorded restore point, the boost currents default to the firmware's own and are only saved when moved, and the boost hands the user's triple back when the app closes.
- **A PPT below the factory fast limit now takes effect.** On Phoenix / Hawk Point and other STT platforms the firmware replaces the STAPM field with the fast limit, so a write that touched only STAPM read back as the old 65 W fast limit and was reported as refused - a 28 W request never moved the SMU. The apply now writes the requested wattage to STAPM, the fast limit and the slow limit together, the way UXTU and RyzenAdj presets do, and verifies the fast field. The restore point now holds all three wattages plus the two currents, and a three-field record from the old build is still understood.
- **AMD writes use the limit the table actually holds.** The wattage clamp was the constant 65 W, so a chip whose stock PPT is higher had its own stock number silently lowered and then failed its read-back check. It now tops out at the larger of that constant and the table's own value, matching the slider.
- **An Intel limit above 65 W can be applied.** The slider maximum was already the larger of 65 W and the value the register held, but the write clamped to the constant - an 80 W HX part asked for 80 W, wrote 65 W, and then reported a failed read-back. Both now use the same ceiling, and PL2 has the same fix on its 115 W default.
- **A saved clamp choice survives a reboot.** MSR 0x610 loses its clamp bits on a cold boot, but the logon/resume apply re-read the firmware's bit instead of the saved choice. It now writes the saved toggle back, keeps the firmware bit when no choice has ever been saved, and still leaves the rest of the register untouched.
- **AMD limits can be held with Auto-reapply.** Some firmware quietly puts its own PPT / EDC / TDC back after a while. A new AMD-only toggle on the POWER LIMITS card has the tray re-send the limits in force every second on its own timer, so a busy fan tick cannot delay it, without reading the power table or saving anything - the APPLY that first wrote them already recorded the restore point. While Per app PL is running it keeps that boost's PPT / EDC / TDC triple in force; a newer APPLY or RESTORE during the run wins, and the limits you applied come back when the app closes. Off by default.
- **Auto-reapply keeps its PawnIO handle open.** The one-second loop used to open the device, reload the 50 KB RyzenSMU module and recreate the named PCI mutex on every tick. It now keeps one handle and one mutex for as long as the toggle is on, so a tick is only the SMU messages themselves; a successful call also clears the last failure text. A call that fails in transport gets one fresh handle straight away - a resume can leave the old one dead while it still looks open - and turning the toggle off, restoring the limits or exiting the tray releases it. The one-second cadence and the numbers sent are unchanged.
- **Per app PL only saves the current limits it actually wrote.** A boost that swapped PPT alone used to save whatever EDC / TDC the power table happened to hold over the user's values. If the firmware had already reverted them, closing the app kept the reverted currents. The saved currents now stay put unless the apply actually wrote them, and a boost with its own EDC / TDC writes and restores those instead.
- **A deleted power scheme's backup is discarded instead of retried on every exit.** The CPU min/max and boost backups are keyed by scheme GUID, so deleting a scheme (or replacing it with a fresh copy) left a backup that could never be restored: every shutdown re-read and re-wrote that scheme, failed five ways, and kept the backup for next time - the log filled with `error 2` / "scheme does not exist" warnings on a machine whose schemes were fine. Restore now lists the schemes Windows actually has first (GUIDs only, so it is locale-independent) and deletes the backup of a scheme that is gone, with one log line saying so. A scheme that still exists is restored exactly as before, and if the scheme list itself cannot be read nothing is discarded - a failed listing must never throw away a restorable backup.

### Battery

- **Battery calibration is on the Setup page.** Where the controller reports the one-shot calibration function, the battery card offers **START CALIBRATION**: the controller drains the pack to empty and charges it back to full once to relearn its capacity, then stops on its own. It takes several hours and needs the adapter connected and the machine left idle, so the card asks before starting and offers **STOP CALIBRATION** while it runs. The card is hidden on a machine whose controller does not report the function, and the button stays disabled on battery until the adapter is plugged in.

### CPU page

- **The Performance Check is gone.** It ran a synthetic load to plot a clock curve, which duplicated the live telemetry and cost a long run on the CPU page. The card, its command, the headless `--perfcheck` switch and the sampler behind it are removed; the cooler calibration's load session moved to its own file and still works exactly as before.

### GPU page

- **GPU tuning no longer follows the power mode.** Changing Quiet/Balanced/Performance/Turbo used to re-apply the offsets saved for the mode switched to, overwriting whatever the GPU tab had just written. Now the offsets, their saved profile and the watchdog belong to the last explicit GPU action: APPLY or RESET on the GPU card, or turning clock management on, records a `GpuTuningProfile`, and startup, resume and the 30-second watchdog keep re-asserting that profile. A profile click, hotkey, AC/DC change or Per app mode change leaves the clocks alone.

### Compatibility

- **Controls the firmware cannot answer are removed.** The dashboard asks the same capability probe the writes use. The POWER section is hidden when neither the EC HID interface nor the WMI register offers an operating mode, the FANS section when the class lacks `SetGamingFanBehavior` or `SetGamingFanSpeed`, and the POWER LIMITS and PER APP PL cards only when the CPU has no limit route at all - an unknown vendor, or an SMU chip with no package-power messages. **On AMD a card that cannot read its limits still shows them:** a missing PawnIO or an unreadable power table used to collapse the section, but the card is about the chip's PPT / EDC / TDC rather than a register this process failed to read, so it stays on screen under AMD's names, with the reason in its status line, the limits Nitrous last applied in the rows and its sliders and buttons disabled. Their rows disappear from the DASHBOARD CARDS list too, so a switch is never offered for a card that cannot exist. Hidden means hidden: the sections are not left on screen disabled.

### Performance

- **The dashboard no longer reads the profile once a second.** A write through `SettingsManager` now sets one cross-process event, and the dashboard does one debounced profile read when it arrives. A hotkey or a charger change is still immediate, the short registry cache is invalidated before the read so a cross-process write cannot be missed, and an idle window spends its time blocked in the kernel instead of waking sixty times a minute.
- **The coffee toggle and hotkey edits are events too.** The tray waits on the same event instead of re-reading `KeepAwake` and the bindings on its two-second fan tick, so the wake request is applied the moment the switch moves.
- **Idle memory is handed back sooner and more completely.** The tray now compacts its managed heap and trims its working set 15 seconds after startup, then every 15 minutes, instead of first waiting two minutes and then every 30; it also runs a batch collector, which it can afford because it has no interactive UI of its own. The dashboard does the same deep compaction once the window has settled after opening, and keeps the cheap working-set trim it already did when hidden or minimised.
- **The dashboard's telemetry poller owns its cancellation source.** Stopping the poll used to dispose the source while the loop was still awaiting its token, which could fault the loop with `ObjectDisposedException` (unobserved, so silent) on stop, restart or close. Stop now only cancels; the loop disposes the source in its own finally, the same pattern the CoolBoost calibration run already used.
- **Shutdown hands the fans back within five seconds.** The tray's exit path waited on the fan-mode write with no bound, so a hung EC/WMI call hung the exit itself and left the updater's takeover kill as the only way out. The wait is now timed: on timeout it logs and carries on with the CPU restore, and the write dies with the process.
- **The battery report's timeout can actually fire.** It read `powercfg`'s output to completion before waiting for the process, so a hung `powercfg` hung the read instead of timing out at five seconds. Both pipes are now read concurrently before the wait, the same pattern the other `powercfg`/`sc`/`schtasks` helpers already used.
- **Logging costs less per line.** Every line used to recreate the log directory, stat the log file for rotation, and allocate a fresh UTF-8 encoding, all while holding the cross-process log mutex. The directory is created once, the encoding is shared, and the rotation check runs at most once per 64 KB written by a process (the 1 MB cap can overshoot by one interval; the tray and dashboard each check on their own writes).
- **The OSD stops re-sending its card while it is held.** The hold phase called `UpdateLayeredWindow` every 16 ms for the whole hold with a frame that had already been sent when Hold began. It now sends nothing while held - and a failing layered-window call is no longer retried sixty times a second.

### Graphs

- **The GPU power graph is drawn inside its own box.** Its points and dashed wattage cap were calculated against the temperature graph's 88 px height while the canvas is 60 px, so the bottom third of every series and the cap line could fall outside the panel. The power series now uses its real 60 px height; the temperature graph, its 60 x 2 s window and the 2 / 5 / 15 minute chips are unchanged.

### Build

- **This build names itself 0.21.0**, and the clean source folder is refreshed as `Nitrous-0.21.0-source`, replacing `Nitrous-0.20.0-source`.

## 0.20.0 - 2026-12-02

### Per app

- **App Boost is now Per app mode, and the card asks what it should apply.** Two drop-downs sit above the app list - a power mode and a fan mode (Auto, Max or Custom) - with an On/Off dot pair for CoolBoost beside them. The power mode is one of the machine's own four (Turbo only where the firmware offers it) and starts on Turbo, or Performance where Turbo is not; the fan mode starts on Auto and the dot starts on. All three are written when the picked app opens and handed back when it closes, and a value you change during the run is left where you put it. The tray applies them, so this keeps working with the dashboard closed.
- **The CPU switch is now Per app PL.** Same card, same sliders, same register, same stock pair - renamed to match its sibling and to say what it is: the PL1 / PL2 pair a picked app gets while it is open.
- **Neither switch walks the process list any more.** Both used to enumerate every running process on every two-second engine tick, all day, for a list that changes twice an evening. The tray now reads the running processes once at startup and follows Windows' own start and stop notifications from there (`Win32_ProcessStartTrace` / `Win32_ProcessStopTrace`), so asking "is the game open" is a dictionary lookup. If those notifications cannot be opened on a machine whose WMI is damaged or locked down, the old per-tick read is kept as the fallback and the log says which one is in force.

### Power limits

- **The POWER LIMITS card works on an AMD CPU too, on the route Universal x86 Tuning Utility takes.** Intel keeps PL1 / PL2 in MSR 0x610; AMD has no such register, so a limit there is a message posted to the SMU's mailbox, and the message numbers differ by family. Nitrous loads the same signed RyzenSMU module for register access and speaks UXTU's mailbox protocol over it - the MP1 and RSMU message / response / argument addresses for the chip's socket, six argument slots, one status byte back, and the second mailbox tried when the first refuses a message - and the rows then mean what AMD means by them: **PL1 is PPT**, the sustained package power in watts (STAPM's message, with the slow average moved alongside it so a PPT above the factory average is not capped by a number the card does not show); **PL2 is EDC**, the peak current the VRM may deliver for short bursts, in amps; and a third **TDC** row is the sustained current, in amps. The chip is picked from its family and model the way UXTU picks it: Zen APUs on their own three numbers, Zen 2 through Zen 5 mobile on 0x14 / 0x15 / 0x16, Zen 4 and Zen 5 desktop and HX parts on 0x4F / 0x3E / 0x5F. Chips with no package-power messages (Matisse, Vermeer, Summit and Pinnacle Ridge) stay unavailable rather than being sent a message that means something else.
- **The numbers shown are the SMU's own, and a current limit is never raised.** PPT comes from the power table's first floats, which every table version keeps; TDC and EDC come from the fields RyzenAdj reads for this table version, in amps, and a version with no known offset leaves that row unavailable rather than guessing at one. Both current sliders stop at the value the firmware reported at boot, so the card can ask for less current but never more than the board was designed for, and APPLY waits for a readable table because that triple is the restore point. RESTORE hands it back, and the clamp toggle is hidden on AMD, where the SMU has no clamp bit.
- **The logon and resume re-apply keys off PPT on AMD.** It used to require both saved numbers, so a chip whose power table cannot report currents - and therefore saves EDC as 0 - never got its wattage back after a logon or a resume. PPT alone now re-applies, EDC and TDC are written only when they were saved, and an APPLY that could not write a requested current says so in the status line instead of reading as a clean apply.
- **`Nitrous.exe --amd-pl-probe [--out <path>]` writes a read-only report** for a machine this build was not written on: the CPU, its family and model, which chip it was recognised as, the mailbox addresses and message numbers chosen, and the limits the SMU's table holds - PPT in watts, EDC and TDC in amps - including which of them this table version could not report. It posts no message, writes no limit and saves no setting.

### Window

- **The dashboard can no longer be blown up to the whole screen.** It is borderless, which on Windows still leaves the standard resize frame in place, so Win+Up, a drag to the top edge or another tool asking the window to maximise could stretch the panel and its cards across the display. The window now offers minimise only and gives up resizing entirely, and a maximise request that still arrives is put straight back to the fixed panel size. Nothing else about the window, its position memory or its pinning moved.

### GPU page

- **The GPU card reads like a graphics card now.** Name, model generation and a live `P0 · awake` line on top; core and memory clocks as the two big numbers the card is judged by; power draw with the enforced cap beside it, a graph of the last two, five or fifteen minutes (the chips on the card pick the window) with the cap dashed across it, so the gap between the line and the cap is visible at a glance; then load, VRAM and temperature in one row; and two footer lines naming what the driver reports - enforced and maximum watts, the thermal target, and whether anything is capping the clock right now.
- **NVML grew two reads to back those lines**: the slowdown temperature threshold and the current clocks-throttle bitmask. Both are secondary detail - a driver that does not report them still shows clocks, load and temperature - and the idle bit is masked off, because "nothing to do right now" is not a clock cap. Temperature is shown in the unit picked in settings, as everywhere else.

### CoolBoost

- **CoolBoost is a booster for Auto, with a real trigger and a real release.** It waits for heat: CPU at 70 C or GPU at 65 C engages it, with both sensors averaged over the last three polls first so a single glitched degree cannot spin the fans, and the 5 C hysteresis (CPU 65 C, GPU 60 C) plus a six-second minimum hold is the heat release. On this chip, which idles at 72-73 C, that alone was a latch that never let go, so a rest ends it too: a five-degree drop from the boost's own peak while the CPU is idle, or a minute of CPU load averaging at or under 20 %. A release on load needs thirty seconds of real work before it may re-engage, and the log line says which condition ended a boost.
- **It boosts both fans, over the Auto curve.** The curve is read five degrees ahead so its ramp-up points arrive sooner, and the target gets up to 10 % more on the CPU fan and 9 % on the GPU fan - half at the trigger, all of it ten degrees later - each clamped to the fan's own bounds. Below the trigger the firmware keeps the fans, so idle is exactly as quiet as Auto always was; nothing here touches a power limit or a clock, and it is not a full-speed lock (that is Max).
- **Max and Custom are left alone.** The boost only modifies Auto; switching to Max or onto your own curve pauses it and keeps the setting. Per app mode's own CoolBoost still rides whatever fan mode its card picked, as before.
- **The card says what it is doing, and keeps the description in the tooltip.** Under COOLBOOST a dot and a line show Armed, Boosting, Overridden or Inactive; the longer description - about 10 % CPU and 9 % GPU more fan under heavy thermal load to reduce heat buildup and prevent thermal throttling - is only in the toggle's tooltip.

### Setup

- **CoolBoost Calibration moved to the Setup tab.** The sweep is a two-minute, hands-off run rather than something to reach for while watching temperatures, so it now sits under a COOLING heading on Setup, between the power cards and SYSTEM. Same button, same verdict line, same command and tray handover; the fans card on the dashboard no longer carries it.

### Readings

- **The CPU temperature no longer blinks 80 then 90 for one sample.** The package sensor is read every two seconds and occasionally answers a value the chip cannot have reached in that time - a glitch, not heat - and because the fan curve and CoolBoost believe that one number, a bad sample showed up as a spike on the dashboard and a fan step. A reading that jumps more than 8 C from the one before it is now held back for a single poll: if the next read agrees it was real and is shown, and if it does not the glitch never reaches the screen. It only ever delays a value by one sample, and it never invents one.
- **The CPU tile shows the EC temperature, not the package hotspot.** Opening the dashboard starts a burst of WMI and UI work, and the package sensor (MSR 0x1B1) answers that burst with a real but momentary hotspot - 90 C and up while the EC sensor and Acer's own software still read far lower. The tile, the temperature graph and the peak footer now follow the EC sensor, while the fan curve, CoolBoost and the performance check keep the package sensor, because those decisions must follow the die. A machine whose EC answers the documented fixed 25 C still shows the package value.

### Sound and display

**Acer TrueHarmony and per-monitor refresh control**, ported from upstream. Nothing else from that upstream release was taken, so the fork's own appearance, lighting, cooling and fan work is its own.

- **TrueHarmony, on the output that is actually in use.** The DTS APO4 preset is a control on the dashboard: Off, Music, Voice, Movies, Strategy, RPG, Shooter, Custom Audio and Automatic. It drives the DTS controller's own COM interface, keeps the output suffix (built-in speakers, headphones, external) so a preset never moves between outputs, and reads the mode back, so a preset DTS refused is never claimed. When Windows is playing somewhere DTS cannot reach - Bluetooth, HDMI or a virtual device - the card names that device instead of looking broken.
- **Automatic.** The DTS:X Ultra content mode is offered too. It is not a mode object: the APO's operating-mode control carries `APO4-Automatic`, and selecting it cycles the endpoint's APO switch once so the change is applied the same way a manual preset is.
- **The preset names match DTS:X Ultra and NitroSense**: Automatic, Music, Voice, Movies, Strategy, RPG, Shooter, Custom Audio.
- **A refresh rate per monitor.** With more than one display attached, a Monitor selector appears above the refresh list and every display keeps its own rate: the chosen rate on AC and 60 Hz on battery in Auto, or the chosen rate on both in Fixed. Rates are re-applied when a monitor is attached or the layout changes, and a monitor Nitrous has never configured keeps Windows' mode.
- **The list matches Windows.** Nitrous keeps the rates the monitor declares in its EDID - base and CTA detailed timings plus the DisplayID timings laptop panels use for their fast modes - and the rate it is running now, instead of every mode the driver can synthesize. The built-in panel now lists 60/120/180 Hz rather than 48/60/75/100/120/180. Rates a display has run at stay offered.
- **Monitors have names.** The selector shows the monitor's own EDID name ("27G64", "NE160QDM-NYL") instead of only the adapter.
- **This build names itself 0.20.0**, and the clean source folder is refreshed as `Nitrous-0.20.0-source`, replacing `Nitrous-1.17.4-source`.

### Polish

- **Three idle polls stopped.** The tray's fan engine re-read the two hotkey settings every two seconds as a fallback, although hotkey edits already arrive through a named event and a tray that starts later reads the saved bindings once at startup - those reads are gone. Turning the automatic memory clean-up off now disposes its once-a-minute timer instead of leaving it waking the process to read the same "not enabled" answer. And the EC telemetry read is shared for 250 ms, so the fan engine and the tray icon landing in the same moment cost one WMI round trip rather than two. The timers that remain are the ones that genuinely need a clock: the fan engine, the two-second temperature read, the lighting loops and the GPU watchdog.
- **One temperature scale.** The CPU and GPU tiles went red above 85 C while the GPU hotspot went red at 85 C exactly, so the same reading could be a warning in one card and plain white in the other. All three share one threshold now, and the load colours read named constants instead of bare numbers.
- **Status colours have one definition.** Danger, warning and success were written out twice - once as the palette's brushes, once as the properties the view model binds - so the red on a hot tile and the red on a failed apply could drift apart. They are declared once and both read that.
- **Switches announce themselves.** Every toggle on the dashboard that carries no text of its own now has an accessible name, so a screen reader says "Run on startup" rather than an unlabelled check box. The LIGHT tab is untouched.

## 1.17.4 - 2026-12-01

### Fixes

- **App boost sounds like CoolBoost now, instead of like Max.** Its fan side was a flat 8 % on top of the peak mode's own curve, and that curve is already at 95 % by 80 C, so a game sitting there asked for 103 % and got the whole fan - every launch sounded maxed rather than boosted. 1.17.3 shortened that step with a 90 % lid, which kept the fans at the top of their range. The fan side is now the CoolBoost switch one step louder: the same per-fan arithmetic, the same RPM-priced points, the same calibrated knee and the same 90 % lid, with App Boost's own allowance - 4 points at the 62 C trigger, at most 7 by 84 C - so it is clearly heard over the user's own setting and never the reason the machine sounds maxed. A fan the curve already runs above a lid keeps the speed the curve asked for instead of being pulled down to it, and the ceiling is not lifted by temperature any more: at that point the curve is doing the work by itself.
- **CPU and GPU fans are each priced on their own sensor and their own curve.** One headroom figure, taken from the hotter side and the louder of the two bases, was added to both fans, so a warm CPU made the GPU fan louder for heat it was not carrying. Both switches now ask each fan for its own points, from its own temperature at its own curve's speed.
- **CoolBoost does something on the curves people actually run.** Its extra was faded out by a percent taper that reached nothing at the noise line, and the knee cap then held the result at the calibrated knee - 35 % on this machine - so above the knee the switch could only ever add its single cheap point, and on Performance and Turbo there was almost nothing to hear. The taper is gone: under the noise line every earned point is spent, and past it a point is spent while it still costs little RPM. The knee now only stops a boost that would push a fan from below the knee to above it; a curve already running louder than the knee is the user's own choice and keeps its points.
- **This build names itself 1.17.4**, and the clean source folder is refreshed as `Nitrous-1.17.4-source`, replacing `Nitrous-1.17.3-source`.

## 1.17.3 - 2026-11-28

### Fixes

- **App boost no longer pins the fans at full speed on launch.** It added a flat 8 % on top of the peak mode's own curve, and that curve is already at 95 % by 80 C, so a game sitting there asked for 103 % and got 100 - every launch sounded maxed rather than loud. The headroom now stops at a 90 % ceiling while the machine is merely warm, and is uncapped only from 90 C, where the ramp has stopped easing and the fan is there for the chip instead of for comfort. Still per fan, still clearly louder than the user's own setting, just never the whole fan.
- **CPU boost engages on the pair the register is actually holding.** It refused with `no limits of your own are saved to hand back` whenever the last APPLY had been cleared - pressing RESTORE on the power limits card does exactly that - even though MSR 0x610 held a perfectly good pair. The pair to hand back is now read from the register, with the last APPLY kept as the fallback, so a RESTORE, another tool's pair, or a boost pair the register already holds no longer blocks the switch. A pair already in force counts as applied rather than declined, and the card names the watts instead of always saying `stock`.
- **One log line per app run, not per tick.** A boost that could not engage - PawnIO missing, ThrottleStop holding the register, nothing to hand back - wrote the same sentence every two seconds for the whole match. It is written once for that app now; the next app, or the same one relaunched, gets a fresh attempt.
- **This build names itself 1.17.3**, and the clean source folder is refreshed as `Nitrous-1.17.3-source`, replacing `Nitrous-1.17.2-source`.

## 1.17.2 - 2026-11-28

### Appearance

- **Window opacity now fades against the desktop instead of against black.** The dashboard was a non-layered window, so WPF's `Opacity` blended its content towards the window's black surface - 60% simply made Nitrous darker, with nothing showing through. The window is now layered (`AllowsTransparency`), so the same slider gives real translucency: the desktop reads through the whole window at the chosen strength while the cards stay a step brighter than the backdrop. The `WindowChrome` set-up and the `DWMWA_BORDER_COLOR` call that existed to hide the frame of a non-layered window are gone - a layered window has no frame.
- **This build names itself 1.17.2**, and the clean source folder is refreshed as `Nitrous-1.17.2-source`, replacing `Nitrous-1.17.1-source`.

### Documentation

- **CPU boost is written up as the battery fix it is.** Tight caps all day are what keeps the machine cool, quiet and off the charger; those same caps are what would cost frames in a game, so a picked app lifts `PL1` / `PL2` straight to the machine's own stock pair in MSR `0x610` - 55 W sustained / 115 W burst on an ANV15-52, decoded from the value the register held before Nitrous ever wrote it - and your own limits snap back the moment it closes. No reboot, no kernel driver, no per-game profiles, the clamp bit and the rest of the register untouched, and the tray keeps the watch with the dashboard closed. It is now its own README entry, `CPU Boost - Variable PL Limits`, with a four-step how-to and the ThrottleStop warning, instead of being folded into App boost, which no longer touches the register.

## 1.17.1 - 2026-11-28

### Appearance

- **The NitroSense tile leads with the mark.** The mode mark is 48 % of the tile's width instead of 38 %, sits a little higher, and the mode name is a size smaller, so the tile reads icon-first like the reference. The label is still centred under the mark and the card is unchanged.
- **This build names itself 1.17.1**, and the clean source folder is refreshed as `Nitrous-1.17.1-source`, replacing `Nitrous-1.17.0-source`.

## 1.17.0 - 2026-11-28

### Appearance

- **Three toast themes, picked in SETUP.** `Legacy` is the card Nitrous shipped before the marks: rounded, the logo tile, the accent bar and the accent dot. It is the default, so an install that never picks keeps exactly the toast it had. `Improvised` is the black translucent bar with the mode's mark at the left. `NitroSense` is the square black translucent tile with the mark centred above the mode name, as in the reference.
- **The marks and the sizes are shared.** `ModeGlyphs` draws the moon badge, the chevrons, the gauge and the fan for both mark themes, and Card / Compact / Minimal stay the size choice in every theme - NitroSense sizes those as tiles instead of bars.
- **Legacy keeps the mode colours and the logo; the two mark themes are monochrome.** The per-mode swatches colour the Legacy toast and the tray icon, so the swatch tooltips say so.
- **This build names itself 1.17.0**, and the clean source folder is refreshed as `Nitrous-1.17.0-source`, replacing `Nitrous-1.16.0-source`.

## 1.16.0 - 2026-11-28

### Appearance

- **The toast carries the mode's own mark.** Quiet is a crescent moon and a star in a badge, Balanced three nested chevrons, Performance a gauge with its needle at speed, Turbo a six-blade fan. They are drawn as vectors inside the toast, so they stay sharp at 80-120 % and need no image files. The fan and lighting toasts stay text-only: they are not a power mode.
- **Black, translucent and square.** The gradient card, the rounded corners, the accent bar, the accent dot and the logo tile are gone. The toast is now one flat black panel at about 83 % opacity with a hairline edge, so the desktop reads through it and its corners are hard. Card, Compact and Minimal remain as three sizes of the same mark-and-name layout.
- **The mode colours now colour only the tray icon.** The toast is monochrome, so the per-mode swatches and RESET no longer change it, and their tooltips say so. The firmware's keyboard flash and the tray icon are unchanged.
- **This build names itself 1.16.0**, and the clean source folder is refreshed as `Nitrous-1.16.0-source`, replacing `Nitrous-1.15.2-source`.

## 1.15.2 - 2026-11-28

### Fixed

- **The GPU clock card's `APPLY` label reads on a light accent.** The button was the only accent-filled control that forced its label to the primary text colour instead of the button style's own ink, so on a white or grey accent - and after the transient `APPLIED!` / `ERROR` colours - the label sat white on a light fill. It now uses the same dark ink as every other accent button (`FREE MEMORY`, the power-limit `APPLY`, `START`), which follows the fill whatever it is.
- **This build names itself 1.15.2**, and the clean source folder is refreshed as `Nitrous-1.15.2-source`, replacing `Nitrous-1.15.1-source`.

## 1.15.1 - 2026-11-28

### Fixed

- **A white or grey accent no longer paints a dark red wash.** The selected power-mode segment, the selected list item and every other washed surface take their hue from the accent, and a neutral accent has no hue - HSL reports 0, which is red - so a white pick came out as a white border around a maroon fill. The wash is now capped at the accent's own saturation: white, grey and other neutral picks get a neutral dark fill, and a coloured accent is unchanged. A white accent reads as a white rim with a low-opacity white inside, on every surface that uses the wash.
- **Window opacity moves over a range you can see.** The slider was 92-100 %, so its whole travel was 8 % of fade and it read as doing nothing. It is 60-100 % now: the window starts solid at 100 % and fades visibly as it is dragged left, and the saved value is clamped to the same range.
- **The toast cache carries the design.** A card drawn for one toast design could be reused for another at the same pixel size, so the key now includes the design and a switch always repaints the toast.
- **This build names itself 1.15.1**, and the clean source folder is refreshed as `Nitrous-1.15.1-source`, replacing `Nitrous-1.15.0-source`.

## 1.15.0 - 2026-11-28

### Appearance, taken from upstream 0.17.0

Appearance only: no hardware path, no power limit, no fan rule and no lighting code was taken from 0.17.0. The fork's own features (CPU boost and its PL pair, App boost, the CoolBoost engine, the light modes, the power-limit cards) are untouched, and every choice below starts at the look this fork already had - square corners, Nitrous violet, midnight/Black as saved, Celsius, 100 % scale, every card showing, card toast, logo tray icon.

- **Theme presets.** `Nitrous`, `Ice`, `Ember` and `Mono` set the accent, background and sections together; editing any one of the three switches the picker to `Custom`. `Nitrous` is this fork's own look, so picking it from `Custom` restores violet on midnight with the default cards.
- **Whole-dashboard UI scale.** 90 / 100 / 110 / 125 %. The window, cards, text and controls grow together through a layout transform on the root, and 125 % is offered only where the screen fits it - if a saved scale no longer fits, the closest one that does is applied and logged.
- **Corners.** `Square` (the default here, and what this fork has always looked like), `Soft` or `Rounded`, across the dashboard, cards, controls and accent swatches, and the fan-curve editor's own window too. The choice is applied by rounding the same surfaces at runtime, so nothing in the XAML changed shape for anyone who leaves it on Square.
- **Dashboard cards on or off.** The temperature graph, Power modes, Display and Fans can each be hidden from Theme. A hidden card keeps working - only its place on the page goes.
- **Celsius or Fahrenheit.** The telemetry tiles, the GPU readings, the history peak and the fan-curve tooltip and axis follow the choice; everything stored, written and compared stays Celsius. A `5` step on the curve reads as 9 in Fahrenheit rather than 5.
- **Compact navigation and window opacity.** Hide the bottom-bar labels and shorten the bar to 34 px, and set the frame to 92-100 %.
- **Toast and tray.** Card, Compact or Minimal toast designs, either screen edge (bottom centre, top centre, bottom right, bottom left), 1-4 seconds and 80-120 %. Mode colours follow the firmware's keyboard flash by default (Quiet white, Balanced orange, Performance crimson, Turbo violet) and each mode can be recoloured for the toast and tray only; `RESET` puts them back. The tray icon can show the logo, the active mode's initial in its own colour, or the live CPU temperature, and the dashboard wakes the tray when a choice changes instead of waiting for its ten-second poll.

## 1.14.5 - 2026-11-26

### Cooling

- **Leaving a custom fan mode hands the fans back.** The custom engine writes the curve or the fixed sliders every tick, which leaves the EC on a fixed duty - but it never recorded that it was the one holding them, so a switch to Auto or Max could leave the curve's last speed running with nothing updating it. Ownership is tracked now, and letting go writes the firmware's own mode once. A mode switch also starts from the new mode's base: the last written speed and the boost's ramps are dropped, so the first tick in the new mode is a real write instead of being skipped as close enough to a speed from the old setting, and the dashboard no longer writes the sliders over a curve that is running. A power-mode change drops the boost's applied speeds but keeps its latch, so a boost after an AC/DC switch fades in from the new profile's curve.
- **CoolBoost is quieter by default and priced in RPM rather than percent.** The allowance is 2 points on the hot fan's own sensor at 62 C, rising to 3 by 84 C, instead of the 6 that was there before; it is full only while the fan is still in its quiet band, tapered from a 35 % base to nothing at 45 %, and rounded down so a half-earned point is not spent. Those two numbers describe the machine it was written on and no other, so the line is now stated as a speed - about 4,900 RPM here - and the percent that reaches it is read off the last calibration's own percent-to-RPM curve, saved with the verdict. Below the measured line the extra is full; past it one point is still spent while that point costs no more than 150 RPM, which is about what a point costs here, so the switch is not dead on Performance or Turbo, and a fan climbing hard for a single point gets nothing.
- **Calibration measures the band that matters and its verdict survives.** The sweep now runs 35 %, 45 %, 58 % and 72 % instead of starting at 50 %, which is already past the speed people hear, and it prices each step as RPM gained per degree - anything past 260 RPM a degree counts as sound rather than cooling, alongside the existing 2 C floor. The knee it finds is what caps the boost, never a base the user set. The verdict and the measured curve are saved, so the card shows the measurement after a restart, and stopping a sweep no longer hides the last full verdict under a "stopped" note.
- **The latch lets go on load, not on a temperature this machine never reaches.** It engages at 62 C held for two ticks - and only while the chip is also busy, so a machine resting at 73 C cannot flip it on - then releases once CPU load has averaged at or under 20 % for two minutes, with the 60 C release kept as the fast path. 20 rather than 15 because this laptop does not rest at 15: with a browser, Discord and Spotify open its two-second load wanders 3-37 % and averages about 15 %, measured here before the line was moved. The release reads the average of the whole window, so a spike cannot decide it, and after a release it takes thirty seconds of held load before the latch may engage again, so it cannot cycle. Each release logs `CoolBoost: CPU averaged ..% over 2 min at .. C; latch released.`, and the switch's tooltip, the README and the troubleshooting note say the same. App Boost keeps its own 8 %, its knee cap and its 60 C floor, so the two features still agree on what warm means.

### CPU Variable PL

- **CPU boost is its own switch, on the CPU page.** It keeps its own list of apps and writes nothing but MSR 0x610: while one of them runs, PL1 and PL2 go back to the machine's own stock numbers - the value that register held before Nitrous ever wrote it, 55 W sustained / 115 W burst on this ANV15-52, decoded from that recorded value rather than typed in - and when the app closes the limits you applied come back, 34 W / 40 W here. Clamping and the rest of the register are left alone. It is deliberately separate from App boost because they answer different games: on a 135 W brick the stock CPU pair and a full GPU cap do not fit together, so a CPU-bound game takes its watts from CPU boost, while a GPU-bound one keeps the CPU limits where you set them and takes App boost's power mode and unlocked fans instead. The tray runs the watch, so it works with the dashboard closed.
- **It says no when it should.** Nothing is written when PawnIO is missing, no stock value has been recorded yet, ThrottleStop is running - both tools write 0x610 - or there are no limits of your own saved to hand back; the reason goes to `nitrous.log` as `CPU boost: CPU variable PL left alone - ...` instead of the card claiming a swap that did not happen. A limit applied in the dashboard while the boost runs is the newer choice and is kept on the way out.
- **App Boost's card has a boost meter.** While the boost holds, a strip fills as it takes over, then a monospace odometer counts the seconds it has held it - `BOOSTED 04:12` - read from the timestamp saved when the boost began, so it is right even when the dashboard is opened mid-game. It disappears the moment the last app closes.
- **Nothing pops over the game.** The `BOOST` / `BOOST OFF` toast is gone: a card landing in front of a running game is the one thing a boost cannot justify, so the meter on the card is the whole readout and `nitrous.log` still records each swap.
- **The boost pair is yours to pick.** `PL1 · while boosted` and `PL2 · while boosted` sliders on the CPU BOOST card choose what the boost writes - 45 / 90 W if that is what the game needs - and `STOCK` puts the machine's own pair back, which is also the default: with nothing chosen, the boost writes the recorded stock values, 55 W / 115 W here, exactly as before. The numbers are saved as they move and written when the app starts, never before, so nothing reaches MSR 0x610 from a slider. Each pair is clamped to the register's own limits, the same ones the POWER LIMITS sliders use.
- **The card names the pair.** CPU boost's card has a `CPU VARIABLE PL` row: the PL1 / PL2 pair in force, and under it the stock pair the CPU goes back to while a picked app runs. Both are read from settings, so mid-game the row reads `55 / 115 W` with `stock, until the app closes` beneath it, and back to `34 / 40 W` the moment the app goes. App boost's own card lost the row: it no longer touches the register.
- **App Boost's card moved to the GPU tab**, where the control that changes a game's power mode belongs. The engine behind it is unchanged: same switch, same list, same tray ownership.

### Lighting

- **KB Breathe's five light modes are here.** Pulse, Sound Sync #1 (Vibe) and #2 (Beat) on KB Breathe's ported audio engine, Fade out, and a Custom sequence you write - each one stepping the firmware's own five brightness levels, at five speeds or a per-step delay, started and stopped from the LIGHT tab or the two hotkeys.
- **Pulse breathes, and the power mode sets its ceiling.** It walks 0-1-2-3-4 up and 4-3-2-1-0 back down at the chosen speed instead of the old 0-4-0-4 blink, topping out at Quiet 25 %, Balanced 50 %, Performance 75 % and Turbo 100 %. The status line names that ceiling (`Pulse · Steady · up to 75%`) and the REACTIONS walk stops at the same step.
- **Reactions own the LEDs while they run.** A power-mode or charger event takes the keys from Sound Sync, rises one 180 ms step at a time from dark, holds 450 ms, then hands them back; Sound Sync keeps analysing while it waits and picks the music up on the next sample instead of lagging behind it. The gate is a named mutex, so it holds across the tray and the dashboard, and a process that dies mid-reaction releases it rather than freezing the lights. Every reaction writes a line to `nitrous.log`.
- **One loop owns the LEDs, and it lives in the tray.** The dashboard no longer starts its own copy of the saved pattern or its own profile watcher - the log showed two full Sound Sync loops writing the same keyboard, which is what made a reaction impossible to see. Its START/STOP, Mode, Speed and Sequence controls now write the request, and the tray's one-second poll starts, stops or replays it; the status line reads the saved state instead of a thread it does not own.
- **No pulse after a reaction.** The preset restore that runs two seconds after a mode change paints the saved 100 % over the keys, and a sound mode only writes when its level changes - so it sat on that brightness until the next beat, and the restarted pattern then wrote its own level a frame later. That was the 0-4 flash after every reaction. The restore now stands down while a light mode is running, and the follow-up rewrites the exact level the pattern last put out instead of restarting it: no engine reopen, no jump to either end.
- **The duplicate "Follow power mode and charger" switch is gone.** It sat above START/STOP and did one thing - remember a light mode per power mode and per AC/DC state - which the ceiling and the three REACTIONS switches already cover. Its row, handler and saved slots are removed; the old `KbLightMode_*` values are left in the registry, unused. A blank Custom sequence now falls back to `0 1 2 3 4 3 2 1` instead of running a mode that does nothing.

### Build & docs

- **This build names itself 1.14.5**, through the same assembly informational version, so the dashboard subtitle, the tray tooltip and the update check all report it.
- **The numbers above 1.14.5 are folded into this section.** Nothing was published, so 1.14.6 to 1.14.13 were working numbers for this same batch rather than releases; their changes are described here, and 1.14.4 below is the previous step.
- **The clean source folder is refreshed as `Nitrous-1.14.5-source`**, replacing `Nitrous-1.14.3-source`: the full tree without `bin`, `obj` or this fork's `restore-points`, so the build that produced this `Nitrous.exe` can be reproduced from it.
- **README and the project page carry 1.14.5**, and the README's capability table now lists the light modes, the per-mode breath ceiling and the reaction hand-back. The project page's own prose says the same in its cooling and lighting cards: the KB Breathe modes with the per-power-mode ceiling, the reaction that takes the keys from sync and hands them back, and CoolBoost's hooks - heat and load to engage, the measured noise line, and a release on load rather than on a temperature this laptop never returns to.

## 1.14.4 - 2026-11-24

### Cooling

- **CoolBoost now rides on the custom fan curve.** It was written as an Auto-only offset: the engine tested the curve branch first, the switch pinned the fan mode to Auto every tick, and the dashboard disabled Max and Custom while it was on. The boost is arithmetic - base speed in, a few points out - so it now lives where the base comes from, and every mode that writes its own speed gets it unchanged: the saved curve, the fixed custom sliders, and Auto. On a curve there is no mode change and no handover, so engaging it adds points to a write that was already happening; only Auto still has to take the fans from the EC to add anything, because Auto's own target cannot be read.
- **Quieter by default.** The headroom tops out at 4 % instead of 6 %, and the taper starts at 45 % base speed instead of 55 % - the band where one more point is heard and barely moves the temperature. App Boost keeps its 8 %: that is the loud mode the user asked for by picking the app.
- **It hands the fans back to the mode that is in force, not always to Auto.** Releasing, switching CoolBoost off, or picking another mode now restores the current mode - firmware Auto, Max, or the saved fixed speeds - instead of writing Auto over a choice made while the boost was engaged. A machine upgrading from the pinned build gets its old mode back once at startup, so it is not left on Auto for good.
- **The latch is one latch.** The 62 °C / two-tick engage and the 55 °C release are shared by every mode, so switching between Auto and Custom cannot make the same heat mean two different things, and the state is dropped while the switch is off instead of adding air the instant it comes back on.
- **Calibration wording follows the new behaviour.** The knee still caps the boost and never reduces a base the user set, and its verdict now says it stops pushing the fans, not just Auto.

### Build & docs

- **This build names itself 1.14.4**, through the same assembly informational version, so the dashboard, tray tooltip and update check all report it.
- **README, the project page and this changelog carry 1.14.4**; this section is the release note for the version.

## 1.14.3 - 2026-11-24

### Dashboard

- **The panel is square now; only the controls keep a curve.** The window frame, the nav rail and its tabs, the cards and tiles, the sliders and their thumbs, the combo popups and their items, the hotkey field, the colour chips and the code-built swatches, and the scrollbars all sit at a hard `0` corner. The two things that are actually pressed keep a small radius so they still read as controls rather than cut boxes: the toggle track is 4 px with a 2 px knob (a rounded rectangle, not an ellipse), and both button styles - the quiet `GhostBtn` and the accent `AccentBtn`, its hover overlay included - are 3 px. Nothing else in the window carries a curve.
- **The surfacing work from 1.14.2 is untouched.** This pass changed shape only: the opaque fill, the single lit rim, the accent wash behind the open tab with no outline of its own, the slider thumb's drag animation and the one 9 px segment glow all behave as before.
- **The fan-curve editor keeps its own shape.** `FanCurveWindow` is a separate window with its own 2 px radii and was deliberately left alone, so editing a curve from the Fans page still looks like the editor it was.

### Build & docs

- **This build names itself 1.14.3** through the assembly informational version, so the dashboard subtitle, the window title, the tray tooltip and the update check all report 1.14.3 with no separate constant to keep in step.
- **README, the project page and this changelog carry 1.14.3**; this section is the release note for the version.
- **A clean source folder is shipped alongside the binary** - the full tree without `bin`, `obj` or any other build output - so the build that produced `Nitrous.exe` can be reproduced from the archive.
- **The screenshots are this build.** `assets/dashboard.png`, `gpu.png`, `keyboard.png` and `settings.png` were rendered from 1.14.3 by the app's own offscreen capture mode, not the desktop, so they carry the squared panel, the 4 px toggles and this machine's real readings. `assets/showcase.png` puts the four tabs side by side on one dark plate, and the README now leads with it instead of the four 23 %-wide thumbnails. The project page's captions were corrected to the machine they were actually taken on (ANV15-52, RTX 5050 Laptop).

## 1.14.2 -

### GPU

- **The GPU power limit control is gone.** On this class of laptop vBIOS the power table has no TGP row, so the driver refuses every runtime limit write and the card could only ever say so; a control that cannot move the limit is worse than no control. The card, its settings, its NVML write path and the re-apply at logon are removed with it. The enforced limit is still reported on the GPU tile.

Fixes

- **The CPU temperature is real now.** On this ANV15-52 the EC's CPU sensor (AcerGamingFunction `0x0101`) answers a fixed 25 C whatever the load - the GPU sensor and both fan tachometers on the same interface are correct. The CPU tile, the graph, CoolBoost and the fan curve now read `IA32_PACKAGE_THERM_STATUS` (MSR 0x1B1) through the PawnIO IntelMSR module Nitrous already ships, and keep the EC value on machines where that sensor is not available.
- **CoolBoost is quiet now, and only runs when the machine is actually hot.** The trigger was 52 °C and the release 45 °C, but this laptop's dGPU sits at 52-54 °C doing nothing and never comes back below 45 °C at idle - so the boost engaged on an idle machine at logon and stayed engaged, holding the fans at a 35 % floor all day. It now engages only after the CPU or GPU has held 62 °C for two ticks, hands the fans back below 55 °C, and fades in two points per tick (1 %/s) instead of stepping up 20 at once. The absolute 35 % floor is gone: the boost is extra air on top of what the curve asks for and never a speed the curve did not want.
- **CoolBoost spends RPM only where the heat is.** It adds 2 % on the hot side at the trigger and at most 6 % by 84 °C, and it hands most of even that back once the curve is already past 55 % - the band where one more point is heard as noise and barely moves the temperature. Each fan now follows its own sensor's curve: before, both fans were pinned to the hotter side's speed, so a cool GPU was dragged up to the CPU fan's RPM for cooling it did not need. A sensor that reads nothing takes the other side's curve rather than writing 0. Above 85 °C the fade-in is skipped, so the fans still go straight where they are needed.
- **The panel is solid now.** The painted glass, the translucent cards and the specular band are gone: the window is one opaque fill with a single lit rim, and cards sit one step lighter with an opaque gradient. With nothing left to see through, the window is no longer layered (`AllowsTransparency` off), which hands the whole surface back to hardware rendering instead of WPF's software composition path. The panel is square - the window, the cards, the action segments, the sliders, the chips and the bottom tabs - while the toggles keep a 4 px track and the buttons a 3 px corner so they still read as controls, with the chosen segment filled edge to edge and lined in a held-back accent. The open tab lights only its icon and label in the accent colour - no tile wash, outline or underline. The window also draws its own frame now, so Windows no longer adds its light native edge across the top. A selected option fills its whole square with the accent wash and is lined with the accent itself, with no cut-off corner and no halo. Every tab now opens with one sentence saying what it is for. Pages fade in over 140 ms on a switch and nothing animates afterwards. All of it follows the chosen accent, surface and card presets.
- **A slider answers the hand, and only the choice in force glows.** The thumb grows under the pointer, turns accent and glows very faintly while it is dragged, and settles back when released - two short scale animations started by the pointer, nothing looping and nothing running on a timer. The only other glow in the window is a 9 px accent shadow at 26% on the selected power or fan segment; no card, page or scrolling surface carries an effect.
- **The quiet text is readable on every surface.** The three low-emphasis text shades were raised so each clears 4.5:1 against the lightest card any theme preset can produce - the dim shade was 2.97:1 there, which made the history chart's "2 min" span and peak reading hard to read on the Slate and Graphite surfaces. Hierarchy is unchanged: primary, strong, body, secondary, muted and dim still step down in that order.
- **CoolBoost can be calibrated to the machine it runs on.** A `CALIBRATION` button under FANS holds four fan speeds under a steady CPU load and records the temperature and the tachometer reading each one settles at, then says where the curve went flat: the speed past which another step spent RPM for under two degrees. It runs itself the first time CoolBoost is switched on, since that is the moment there is no curve for the machine yet, and the button becomes `RECALIBRATE` once a result is saved. A step is only judged once the fan ramp has actually reached it, so a step is never measured while the fans are still moving, and two missing CPU-temperature readings stop the sweep with that as the stated reason instead of inventing a curve from nothing. Noise cannot be measured from inside the app - there is no microphone and the room decides how loud a fan is - so RPM is the stated proxy, and it is the honest one, because RPM is what makes the sound. The answer is saved as `CoolBoostKneePercent` and the boost never pushes Auto past it, so the extra air stops where it stops paying and the RPM it no longer asks for is the noise nobody hears. It runs in the dashboard, which borrows the fans from the tray's engine through a short lease renewed on every tick, so a sweep that is stopped, fails or dies with its window hands them back on its own; it takes about two minutes, stops on the button or on window close, and puts the fans back the way the user left them. The load is spread over half the logical cores at normal priority rather than every core at above-normal: that still holds a steady heat for the fans to answer, but it leaves the desktop, and the EC reads the sweep itself depends on, running instead of pinning the machine at 100 % for the whole run. A sweep that fails or overheats saves nothing and leaves the taper as it was.
- **App boost.** A switch under FANS takes one or more picked programs (the game's .exe): while one of them is running, Nitrous switches to the hottest power mode the model offers - Turbo, or Performance where Turbo is not - and unlocks the fans: each one follows its own curve plus 8 %, with no calibrated knee cap and no taper for an already-loud curve, so the fan over the heat answers it instead of arriving in steps while a cool side keeps its own (lower) RPM. A cool machine keeps the firmware's own Auto curve: the unlock only starts at 62 C and is handed back below 55 C, with the state held in between so the fans do not flick between the two curves. When the last one closes it puts back the power mode and fan mode that were there, except for whichever of them the user changed while the boost was running. It lives in the tray, so it keeps working with the dashboard closed, and the pair to restore is kept in settings, so a tray that restarts mid-game still restores the user's own modes instead of the boost's. A sweep takes precedence: it is measuring, and a boost would change what it measures.
- **Opening the dashboard no longer spins the fans up.** With CoolBoost Auto on, the window asked for fan mode Auto as it was built - even though the tray already held it there - which put the EC's own fan curve in charge for the couple of seconds before the tray wrote the boost speed back. It now only changes the mode when the saved mode is something else.

## 0.14.1 - 2026-11-16

**pr4u\_'s fork.** The build now names itself: `Nitrous 0.14.1` with `pr4u_'s fork` in the dashboard subtitle, the window title and the tray tooltip, so a fork build is never mistaken for upstream.

### Dashboard

- **Squared, lightly curved cards.** Every container sits at a 4 px radius - cards, tiles, buttons, the power and fan switchers, dropdowns - instead of the old mix of pill and hard-corner shapes.
- **The CPU and GPU tiles are slimmer.** Each carries a 2 px accent edge across its top and shows just the label, load, fan RPM and a larger temperature; the shared two-minute temperature graph sits underneath them and plots both series on its own baselines.
- **The header rule is a scroll gauge.** It starts as a short accent line and runs out to the full width as you reach the bottom of a page. Its height never changes, so nothing shifts while you scroll.
- **No grey scrollbars.** Every page still scrolls by wheel, trackpad and touch, but the rail is hidden and the accent rule does the telling.
- **The active tab is marked three ways** - accent icon and label, a wash behind the tab, and an accent underline - while the inactive tabs stay legible against the dark rail.

### OPTIMIZATIONS

- **The card no longer asks you to guess.** It is titled `MEMORY & TEMP FILES` and splits into two labelled actions: `Free the ticked memory lists` with a **FREE MEMORY** button, and `Delete temporary files` with the measured size beside a **DELETE** button. The auto-run switch reads `Free memory automatically`, and its tooltip says temporary files are never removed on its own.
- Status lines say which tool ran and what it left alone: freeing memory reports "Freed 512 MB of memory. No files were deleted."

### Performance check

- **A bounded load that says what is limiting the machine.** `RUN CHECK` under POWER \& PERFORMANCE loads every CPU thread for 60 s and reports the effective clock it settles at, the peak it started from, the drop between them, the package temperature and the fan speed - then names the limiter: a clock that falls on a cool chip is a power limit, one that falls at 92 °C or more is heat, and one that holds is neither. The dGPU is included when it is already awake and explicitly reported as asleep when it is not, because a measurement is never a reason to wake it.
- **It costs nothing until pressed.** No timer, no polling and no thread exists outside a run; the load threads stop on the button, on window close, or at the end of the minute, whichever is first.
- **`Nitrous.exe --perfcheck [seconds]`** runs the same check headless and writes the per-second readings to the log, so a run can be reviewed later or compared against a change.

### Fans

- **CoolBoost for Auto mode.** A switch under FANS that asks the firmware for extra fan on top of Auto: 6% once the CPU or GPU passes 52 °C, rising to 20% by 80 °C, tapered back when Auto is already loud, and handed back to the firmware below 45 °C. The boost is measured from the higher of the two curve targets, so a hot GPU under a cool CPU still gets air, and it ramps like the custom curve so it does not step audibly. Turning it on moves the fans to Auto and holds them there - Max and Custom are shut, and the fan hotkey says so - because CoolBoost has nothing to add to either. The mode the fans were on is remembered and comes back when the switch is turned off, so the Auto hold never quietly replaces a saved Max or Custom. It rides on the existing two-second fan engine: one temperature read per tick, cached curves, a write only when the speed really moves, nothing at all while the machine is cool, and a release on shutdown. Unlike the firmware CoolBoost card, this one works on models whose APGeAction function 7 is not CoolBoost, because it only asks Auto for more air rather than changing a firmware feature.
- **Curve defaults sit where the sensors actually are.** The CPU curves now start at 40 °C and the GPU curves at 45 °C instead of 30 °C, and the idle band asks for 10 to 20 points less at every profile. This generation idles the GPU at 52-54 °C and the CPU in the fifties, so a curve anchored at 30 °C was already asking for half its speed on a desktop. The top of each curve is unchanged, so nothing is given up under real load; Turbo no longer starts at 50 % before the first degree of heat.
- **Rises arrive in steps, not lurches - while the chip is cool.** A rise is immediate in intent, but below 55 °C it is handed over in at most 20 points per two-second tick, the allowance widens with heat (32 points at 60 °C, 43 at 65 °C), and from 70 °C it is not capped at all, leaving roughly 25 °C of headroom before throttle. A curve corner or a profile switch used to ask for thirty or forty points in a single write - that write is the step people hear. The widening matters more than the cap: a typical 20-40 point jump is one or two writes anywhere, and a full-scale jump is a single write across the entire warm band.
- **Small moves never reach the firmware.** A fan command is only written when a fan moves two points or more, so a curve walking down a degree at a time no longer sends a WMI write per tick.
- **Curves are parsed once, not every tick.** Both curves are cached per profile and rebuilt only when the saved value changes, and the interpolation is a plain scan over the already-sorted list instead of an `OrderBy().ToList()` per call. A curve tick is two cached registry reads plus two scans; CoolBoost reuses the same cache instead of keeping its own.
- **The curve editor costs less to drag.** The waypoint rings and dots are built once per point set and moved afterwards, instead of being destroyed and rebuilt on every mouse move; a drag also survives the pointer leaving the plot (the node at an edge used to be dropped), the value tooltip stays inside the graph, and SAVE \& APPLY now enables the curve override it applies rather than leaving the manual sliders in charge.

### Updates

- **The fork no longer takes upstream's releases.** The updater was still pointed at `jeremyaliparo/nitrous`, so "Check for updates" would have offered - and installed - a stock Nitrous over this build, replacing the dashboard, CoolBoost, its Auto lock and the retuned fan curves with no sign that it happened. Checks now use the fork's own repository (`CHARVICK2/nitrous`), and when none is configured the check fetches nothing at all and says why instead of falling back to upstream. `UpdateRepo` under `HKCU\Software\Nitrous` overrides the slug without a rebuild; the resolved repository is listed in the diagnostics export.
- **Release tags must be versions to be offered.** A tag such as `1.14.1_Fork` is not comparable - read loosely it would look newer than the installed `0.14.1` and the updater would offer a downgrade to a build the installation has already superseded. Such tags are ignored with a note in the log rather than guessed at; releases tagged `X.Y.Z` (or `X.Y.Z-test.N`) are offered with their published SHA-256 checked before anything is replaced.

### Resource use

- **Registry reads are cached for 400 ms.** The dashboard was opening HKCU\\Software\\Nitrous about six times a second and the tray four times per tick; writes still invalidate the entry, so hotkeys land as before.
- **Profile sync runs at 1 Hz instead of 2 Hz**, halving the display and refresh-rate probes behind it.
- **The memory line repaints only when the number changes**, instead of rebuilding a string and re-laying-out text twice a second.
- **Battery WMI reads every 5 s instead of 2 s** - charge and discharge rates do not move faster than that, and each read constructed a ManagementObjectSearcher.
- **Cold pages are handed back**: the tray trims its working set after two minutes and every 30, and the dashboard trims whenever it is hidden. Measured here: tray 64 MB -\> 30 MB after a trim, dashboard CPU 6.9% -\> 5.0% of one core while open.

### Fixed

- **A duplicated temperature graph.** The dashboard briefly carried sparklines inside both tiles and the shared chart below. The tiles show numbers; the chart shows the history.

## 0.14.0-test.3 - 2026-11-14

### GPU

- **The NVIDIA hotkey registers on every machine now.** Its registration had been placed inside the lighting branch, which only runs on four-zone keyboards, so a single-colour keyboard (lori's AN517-51) never bound it - which is why the button worked while the hotkey did nothing: the dashboard finds the Control Panel on its own.
- **A failed detection is no longer remembered for the session.** The tray starts at logon, when the Start apps list can still be empty; caching that miss kept the hotkey and the tray entry away until the next restart. Only a hit is cached now, and a press retries the search.
- Every hotkey logs `Hotkey: <name> bound to <binding>.` when it registers, so a binding that does nothing is visible in the log instead of silent.

## 0.14.0-test.2 - 2026-11-14

### GPU

- **The NVIDIA Control Panel is found on machines that only have the Store build.** lori's laptop has no NVIDIA App, and its Control Panel is the packaged version: no exe under Program Files and no Start Menu shortcut, so the GPU card never appeared. Detection now also searches the vendor folder for `nvcplui.exe` by name and, as a last resort, asks the Start apps list - the only place a packaged app appears - then launches it through `shell:AppsFolder`. The log records what was found and which route found it.

## 0.14.0-test.1 - 2026-11-14

### GPU

- **Open the NVIDIA App from Nitrous.** A card at the bottom of the GPU page opens the NVIDIA App, or the older NVIDIA Control Panel on machines that still have it, with a rebindable hotkey (**Ctrl + Alt + N** by default). The card, the tray entry and the hotkey only exist when the software is actually found: the App's install path first, then the Start Menu shortcuts, which also cover the packaged Control Panel. Nitrous launches it and stays out of the way - driver settings remain the vendor's business.

## 0.13.1 - 2026-11-13

### Update

- **An update no longer leaves Nitrous stuck in Task Manager.** The updater replaces the running executable by renaming it, and a single-file app reads its assemblies from that file, so anything the old process had not loaded yet becomes unloadable. With GPU clock management off (the default) the first such load was the GPU manager during shutdown: teardown threw, the final `Exit` was skipped, and the process stayed alive holding the single-instance lock. The replacement then waited a minute and gave up, leaving a tray-less `Nitrous.exe` and a relaunch that refused to start until it was killed by hand.
- Shutdown now exits whatever happens, every disposal is guarded, and a restart that cannot spawn its replacement stays open instead of exiting into nothing.
- A replacement that has waited 30 s for the instance it is replacing now ends that instance and takes over. **Updating from 0.13.0 therefore pauses for about 30 seconds after the download**, with no tray icon, while that happens; it is the handover, not a freeze. From 0.13.1 onwards the update is immediate again.

## 0.13.0 - 2026-11-13

### Appearance

- **Background presets.** SETUP \> APPEARANCE gains a Background list: **Midnight** (the shipped dark grey), **Black**, **Graphite**, **Slate** and **Navy**. Each preset rebuilds the card, hover, border, grid and toggle shades around the window colour, so text contrast holds and nothing loses its edge. Presets rather than a colour picker because those surfaces are built to match the window colour, and an arbitrary pick could leave the labels unreadable.
- **Sections.** A second list sets the card surface on its own: **Default** keeps the card that belongs to the chosen background, or pick Black, Graphite or Slate. The shades that sit on the card are lifted from it, so a section colour never leaves its controls without an edge. Background and Sections are stored separately and both are restored at startup.
- **Font.** A third list sets the UI font, applied to the dashboard and the fan-curve window alike. It is built from the fonts this machine actually has: Windows default, Segoe UI, Bahnschrift, Calibri, Tahoma, Trebuchet MS and Inter, plus Cascadia Code, Cascadia Mono, Consolas, JetBrains Mono, Iosevka NF and Fira Code as code faces when they are installed. A family that is not installed is not offered, and a saved choice that has since been removed falls back to the Windows font and says so in the log.
- The header subtitle now wraps instead of being cut at the card edge, and the fan card's caption row has its own column, so a wide or monospaced font no longer clips either.

### Cooling

- **CoolBoost, where the firmware has it.** A switch on the DASH fan card raises Acer's own fan speeds. It appears only when APGeAction function 7's marker says that function is CoolBoost (the AN517-51 answers 1, the 16S and the ANV15 line answer 0). On firmware that uses that function for the operating mode the control stays hidden, because writing it there would change the mode.
- The switch hides in Max, which already runs the fans at full speed, and the state is read back from the firmware after every write and every profile change, so it cannot show a state the firmware refused.

### Docs

- The README claimed compatibility with 2021+ models; a 2019 **AN517-51** runs it, added to the confirmed list. The compatibility text now says the protocol decides, not the year.

## 0.12.0 - 2026-11-13

### Dashboard

- **CPU and GPU usage** now sit beside the fan speed on the two cards: CPU from the idle/total time between polls, GPU from the same NVML reading the GPU page uses. GPU usage reads `--` while the dGPU is in D3, because Nitrous will not wake it to take a measurement.
- **A two-minute history** under the cards: 60 samples at one per 2 s poll, 20-100 C, right-aligned so the newest sample is at the edge. A sleeping dGPU leaves a gap rather than a drop to zero.
- The history also reports the **peak** in its window - highest CPU and GPU temperature, highest fan speed and highest usage - reset as the window rolls.

### Setup

- **Custom boot logo.** SETUP \> STARTUP shows the picture Acer's firmware reads at power-on and replaces it with your own. Any picture is accepted and re-encoded to a baseline JPEG (or a GIF if the encoder produces anything else), scaled to at most 40 % of the panel so the firmware's decoder takes it. REMOVE deletes the picture and brings Acer's logo back. The card only appears where the firmware advertises the feature: SMBIOS record 0x0D or the BIOS setup's switch answering 0/1.
- The write is a file on the EFI system partition, not a BIOS change: temp file, flush, rename, read-back hash check and a free-space guard, and the firmware switch is remembered so REMOVE puts it back. Wiping or reinstalling the OS removes the picture with the partition.
- **Battery health**: design capacity, what the pack holds now and the cycle count, in the same card as the 80 % charge limit. Read once when the dashboard opens, from the battery's WMI classes, with `powercfg /batteryreport /xml` as the fallback for drivers whose `BatteryStaticData` class fails to instantiate (the AN16S-61 is one).
- The page reads as sections now: one spacing rule for the labels, one gap between cards, and the battery rows are a single block. `EXPORT DIAGNOSTICS` became `EXPORT ZIP`, which is what it does and no longer clips its own label.

### Lighting

- **The saved lighting is re-applied after a power-mode change**, two seconds later so Acer's acknowledgement has finished. The firmware lights the keyboard on a mode change even when the saved state is off, and on models with a controller the flash left its colour behind; until now nothing put the preset back until the next manual edit. The same restore runs at startup.
- **The Fn-brightness hint no longer returns after a slider is moved.** The sliders write the lighting controller while the Fn keys write a separate EC register, so moving a slider left the register untouched and the hint reappeared on the next open. A slider move now applies its level to that register too - snapped to its five steps and debounced, because each write opens the EC HID - and both sides are compared on those same five steps.

### Diagnostics

- **EC probe version 13** asks the firmware about CoolBoost the way Acer's own software does: APGeAction function 7's marker (1 = CoolBoost, 6 = the operating mode) and, when it is CoolBoost, sub-function 2's state. Both answers and a verdict go into the JSON and the text report.
- The boot-logo preview no longer throws when the EFI partition cannot be read, which happens on a dashboard opened without elevation; it shows no preview and logs the reason instead.

## 0.11.0 - 2026-11-09

\<!-- release-name: Total Lightning Control --\>

### Lighting

- **Screen sync.** The four zones follow the colours on screen, with a **Screen saturation** slider (0-200 %), a brightness cap and a **Follow** target (`Keyboard` or `Keyboard + lid logo`). It is a software effect: the tray keeps writing while the dashboard is closed, and turning it off restores the saved preset. Protected content and true fullscreen can block the capture; it is not a firmware effect.
- **Pulse with sound** on top of screen sync: the screen supplies the colours while the system audio scales their brightness, with a **Silence floor** (0-10 %) so hits can fall fully dark or keep a dim glow.
- **Sound sync** is its own source, taken from WASAPI loopback (system audio, never the microphone). **Peak** follows loudness, **Spectrum** splits bass / low-mid / high-mid / treble across the zones, **Beat** lands on kick onsets, and **Vibe** is a three-layer engine ported from the MIT-licensed KB-Breathe. A shared **Sensitivity** slider sets the threshold, and 16-, 24- and 32-bit mix formats are accepted.
- **Vibe is the default on five-step keyboards.** A kick holds step 4 for about 110 ms and then drops straight to the base level, so the backlight goes 4 -\> 0 instead of walking 4-3-2-1. Hi-hats give 3, sustained vocals 1-2, and silence gives 0. Levels map 1:1 onto the firmware's 25 % steps.
- **The active preset is the sync base.** Global contributes its colour and effect, Area its zone colours and Dynamic effect, and brightness follows that preset's slider. Switching Global/Area no longer suspends sync; the source is remembered and resumed.
- With sound sync on, the **firmware keeps animating the selected effect** while the audio drives its brightness, and both effect and speed stay editable. The **lid is written once as Static**, because the cover logo stutters when its brightness or speed is rewritten per frame.
- Sync **pauses for 1.5 seconds during a power-mode flash** so the controller's acknowledgement is not overwritten, and it keeps working from Area / Keyboard as well as Global.
- The **lid-logo check writes green** and asks again once for older answers: red is already in the power-mode palette, so it proved nothing on a Performance machine. A lid that only follows the power-mode key is explained and its controls are hidden.
- **Fn brightness is respected.** The LIGHT page reads the EC level once on open and, if it differs from the saved preset, says so under the slider instead of overwriting it. The saved preset is applied once when the tray starts, not every time the dashboard opens.

### Keyboard

- **Backlight brightness on models without a lighting controller**, for example the single-colour ANV15-52: a five-step row (`Off`, `25`, `50`, `75`, `100`) in Setup \> KEYBOARD, using the EC HID interface where the model has one and `APGeAction` where it does not. Values snap to the firmware's levels, and toggling auto-off no longer resets the brightness.
- **Sound sync on that same five-step path**: Setup \> KEYBOARD \> **Pulse with sound** drives the backlight from the system audio with **Vibe**, **Beat** or **Peak**, and restores the chosen level when it stops. The pulse reaches 0 between hits rather than stopping at 25 %.

### Hotkeys

- Four new global bindings: **Cycle Fan Mode** (Auto -\> Max -\> Custom), **Screen Sync**, **Sound Sync** and **Next Lighting Effect**. All are unbound by default, confirm with an OSD, and the two lighting ones are hidden where the keyboard has no RGB zones.
- The **Global Hotkeys** card is grouped by where each action applies (WINDOW, DASHBOARD, LIGHT PAGE), with a separator and a one-line description for every binding.

### Dashboard

- The **Whisper Mode** label follows the request immediately, so it no longer vanishes while Quiet is still asking for it.

### Website

- An **interactive simulator** renders the dashboard, the four zones, the lid logo and the sync behaviour in the browser, linked from the header and the hero.
- The README and site describe the screen and audio sync as **TOTAL LIGHTNING CONTROL**.

### Diagnostics

- **EC probe version 12** records the keyboard type and both brightness paths, plus which one the model uses, so coverage can be mapped from a report without writing anything to the hardware.

### Build

- The executable carries **Jeremy Aliparo** as company and author, a copyright line and a one-line description.

## 0.10.0 - 2026-11-08

### Lighting

- The `KB` page is now `LIGHT`, and it drives the lid's cover logo as well as the keyboard. Both use the keyboard's own HID controller: no Acer service, driver or pipe is involved.
- **Global** and **Area** are two presets. Opening one applies it: Global writes both devices, Area re-applies the keyboard and the logo from their own settings. They keep separate settings, and the preset in use is remembered and applied on the next launch.
- **Global speed has five steps, each a matched pair** captured from the OEM software: the keyboard takes 1/3/5/7/9 while the cover logo takes 1/2/3/4/5. Sending the same number to both made the two drift apart above 5, because the logo has five steps and the keyboard nine.
- Colour applies to **Static** only. The animated effects run their own palette, so Global greys its colour to `Auto` and the Dynamic panel does not offer one.
- **Static** keeps the four per-zone colours; **Dynamic** sets one effect across all four with its own speed (1-9). Switching between them applies the selected one immediately, and Dynamic no longer lists Static, which is not an animation.
- The Area tab is a single card: the Keyboard/Cover logo selector sits at the top under a `DEVICE` label and a hairline, then the mode selector, then the settings. Brightness comes before Speed in every view, and the segmented buttons carry icons.
- A **single-colour keyboard** gets one Colour chip instead of four zone swatches that cannot work.
- The cover logo supports `Static`, `Breathing` and `Neon`; Breathing and Neon cycle their own palette (the colour reads `Auto`) and the logo has five speed steps. Selecting an effect it does not implement leaves it on its previous mode, which is what the OEM software does.
- **The lid logo is confirmed once.** On the first visit to Lighting, Nitrous writes a test colour to the lid and asks whether the "N" lit up. The answer is remembered, nothing further is written if it did not, and the check can be repeated with **TEST LID LOGO** or **CHECK AGAIN**.
- **Power mode change flash**, on by default, reproduces the OEM acknowledgement: the keyboard blinks in the mode's colour, and the firmware brings the power/mode key and the lid with it. The controller looks the colour up in a fixed palette, so the values Acer sends are used - white, orange, red and violet; anything else falls back to orange.
- The keyboard and the cover logo animate on independent controllers, so their pulses are not phase-locked. The Global card says so rather than promising a synchronisation the hardware does not have.
- Keyboard backlight auto-off moved to Setup, next to the hotkeys.
- A model with no reachable keyboard-lighting controller gets **no LIGHT tab** instead of a page of disabled controls. Its Fn keys may still change the backlight, but no user-mode interface exposes that, so there is nothing a control could do.

### Appearance

- Nitrous takes its accent colour from seven fixed accents on the Setup page, plus `Auto` (follow Windows) and a **custom picker for any colour**. The choice is remembered; a custom colour is stored as its hex.
- Custom colours added with **Add to Custom Colors** are remembered across sessions and shared by every colour picker: accent, Global, keyboard zones and cover logo.
- The accent is contrast-checked before use, and every colour in the interface comes from one palette rather than \~270 literals. Status colours stay fixed, so a temperature crossing a threshold looks the same whatever accent you pick.
- The GPU page's **APPLY** button follows a live accent change instead of keeping the one it started with.

### Hotkeys

- `Ctrl + Home` opens the dashboard out of the box, seeded only on a machine that has never stored a dashboard binding, so a binding you cleared stays cleared.
- Cycling the power profile stays unbound by default: changing a machine's power mode from a key press you forgot you set is a worse surprise than having no binding.
- The binding boxes live on the Setup page and are taller, so a shortcut reads as a key rather than as a text field that happens to contain one.

### Quiet mode

- Quiet now also tells NVIDIA's driver that a client asked for WhisperMode, which is what the NVIDIA App reads before it offers its WhisperMode controls. It does not change the power cap or the fans.
- The POWER row says `Whisper Mode: On` while it is requested, and the label disappears as soon as another mode releases it.

### Setup

- A new `KEYBOARD` section holds the global hotkeys, Sticky Keys and the keyboard backlight auto-off.

### Updates

- A test build is told plainly what it is when a release exists: "You're running a test version of Nitrous (…). The release version … is available on GitHub." Stable installs keep the prompt they have always had, and a release outranks a test build of the same version.

### Diagnostics

- EC probe version 11 lists Acer's own HID interfaces (`1025`, `0CF2`) and the keyboard controller vendors Acer ships (`04F2`, `05AF`, `0D62`). That separates "this model has no lighting controller" from "this model's keyboard is a USB device Nitrous does not speak".

### Not in this release

- **PL1/PL2 are not adjustable.** They need MSR `0x610`, which is ring0, and shipping a kernel driver for one setting would change what Nitrous is. The EC table some models expose is a capability record, not the applied limits. ThrottleStop remains the right tool for that.

## 0.9.0 - 2026-11-01

Nitrous 0.9.0 is the first release for external testing. It is not a stable release: several controls depend on firmware that varies between models, and a few are still out of reach.

### Power modes

- `QUIET / BALANCED / PERFORMANCE / TURBO` now actually change the laptop's operating mode, and the enforced GPU power limit follows it. On the AN16S-61 that is 80 / 85 / 100 / 115 W.
- Nitrous used to write the Acer WMI misc register for this. The firmware stores that value and echoes it back but does not apply it, so the buttons looked like they worked and changed nothing. On models with an embedded-controller HID interface the mode is set there instead, and the mode is read back after every change so a refused one is never shown as active.
- Models without that interface keep the WMI path.
- That path is not a fallback in name only. On an ANV15-41, which has no embedded-controller interface, `Performance` moves the enforced limit to 65 W ΓÇö confirmed with `nvidia-smi`, not assumed from the register.
- Turbo is offered whenever the channel Nitrous actually uses lists it, not only when the WMI register advertises it, so models that used to hide the button now show it. A failed read is retried instead of being remembered for the session.

### Fans

- Fan curves rise instantly but no longer fall instantly. When the target drops, the fans hold for 3 seconds and then step down at a chosen rate, so a short burst of load no longer makes them rev up and drop again.
- **Ramp down** in the curve editor: `Off`, `Gentle` (5 %/s), `Balanced` (10 %/s, default) and `Fast` (20 %/s). `Off` keeps the previous behaviour.
- The ramp never applies at or above 90 ┬░C: the fans go straight to the curve's speed.
- The curve editor now uses the dashboard's colours instead of the old blue theme.

### Keyboard lighting

- The `KB` page can set the keyboard's four lighting zones, an effect, and brightness. Static colours are per zone; an effect applies to all four.
- An `ALL` tile beside the four zones sets every zone to one colour in a single pick, which is what most people want. The tile previews the four zones as a gradient, so a mixed setup is visible without opening each one.
- This talks to the keyboard's own HID controller (an ENEK interface). The Acer WMI lighting methods store values the firmware never applies, so they were not usable for this.
- On models without that controller the card appears disabled, so an absent feature is not mistaken for a broken one.
- The four zones are also withheld when SMBIOS reports a single-colour keyboard, so a model that can only light one colour is not offered four swatches that cannot do anything.
- **Auto-off** turns the keyboard backlight off after a chosen time (`Never`, 30 seconds, 1 minute, 5 minutes). The controller takes brightness and auto-off in one write, so Nitrous reads the current level first and keeps it rather than guessing.
- The auto-off is now read back after it is written. A controller that answers "done" but has nowhere to store the value is disabled with an explanation, instead of accepting the change and doing nothing.
- Opening the dashboard re-applied the lighting, which switched the backlight back on without re-arming the auto-off, so the keyboard stayed lit until the timeout was picked again. Any lighting change now re-arms the saved auto-off, debounced so dragging the brightness slider costs one write rather than one per tick.
- Where there is no embedded-controller interface, the same 30-second auto-off is a firmware timeout reachable over Acer's `APGeAction`. Nitrous sets that too and reads it back, so the feature now works on models that only expose it that way. That path is on/off at 30 seconds rather than a list, and the backlight returns on the next key press after the timer has already switched it off ΓÇö the firmware's behaviour, not a Nitrous choice.

### Accessibility

- **Sticky Keys** on the `KB` page: the Windows setting that lets you press one key at a time for shortcuts. It is a per-user preference rather than firmware, so it works on every model. The flags are read from Windows before changing them, so the confirmation and sound preferences are kept.

### Battery and USB

- **USB Charging While Off** on the Setup page: keeps charging USB devices while the laptop is off, stopping at 10 %, 20 % or 30 % battery. Nitrous reads the firmware's current state when the page opens, and the controls stay disabled on models that do not implement it.
- The state is validated before it is trusted. A firmware that answers something other than on or off is treated as not implementing the feature, rather than that value being read as "off" and offering a toggle that cannot work.

### Other Nitro models

- Nothing is keyed to a specific model. At startup Nitrous reads what the laptop reports ΓÇö its Acer SMBIOS tables, which Acer WMI methods exist, whether the embedded controller has a HID interface and which modes it lists ΓÇö and picks the mode channel from that. An unlisted Nitro that follows the same protocol works without a new build.
- The only per-model data is a short list of firmware quirks that cannot be probed; a model that is not on it gets the plain protocol.

### GPU page

- The GPU page reports the power limit the laptop is enforcing (`draw / enforced / max W`) and never writes it directly.

### Dashboard

- Disabled toggles now look disabled. The toggle style had no disabled state, so a control the model does not support looked exactly like one that worked. The same style is used by CPU Power, Battery Limit, USB Charging and GPU clock ownership.
- A disabled control's tooltip now appears. WPF hides tooltips on disabled elements by default, so the explanation of why a control was unavailable could never be read.
- The Dashboard scrolls. The custom fan section was cut off at the bottom on shorter windows.
- The `KB` page scrolls too, for the same reason, and hotkey text is centred in its box instead of sitting against the left edge.
- The GPU temperature no longer shows `--` while the GPU is awake: the embedded controller reports 0 on some models, so the driver's reading is used instead when it is available.

### Display

- The refresh rate is a list of the rates the display actually advertises, instead of Auto / 60 / Max. `Auto` uses the rate you chose on AC and 60 Hz on battery.
- The current rate is shown next to the `DISPLAY` label, so the choice and what the screen is actually running are both visible.
- **LCD Overdrive** on the Dashboard, beside the refresh controls. Overdrive is a property of the panel rather than the model, so the control only appears where the firmware reports the panel supports it; where it does not, the whole row is collapsed instead of leaving a gap.
- Refresh and overdrive are two rows in one card, each with its label on the left and its control on the right, and the selected rate is centred in the list rather than pinned to the left edge.
- A panel without overdrive can answer the same `0` as a panel that has it switched off, so the change is read back after it is written. A panel that ignores the write is hidden with a log entry instead of looking like it worked.

### Diagnostics

- New **EC PROBE** button writes a read-only report of this machine's Acer firmware: the WMI classes and method IDs it exposes, the EC HID interface and the modes it lists, the SMBIOS gaming version, the sensor addresses Nitrous uses, and the power-mode and supported-profile registers. It never calls a `Set*` method. Reports are saved to `%LOCALAPPDATA%\Nitrous\ec-probe`, so a report from another Nitro model can be compared against one that is known to work.
- The probe also reports the keyboard backlight: the SMBIOS colour count, whether the EC HID and ENEK interfaces are present, and a read-only sweep of `GetGamingKBBacklight`. That is what shows whether a model without the EC interface can still set the auto-off over WMI.
- **Export Diagnostics** now includes the newest EC probe report. It is written to a separate folder, so it used to be missing from the bundle even when someone had just run it.
- The probe covers more of the machine: the fan behaviour, speed and table, the battery interface, every Acer-vendor HID interface by usage page, and the keyboard auto-off state. Both `APGeAction` and `AcerGenericMethod` are swept, because they are separate function spaces and reading the wrong one answers `0xE1` for everything.
- Every call records why it failed rather than reporting a silent null, and answers that are byte arrays are reported as hex instead of being dropped.

## 0.8.5 - 2026-10-27

### GPU page

- `RESET` and `APPLY` share one compact action row inside `CLOCK OFFSETS`.
- Offsets are positive-only: core `0..300 MHz`, memory `0..1000 MHz`, displayed with a `+` prefix. Negative values saved by older versions are clamped to `0` on first run.
- A sleeping dGPU is detected from its Windows power state instead of by probing it, so Nitrous no longer wakes the GPU just to find out that it is asleep.
- The clock watchdog skips its check when the active profile is `0/0` and Nitrous owns no offset. On battery this removes the wake that used to happen every two minutes.
- `Deep GPU Telemetry` polls only while the GPU page is open, and an asleep GPU shows `Asleep` instead of stale readings. It still turns itself off automatically if the GPU is powered but NVML stops responding.

### Hotkeys

- Editing a hotkey on the `KB` page applies immediately. The "restart required" note is gone.

### Dashboard

- Pressing the dashboard hotkey repeatedly now reuses one window instead of opening several.
- A saved off-screen position is recovered onto the primary display, including when a monitor is unplugged. New **Reset Dashboard Position** tray item.

## 0.8.4 - 2026-10-25

### Lower idle memory

- NVML is now initialized on demand instead of at tray startup. The tray no longer maps the \~23 MB NVIDIA driver image just to sit in the notification area; it loads only when the fan curve engine needs the NVML temperature fallback or the dashboard requests deep telemetry.
- Shutdown and re-initialization paths only touch NVML when this process actually loaded it, so a normal tray exit cannot pull the driver in by accident.
- The dashboard's software-rendering setup moved out of tray startup. Starting the tray no longer creates a WPF composition device for a process that only hosts a WinForms tray icon.
- Net effect: the idle tray process is roughly 20 MB smaller in private commit and working set. Dashboard launch is unchanged or slightly faster, because NVML initialization now runs off the UI thread alongside the existing telemetry polling.
- Per-profile GPU offsets, the 0.8.3 clock-ownership switch, the 30-second watchdog, and the diagnostics bundle behave exactly as before.

### Redesigned power-profile overlay

- The hotkey toast is a new card: Nitrous logo tile, `POWER PROFILE` caption, the profile name, a per-profile accent bar, and a status dot. Quiet is green, Balanced blue, Performance amber, Turbo red.
- The card is rendered once per profile and resolution into a layered-window surface, then animated by changing only its opacity and position. There is no per-frame text rendering and no WPF dependency, so the overlay does not hitch the tray or the foreground app.
- The overlay scales with the monitor's DPI and clamps to roughly 30% of the work area width on small panels. It appears on the monitor that owns the active window, falling back to the monitor under the cursor.
- A second profile change while the card is visible swaps the content in place instead of flashing the toast out and back in.
- The toast is shown as soon as the hotkey saves the new profile, before the WMI/NVAPI writes finish, so a sleeping dGPU no longer delays it. Surfaces are pre-warmed after boot, so the first hotkey does not pay the first-render cost.
- The app declares per-monitor V2 DPI awareness, and the overlay respects the reduced-motion setting by skipping the fade when UI animations are disabled.

## 0.8.3 - 2026-10-24

### GPU clock ownership is now opt-in

Nitrous no longer writes GPU clocks unless you explicitly allow it.

- Added a **Nitrous manages GPU clocks** switch in the `CLOCK OFFSETS` card on the GPU page.
- The switch defaults to **off**, including for existing installs. Updating to 0.8.3 immediately stops every automatic GPU write. The state is not inferred from existing per-profile offsets, so a machine that was tuned by another tool is not taken over by an update.
- While the switch is off, Nitrous is read-only for GPU clocks. Startup, power-profile cards, the power-cycle hotkey, AC/DC switching, resume, the 30-second watchdog, **APPLY**, and **RESET** all skip the write. Telemetry, current clocks, temperatures, and the live offset readout keep working.
- While the switch is on, Nitrous owns the P0 core and memory offsets:
    - saved per-profile offsets apply at startup, profile switches, hotkeys, AC/DC changes, resume, and every watchdog tick;
    - a profile saved as `0/0` means stock clocks for that profile and does write `0/0`;
    - **APPLY** saves and verifies the current values, and **RESET** returns the active profile to stock.
- The switch is enforced inside `NvidiaGpuManager`, not only in the UI, so no call site can bypass it. The tray reads the shared setting on every watchdog tick, so toggling it in the dashboard takes effect immediately without restarting Nitrous.
- The sliders, offset boxes, **APPLY**, and **RESET** are disabled while the switch is off, and the card states that the displayed offsets come from the driver rather than Nitrous.

### Warnings and safe cleanup

- Enabling the switch now explains exactly what Nitrous will write, that `0/0` returns the GPU to stock, and that Nitrous cannot preserve another tool's voltage/frequency curve.
- If `MSIAfterburner.exe` is running, the warning is stronger: two tools writing GPU clocks will fight and an mV curve may reset. It asks you to set Afterburner's Core and Memory sliders to `0` or to close Afterburner first. If Afterburner is registered to start with Windows, the warning says so too.
- Turning the switch off never writes by itself. If Nitrous recorded the offsets it last applied, it offers to clear them once:
    - **Yes** writes `0/0` only when the GPU still reports exactly the offsets Nitrous applied;
    - **No** leaves the current offsets alone;
    - **Cancel** keeps GPU clock management on.
- Nitrous records those offsets (`GpuLastAppliedCore` / `GpuLastAppliedMemory`) after a verified write, so the cleanup offer cannot clobber a value another tool has since set.

### Diagnostics

- Every GPU clock write now logs its trigger (`startup`, `startup-apply`, `profile-click`, `hotkey`, `acdc`, `watchdog`, `apply`, `reset`, `enable`, `disable-clear`) together with the previous and new offsets.
- `gpu.json` and `summary.txt` now report `gpuClockManagement`, `lastAppliedOffsets`, `voltageOverridesDetected`, `baseVoltageCount`, `generalVoltageCount`, and the P0 base voltage entries with their editable flag and mV values.
- A clock write that sees an external voltage override logs a warning, so the next diagnostics bundle shows whether Nitrous wrote while an Afterburner curve was active.

### Behavior changes to be aware of

- An update no longer applies your saved GPU offsets until you turn the switch on. If you rely on Nitrous for per-profile OC, enable it once on the GPU page.
- With the switch on, switching to a `0/0` profile now returns the GPU to stock clocks. Previously an automatic path could leave the previous profile's offset in place.
- Startup applies a stock profile only when management is on, and a mid-boot disable stops the retry loop instead of writing once the driver appears.
- Fan curves, CPU power limits, processor boost, charge limit, refresh switching, Acer service control, hotkeys, OSD, and the updater are unchanged.

### Notes

- Nitrous still writes only P0 Graphics and Memory clock deltas through a sparse `SetPstates20` request and never writes voltage. It cannot preserve an external mV curve, so Nitrous and MSI Afterburner should not both apply GPU clocks.
- Offsets remain per power profile. `0/0` is a real value when management is on, not a "leave whatever is there" placeholder.

## 0.8.2 - 2026-10-24

- Battery charge and discharge telemetry now refresh after resume and AC/DC changes instead of showing a stale rate.
- The Acer background services page clearly reports when no restore baseline exists, instead of implying that a restore is available.

## 0.8.1 - 2026-10-24

- Added processor boost mode selection with separate AC and battery modes, original-value backups, and restore.
- Added Acer background service controls with an exact start-type and running-state backup and a matching restore.

## 0.8.0 - 2026-10-23

- Added a redacted diagnostics export from **Settings ΓåÆ Diagnostics**.
- Restored the power-profile OSD and hardened hardware, ACPI, and GPU state handling.
- Built-in GPU profile defaults are stock `0/0`, and legacy automatic offsets are migrated to `0/0` on first run.
