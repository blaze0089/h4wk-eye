<p align="center">
  <img src="h4WK_EYe_ghidra.png" width="600" alt="H4WK EYe">
</p>

<h1 align="center">H4WK EYe</h1>

<p align="center"><strong>Android emulation for Windows, engineered for competitive mobile shooters.</strong></p>

<p align="center">
  <a href="../../releases/latest"><b>Download the latest release</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://discord.gg/PzKAG83V7T">Discord</a>
</p>

---

H4WK EYe is a Windows Android emulator built around one goal: predictable,
low-latency aim in games that are decided by a few milliseconds. It is not a
stock build with a performance preset applied. Frame pacing, the mouse input
path and parts of the render path are changed at the binary and DLL level, so the
emulator behaves differently under sustained load instead of being configured
differently. Two Android images ship inside the installer, and the launcher,
wallpaper, boot sequence and settings panel are all part of the build.

<p align="center">
  <img src="docs/launcher.png" width="880" alt="H4WK EYe launcher">
</p>

The home screen is a purpose-built launcher rather than the stock shell. It stays
smooth while games run, fits the H4WK EYe wallpaper without zoom-cropping, and
scales correctly on high-DPI displays. Your apps, files and store access are one
click away, and new instances open straight to a usable desktop.

---

## Performance

<p align="center">
  <img src="docs/performance.png" width="880" alt="Performance settings">
</p>

Performance is the page the build is named for, and it exposes the core tuning
directly. CPU cores and memory can be allocated per instance, a performance mode
switches between High Performance, Balanced and Low Memory, and the frame rate
cap can be raised as high as 240 FPS. Changes that need a restart are called out
before they are applied, and the emulator runs a live frame-rate readout so you
can see the effect immediately.

---

## Display

<p align="center">
  <img src="docs/display.png" width="880" alt="Display settings">
</p>

Display controls the resolution, pixel density and interface scale that the
Android side reports. Choosing a resolution that matches the game keeps the
image sharp, and the interface scale keeps H4WK EYe readable on a high-DPI
Windows desktop without making the game itself tiny.

---

## Graphics

<p align="center">
  <img src="docs/graphics.png" width="880" alt="Graphics settings">
</p>

Graphics is where the renderer, the graphics backend and texture handling are
selected. The defaults are tuned for current titles on a Vulkan-capable GPU, and
the alternatives exist for compatibility: if a game shows artifacts or refuses to
launch, this is the first place to switch the rendering path and the texture
decoding mode.

---

## Enigma

<p align="center">
  <img src="docs/enigma-panel.png" width="880" alt="Enigma panel">
</p>

Enigma is a visual overhaul that runs alongside the emulator. From one panel you
can lift contrast and clarity, adjust colour and brightness, sharpen the image,
and configure a crosshair overlay. A **Recommend Settings** action applies a
sensible starting profile for your hardware, and every individual control stays
editable afterwards. Enigma is built for making targets easier to see without
changing how the game itself looks to the emulator.

---

## Aim Shaper

<p align="center">
  <img src="docs/aim-panel.png" width="880" alt="Aim Shaper panel">
</p>

Aim Shaper is a tuning studio for the mouse-to-game path. It breaks sensitivity
into horizontal and vertical amounts, adds smoothing and gain controls, and
shows the current send rate and move per notch. A **Live Fire Test** scores your
tracking against a moving target, so a change can be measured rather than
guessed. Profiles are saved, and **Match** copies the current values across in
one step.

---

## Optimizations

<p align="center">
  <img src="docs/optimizations.png" width="880" alt="Optimizations settings">
</p>

Optimizations collects the system-level tuning in one place: scheduler and power
behaviour, titlebar handling and mouse polling, plus the toggles that affect how
consistently the emulator responds. Each item is independent, so you can change
one behaviour without disturbing the rest.

---

## Overlays

<p align="center">
  <img src="docs/overlays.png" width="880" alt="Overlays settings">
</p>

Overlays is the on-screen HUD. A frame-rate and performance readout can be placed
on top of the game, and the overlay is designed to stay out of the way: it fades
when idle and can be toggled at any time. This is the same readout that the
Performance page references, without leaving the game.

---

## Tools

<p align="center">
  <img src="docs/tools.png" width="880" alt="Tools settings">
</p>

Tools covers the boot screen and the maintenance utilities. The boot animation
and boot behaviour can be adjusted here, alongside the helper actions used to
keep an install in shape. It is the settings page that pairs with the boot
sequence, so the two stay consistent.

---

## Mouse

<p align="center">
  <img src="docs/mouse.png" width="880" alt="Mouse settings">
</p>

Mouse handles pointer mapping and the titlebar. It includes the registry applier
that applies mouse behaviour live, with no restart, and takes a backup before
every change so anything applied can be undone. The titlebar controls for the
emulator window, including direct-open behaviour, live on this page.

---

## Inject

<p align="center">
  <img src="docs/inject.png" width="880" alt="Inject settings">
</p>

Inject is the DLL loader for advanced users. It performs the injection behind a
confirmed action, keeps a record of what was applied, and is intended for people
who already understand the modules they are loading. Nothing here is required for
normal play; it exists for users who bring their own graphics, timing or
compatibility modules.

---

## Advanced

<p align="center">
  <img src="docs/advanced.png" width="880" alt="Advanced settings">
</p>

Advanced is the debugging and input layer: Android Debug Bridge, Android
debugging flags and the input settings that sit underneath the aim tools. When
ADB is enabled the page shows a clear warning banner, so the debugging state is
never left on by accident. This is the page to open when a game needs a specific
input mode or when you are attaching external tools.

---

## Gamepad

<p align="center">
  <img src="docs/gamepad.png" width="880" alt="Gamepad settings">
</p>

Gamepad handles controller detection and mapping. A connected controller can be
mapped to touch controls, with a native gamepad mode for games that support one
directly. Detection, dead zones and per-button mapping are managed here.

---

## Device profiles

<p align="center">
  <img src="docs/phone.png" width="880" alt="Phone settings">
</p>

Phone controls the device identity that Android reports to a game. Games
frequently lock settings and matchmaking to a specific handset model, so this page
lets H4WK EYe present a recognised device profile. The bundled profiles are
chosen to match the titles the build targets, and they can be switched per
instance.

---

## Shortcuts

<p align="center">
  <img src="docs/shortcuts.png" width="880" alt="Shortcuts settings">
</p>

Shortcuts is the keyboard and mouse binding manager. Combos can be bound to taps,
swipes, multi-touch gestures, macros and emulator actions, which is how a
keyboard-and-mouse player reproduces the touch controls a game expects.

---

## Preferences

<p align="center">
  <img src="docs/preferences.png" width="880" alt="Preferences settings">
</p>

Preferences covers language, the platform settings and start-up behaviour: what
launches with the instance, whether updates are checked, and how the emulator
presents itself on first run.

---

## Devices

<p align="center">
  <img src="docs/devices.png" width="880" alt="Devices settings">
</p>

Devices binds cameras, speakers and microphones to the Android side. Each input
can be set to a host device or left disconnected, which matters for voice chat and
for games that probe the camera.

---

## User data

<p align="center">
  <img src="docs/user-data.png" width="880" alt="User data settings">
</p>

User data is the maintenance page: it reports disk usage, clears caches and
temporary files, and manages backups. It is the safe place to reclaim space
without touching your games or instances.

---

## Credits

<p align="center">
  <img src="docs/credits.png" width="880" alt="Credits">
</p>

Credits lists the people behind the build and is the one page that is driven from
outside the installer. The **Special Thanks** list is read from
[`special_thanks.json`](special_thanks.json), so a name and a YouTube or Discord
link can be added or removed at any time, with the matching platform icon shown
next to it, and no rebuild required. The same page carries the **Check for
updates** button, which resolves the newest release and, when one exists, opens
its setup directly.

---

## Feedback & Logs

<p align="center">
  <img src="docs/feedback.png" width="880" alt="Feedback & Logs">
</p>

Feedback & Logs is a Settings page, not a link that leaves the app. Write a short
report, pick a category and severity, and describe what happened.

<p align="center">
  <img src="docs/feedback-logs.png" width="880" alt="Logs and attachments">
</p>

**Collect logs** gathers a diagnostic bundle from the host, the engine, the Windows
system and the Android guest, running the individual commands in parallel so it
finishes in seconds. Screenshots and other files can be attached, and **Send**
uploads the message, the bundle and the attachments straight to the team. The
button only shows a sending state while an upload is actually running.

---

## Boot

<p align="center">
  <img src="docs/boot.png" width="880" alt="H4WK EYe boot screen">
</p>

H4WK EYe boots with its own sequence: a custom animation and logo instead of the
stock splash, with progress reported as the instance starts. It is a small thing,
but it is the first frame you see, and it belongs to the build.

---

## Two Android images, pre-installed

Setup does not send you to a download page afterwards. Both images are bundled
and verified by the installer:

- **Android 13 (Tiramisu64)** — the default, and the right choice for current
  titles.
- **Android 9 (Pie64)** — a lighter image for older or lower-spec machines.

Because both images are baked in, new instances start immediately and the install
runs fully offline after the initial download.

---

## Installing

1. Download **`H4WK.EYe.Setup.exe`** from the
   [latest release](../../releases/latest) and keep it somewhere with about 6 GB
   free.
2. Run it. The bootstrapper downloads the installer pieces next to itself and
   verifies every part by SHA-256. It installs nothing and launches nothing;
   the finished `H4WK EYe Setup.exe` is left in the same folder for you to run.
3. Approve the administrator prompt, choose **Android 13** (recommended) or
   **Android 9**, select an install folder and memory, then continue.
4. Setup brands and tunes the install, then starts H4WK EYe with the launcher and
   wallpaper already in place.

The setup is split into parts on the release page because of GitHub's per-file
size limit, and GitHub converts spaces in asset names to dots. That is why the
files are named `H4WK.EYe.Setup.part1`, `part2`, and so on. The bootstrapper
handles all of it; you only run the `.exe`.

---

## Uninstalling

Open **Settings > Apps > Installed apps** (or **Control Panel > Programs and
Features**), find **H4WK EYe** and choose **Uninstall**. That opens the H4WK EYe
uninstaller — the same window, branding, progress flow and intro video as the
installer — which stops the engine, removes the install and clears the data it
created. The vendor's own uninstall survey is never shown.

## Requirements

- Windows 10 or Windows 11, 64-bit
- A CPU with SSE4.2 and hardware virtualisation enabled in the BIOS
- 8 GB of RAM recommended
- An SSD is recommended
- A GPU with Vulkan support

## Updates

Releases are published under [Releases](../../releases/latest). The emulator's
Credits page has a **Check for updates** button. When a newer release exists it
opens the newest setup, which installs over the existing install and keeps your
instances and data.

## Credits

Developed by **Blaze-X** and **Romulus**.

- Blaze-X: [Discord](https://discord.gg/PzKAG83V7T) · [GitHub](https://github.com/blaze0089)
- Romulus: [Discord](https://dsc.gg/romulus) · [YouTube](https://youtube.com/@romulus_ff)

The full team and the Special Thanks list live on the emulator's Credits page,
driven by [`special_thanks.json`](special_thanks.json).

## Disclaimer

H4WK EYe is an independent, unofficial build. It is not affiliated with,
endorsed by, or sponsored by BlueStacks or now.gg. Game names and trademarks
belong to their respective owners.