# iPitWall

**Design pro telemetry overlays & full replica race dashboards for iRacing — visually, with zero code.**

Build anything from clean stream leaderboards to 167-layer OEM prototype steering-wheel dashboards in a Figma-grade canvas editor, see them live over the game on every screen and in your VR headset, and feed the exact same layout straight to OBS.

**[⬇ Download the latest Windows installer (`iPitWall-Setup-<version>.exe`)](https://github.com/RonnyVergara/iPitWall/releases)** · Windows 64-bit · Automatic updates included

<p align="center">
  <img src="images/01-hero-dashboards.png" alt="Boards that come with iPitWall: Porsche 963 GTP Dashboard, Cadillac V-Series R GTP Dashboard, and the five ip boards: Relative Leaderboard, Radar, Deltabar, Pit Helper and Weather Monitor" width="100%" />
</p>

*All screenshots in this page were captured inside iPitWall using the built-in 49-car 24 Hours of Le Mans demo replay: every driver name, team and rating shown is fictitious.*

---

## Why iPitWall?

- **A true visual studio, not a rigid settings form:** drag, group, align with snapping guides, draw custom Bézier shapes, apply linear/radial/angular gradients, drop your own team logos straight from Windows Explorer, and style every widget down to the pixel.
- **Turnkey big widgets + 72 composable building blocks:** drop complete leaderboards, track maps, fuel calculators or incident timelines ready for race control — or combine individual widgets like speed, gear, RPM, tire temps, brake bias and pedals to craft your own dashboards.
- **Stack the same widget in multiple ways:** reuse one telemetry widget several times in the same composition as a scrolling trace, a vertical bar, a radial dial or a numeric readout.
- **Every setting can follow the race:** link a width, a color or a rotation to live data by clicking the dot next to it. That is how you draw your own gauges, bars and shift lights.
- **Context-aware without writing a single line of code:** *Behavior* rules automatically slide dashboards in when you hit the track, switch screens when the pit limiter turns on, or trigger a full low-fuel warning — with independent control for your in-game overlay and your OBS stream.
- **One layout, everywhere:** compose once in the editor, drive iRacing across multiple monitors with click-through overlays, tweak directly on top of the game with **Edit on screen (`Ctrl+E`)**, and mirror to OBS via a single Browser source.
- **Inside your VR headset too:** the same layout floats in the cockpit, arranged around the road. To move an element, look at it, hold the click and turn your head. Your screens and your stream keep their own arrangement.

---

## Inside the Visual Studio

<p align="center">
  <img src="images/02-editor-studio.png" alt="iPitWall Studio editor showing the Cadillac V-Series R GTP Dashboard, hierarchical Layers tree, Design panel and Simulate" width="100%" />
</p>

Every surface you compose is live-connected to telemetry inside the editor:
- **Left dock:** switch between **Layers** (full nested hierarchy, drag-and-drop multi-selection reordering, lock/hide toggles, visibility-rule badges), **Assets** (72 searchable widgets + reusable Boards), and **Replays**.
- **Infinite canvas:** zoom and pan freely across your Windows monitor areas (`TARGET SCREEN AREA 1 / 2 / 3`), select groups or isolate nested children with a double-click, and undo/redo everything in one step.
- **Right dock:** switch cleanly between **Design** (geometry, alignment, layout resizing, gradients, strokes, borders, radius, shadows, typography), **Widget** (what data and display mode the widget uses), and **Behavior** (when and where it appears).

---

## Full Replica OEM Dashboards — Built Without Code

Both GTP replica dashboards below ship ready to use inside your **Boards** library. Every box, LED, border, gradient, team logo and conditional warning is built purely inside iPitWall's editor — so you can open them, resize them, recolor any module, swap widgets or export your own variations.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="images/03-porsche-963-closeup.png" alt="Porsche 963 GTP Dashboard starter board — 142 layers" width="100%" />
      <br />
      <strong>Porsche 963 GTP Dashboard (142 layers)</strong> — shift LEDs, ERS deploy &amp; SoC bars, brake bias / migration / target, tire pressures &amp; temps, four-corner brake pressure, fuel strategy, TC/ARB switches and an automatic red low-fuel alert panel.
    </td>
    <td width="50%" valign="top">
      <img src="images/04-cadillac-gtp-closeup.png" alt="Cadillac V-Series R GTP Dashboard starter board — 167 layers" width="100%" />
      <br />
      <strong>Cadillac V-Series R GTP Dashboard (167 layers)</strong> — custom Cadillac Racing emblem dropped from disk, SoC callout box, brake bias / migration / target, four-corner tire press &amp; temps, EPAS power steering, throttle shape, ARB, laps &amp; automatic blue pit-limiter view.
    </td>
  </tr>
</table>

---

## Seen It in Another Overlay? Build It Here

Radar, pit helper, delta: these five boards were made **entirely with iPitWall**, from the same shapes, widgets, links and rules you get. Almost any widget you know from another overlay can be rebuilt the same way, then made yours. They come with the app: use them as they are, or open them in the editor to see how they are built.

<p align="center">
  <img src="images/16-ip-boards.png" alt="The five ip boards: Radar, Pit Helper, Deltabar, Weather Monitor and Relative Leaderboard" width="100%" />
</p>

- **ip Radar:** the cars next to you, left and right, and how close the ones ahead and behind are. It shows up on track when a car is near, or when a yellow or debris flag is out.
- **ip Pit Helper:** your speed against the pit limit of the track, the limiter, your throttle and the distance to your pit box, from the entry lane until you leave the pits. The frame turns red when you are too fast.
- **ip Deltabar:** your gap to five laps at once, each with its trend.
- **ip Weather Monitor:** air, rain, wind seen from your car, track temperature and how wet the track is.
- **ip Relative Leaderboard:** the cars around you, with the time left, the wind, the track temperature, your last lap, your best lap and your delta.

---

## Turnkey Big Widgets — Ready to Drop

Some widgets are complete race-ready components out of the box. Drop them on screen, pick their style preset or toggle the columns you want, and they immediately populate from iRacing or any `.ibt` replay:

<p align="center">
  <img src="images/05-flagship-widgets.png" alt="iPitWall flagship turnkey widgets: TV Leaderboard, Relative Leaderboard, General Leaderboard, Track Map in its Circuit and Line views, and Fuel Calculator" width="100%" />
</p>

- **TV Leaderboard:** broadcast-style aero-blade tower grouped by class, with customizable class colors, car numbers, gaps/laps, manufacturer logos, flags, pit/out badges and session header.
- **General & Relative Leaderboards:** drag-and-drop reorderable columns (*position, car number, logo, country flag, mic indicator, driver, team, iRating, iRating gain, SR, car, qualifying, best/last lap, gap/relative gap, pit state*), configurable cars ahead/behind, and highlighted driver focus row.
- **Track Map (*Circuit* & *Line* views):** live vector circuit outline or full-width linear race-progression strip with finish line, direction arrows, pit entry indicators, driver markers and highlighted focus rings.
- **Incident Timeline:** full session timeline flagging off-tracks and contacts/meatballs per car — **Alt+click an incident** during a replay to jump straight to that moment and focus the trackside camera on the car involved.
- **Camera & Replay Controls:** switch broadcast camera groups and focus cars, or scrub/speed-control iRacing replays straight from your overlay.

### Smart Fuel Calculator (4 Views + Live Pit Auto-Fill)

<p align="center">
  <img src="images/06-fuel-calculator-views.png" alt="Fuel Calculator four built-in views: Compact, Blocks, Tiles and Detailed" width="100%" />
</p>

Switch a single **Fuel Calculator** widget between **Compact**, **Blocks**, **Tiles** and **Detailed** views: live tank litres & percentage, last/5-lap avg/min/max burn, laps remaining, stint window indicator, fuel saved vs target, `+1 lap` / `-1 stop` strategy targets, per-lap bar chart — plus optional **automatic fuel fill** in your pit menu as soon as you enter pit lane in live sessions.

---

## Every Other Widget Works as a Simple Building Block

While the big widgets give you turnkey leaderboards and calculators, **all other telemetry items work as lightweight atomic building blocks** (`Speed`, `Gear`, `Engine RPM`, `Throttle`, `Brake`, `Steering`, `Tire compound`, `Brake bias`, `Brake bias target`, `Fuel target`, `Country flag`, `Manufacturer logo`, `Driver name`, `Best lap`, and dozens more).

Drop any building block, apply fonts, colors, gradients, borders or rotation in **Design**, add custom text labels (`T`) or shapes, and group them into your own HUD modules or reusable **Boards**:

<p align="center">
  <img src="images/07-atomic-widgets-vs-boards.png" alt="From 12 raw atomic single-value widgets on the left to finished styled custom boards on the right" width="100%" />
</p>

### 72 Ready-Made Widgets Across 7 Families

| Family | Includes |
|---|---|
| **Standings** | general leaderboard, relative leaderboard, TV leaderboard |
| **Car** | speed, distance to my pit box, gear, RPM, throttle, brake, clutch, steering, fuel level / % / target / delta / laps left, **fuel calculator**, ERS battery, brake bias, brake bias target, brake bias migration, brake pressure, tire compound / temp / pressure, TC1, TC2, ABS, front/rear ARB, throttle shape, power steering adjustment, water & oil temperatures |
| **Timing** | overall & class positions, lap counter, current / last / best / predicted lap, lap delta (to your best, optimal or last lap, or to the best of the session), time remaining, driver incidents |
| **Driver & team** | driver name, country flag, iRating, license badge, team name, car name, car class, car number, car manufacturer logo |
| **Session** | strength of field (SOF), track name, series logo, session type, session flags, simulation time, **incident timeline**, **track map** (circuit & line views), camera control, replay control |
| **Weather** | air temperature, track temperature, humidity, wind speed, wind direction, precipitation, track state |
| **Static & Vector** | your own imported images (PNG, JPEG, WebP, GIF, SVG), text labels, Bézier paths, rectangles, ellipses, triangles, polygons, stars, arrows and lines |

---

## Stack the Same Widget in Different Configurations

One of iPitWall's biggest strengths is widget versatility. Take the built-in **Driver inputs** starter board: it looks like one bespoke telemetry module, yet it is built entirely by **layering multiple instances of the exact same pedal and steering widgets** in different display modes:

<p align="center">
  <img src="images/08-layered-inputs-breakdown.png" alt="Inside Driver inputs: Layers tree expanded showing 4 stacked traces, 3 vertical bars and rotating steering wheel with Widget display mode settings" width="100%" />
</p>

- **Traces group:** four full-width input widgets (`Throttle`, `Brake`, `Clutch`, `Steering`) stacked directly on top of one another with `Display mode: Trace`, matching grid lines and custom colors.
- **Bars & wheel group:** the same `Throttle`, `Brake` and `Clutch` widgets set to `Display mode: Bar` side by side, plus `Steering` set to a rotating steering-wheel graphic — all framed over one rounded rectangle background.

---

## Searchable Asset Palette & Reusable Boards

<p align="center">
  <img src="images/09-assets-and-boards.png" alt="Assets panel showing categorized widgets above the visual Boards library with thumbnails" width="100%" />
</p>

- **72 widgets, zero guesswork:** browse by family or filter instantly by label or variable keyword, then click or drag straight onto any monitor area.
- **Visual Boards library:** right-click any custom group on the canvas or in *Layers* → **Save as board template** to store it with a crisp thumbnail across all your layouts. Export single boards or your entire library as `.ipitboard.json` (embedded images included) to share with teammates.
- **Smart starter updates:** built-in starter boards update automatically across versions without ever overwriting a board you customized.
- **Drag and drop images from Windows:** drag one or several PNG, JPEG, WebP, GIF, or SVG files (up to 10 MB) from Windows Explorer straight onto the canvas with automatic aspect-ratio sizing, clean layer naming and single-step `Ctrl+Z` undo.
- **Multi-selection *Layers* drag and drop:** select multiple widgets and nested groups together and drag them into another group or position in one move.

---

## Precision Alignment, Vector Pen & Gradients

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="images/10-snapping-guides-and-alignment.png" alt="Smart snapping guides and distance readouts while aligning groups in iPitWall" width="100%" />
      <br />
      <strong>Smart Guides &amp; Alignment</strong> — live edge/center snapping guides, pixel distance readouts, one-click align/distribute commands, multi-axis anchor points, locking and mirror flips (`Alt` drag to duplicate, `Shift` to constrain).
    </td>
    <td width="50%" valign="top">
      <img src="images/11-pen-vector-and-design.png" alt="Bezier Pen path node editing with curved handles, gradient fill, gradient stroke and live Speed widget" width="100%" />
      <br />
      <strong>Vector Pen, Shapes &amp; Gradients</strong> — draw Bézier curves with length/angle/parallel guides, edit vertices &amp; handles (`Edit points`), convert ready-made shapes to editable paths, and paint linear/radial/angular gradient fills and inside/center/outside strokes.
    </td>
  </tr>
</table>

---

## Live Links — Any Setting Follows the Race

<p align="center">
  <img src="images/17-live-links.png" alt="The speed bar of the ip Pit Helper board, its width linked to the speed of the car, with the link box open next to it" width="100%" />
</p>

Click the dot next to a setting in **Design** or **Widget**, and link it to one of iPitWall's live data:
- **Follow:** the setting moves with the data. Here, the width of the bar goes from 0 to 100% between 0 and 120 km/h.
- **Pick by state:** a short table, for example *Low fuel* → red. The first true line wins.
- **Try:** a slider plays the whole range, without driving.
- **Repeat** a shape in a line, a circle or a grid, and light up its copies with the data: shift lights, fuel cells, a ring of marks.
- **Round gauge** in *Assets* is a ring already linked to the engine RPM. Link it to any other data.

Copy a link from one element and paste it on others, also in another layout.

---

## Smart Behavior — Dynamic Overlays Without Code

<p align="center">
  <img src="images/12-smart-behavior-rules.png" alt="Behavior inspector panel on Porsche 963 GTP Dashboard showing visual Low fuel and Pit limiter rules, Overlay/OBS toggles and Fade animation" width="100%" />
</p>

Every widget and every group has its own **Behavior** tab — build reactive dashboards in plain English without writing JavaScript or formulas:
- **Simple visual chips:** combine *Only when* and *But never when* rules (*Driving*, *Pit limiter*, *In pits*, *Low fuel*, *Flags*, *Best lap*, fuel/gap thresholds, or full multi-condition rules).
- **Per-surface visibility:** choose independently whether any element shows on your **Overlay**, in your **VR** headset or in **OBS**.
- **Entry & exit motion:** add *Fade* or *Slide* transitions with custom duration and test everything safely offline with **▶ Try it** and **Simulate**: set the speed, the flags, the pits or the weather, and watch your layout react.

<p align="center">
  <img src="images/13-behavior-states-comparison.png" alt="Cadillac V-Series R GTP Dashboard automatically switching from dark track mode to high-visibility blue Pit Limiter mode" width="100%" />
</p>

*Above: the exact same **Cadillac V-Series R GTP Dashboard** automatically shown while driving on track (left) and instantly switching to its high-visibility blue pit-limiter screen with large pit speed readout when the limiter engages (right).*

---

## Multi-Monitor Overlay, VR, Edit on Screen (`Ctrl+E`), Replays & OBS

<p align="center">
  <img src="images/14-replays-and-multiscreen.png" alt="Three-monitor workspace with Replays panel playing 24 Hours of Le Mans telemetry and per-screen overlay toggles" width="100%" />
</p>

### The Overlay
- One hardware-accelerated transparent window per active monitor that carries widgets: always on top, **clicks pass right through it**, and it never steals keyboard focus. Outside an iRacing session, it stays completely clean.
- **Per-screen toggles (`1 / 2 / 3`):** pick exactly which monitors render the overlay (`Ctrl+Shift+O` to toggle), with **Hide When Out of Car** if you only want overlays inside the cockpit.
- Steps aside automatically on whichever screen holds the active editor window so you never see widgets doubled while editing on a single monitor.

### Edit on Screen (`Ctrl+E`)
Position your layout **without leaving iRacing**. In the garage, stopped in pits or watching a replay, press **`Ctrl+E`** and interactive handles appear directly over the game:
- Drag across screens, resize, rotate, snap to guides, nudge with arrow keys (`Shift ×10`) and undo with `Ctrl+Z`.
- Press `Ctrl+E`, `Esc` or *Done* to finish. iRacing keeps keyboard focus and **OBS never captures the edit handles**.
- Disabled automatically if the car starts moving; shortcut customizable in *View → Keyboard shortcuts…* with automatic conflict detection against other apps and iRacing's `controls.cfg`.

### In Your VR Headset
Start iRacing in VR and your elements are already in the cockpit, arranged around the road. iPitWall works with **any headset that runs through SteamVR**: a **`VR`** button appears next to your screens, already on. Nothing else to install.

<p align="center">
  <img src="images/15-vr-headset-view.png" alt="VR view of the iPitWall editor: track map, driver card, TV leaderboard, relative, pedal inputs and fuel calculator arranged around the road, as the headset shows them" width="100%" />
</p>

- **Place by looking:** stopped, press **`Ctrl+E`**. Look at an element, hold the click, turn your head, release. Scroll to resize it, `Shift` + scroll to bring it closer or push it away. Elements line up with each other, and `Ctrl+Z` undoes.
- **Or from your desk:** **`Screens | VR`**, at the bottom right of the editor, lays the headset out flat, so you can prepare everything without wearing it.
- **Two places per element**, one on your screens and one in the headset: moving one never moves the other. You see *VR*, your viewers see *Screens*, by screen capture or OBS link.
- **What is lit is shown:** `1`, `2`, `3` and `VR` turn on and off independently. Turn your screens off to keep everything in the headset only.
- **Two wheel buttons, if you like:** in the *VR* view, under *Wheel buttons*, choose one to open and close the edit mode and one to show and hide your elements. iRacing still gets every press.
- **One recenter for both:** your iRacing recenter button moves the game and your elements together. *Follow my view* keeps an element in front of your eyes wherever you look.

#### Your headset, what to do
In iRacing, pick **OpenXR** as the display mode. Then:

| Headset | What to do |
|---|---|
| **HTC Vive, Valve Index, Bigscreen Beyond, PlayStation VR2, Steam Frame** | Nothing, they already run through SteamVR. |
| **Meta Quest** with **Steam Link** | Nothing, Steam Link runs through SteamVR. |
| **Meta Quest** with **Link** (cable or Air Link) | In SteamVR, open *Settings > OpenXR* and click *Set SteamVR as OpenXR Runtime*. |
| **Meta Quest or Pico** with **Virtual Desktop** | In Virtual Desktop Streamer, on your PC, set *Preferred OpenXR Runtime* to *SteamVR*. Left on *Automatic*, it doesn't go through SteamVR. |
| **Pimax** | In SteamVR, open *Settings > OpenXR* and click *Set SteamVR as OpenXR Runtime*. The switch in Pimax Play brings Pimax OpenXR back. |
| **HP Reverb G2** and other Windows Mixed Reality headsets | Install the free [Oasis driver](https://store.steampowered.com/app/3824490/Oasis_Driver_for_Windows_Mixed_Reality) from Steam: it runs the headset through SteamVR. |

On a Quest or a Pimax, going through SteamVR can ask a little more of your PC than their direct path. If iRacing doesn't run through SteamVR, the **`VR`** button says what to change.

### Replays & Built-In 49-Car Demo
- Switch anytime between **Live — iRacing**, the **Demo** recording (full 49-car GTP/LMP2/GT3 grid at Le Mans), your multi-car **iPitWall** recordings (`iPitWall-enregistre`), or any standard **iRacing `.ibt` telemetry file** at `0.25×` to `4×` playback speed.

### OBS Broadcast Integration
Copy a link in iPitWall, paste it in OBS (*Sources → + → Browser*), type the size iPitWall shows. Nothing to install.

- **A widget or a group** — right-click it → *Copy OBS link*. OBS shows it alone, on a transparent background, with its shadow and effects:

  ```text
  http://127.0.0.1:32182/obs/Endurance/Track%20map
  ```

- **A whole screen** — right-click the empty canvas → *Copy OBS link — Screen 1 (main)* (or *Screen 2*…).
  The *Overlay* menu → *Copy OBS Link (Main Screen)* copies the main screen of the open layout:

  ```text
  http://127.0.0.1:32182/obs/Endurance
  http://127.0.0.1:32182/obs/Endurance?screen=2779098405
  ```

A link names its layout and shows it whatever layout is open in iPitWall — iPitWall only loads the layouts an OBS
source shows. Edits reach OBS within a second. **Renaming the layout or the element breaks its link**: OBS then
shows a transparent page, so copy the link again. OBS follows the same *Show on* and *Show only when* rules as
the overlay, and stays visible even when *Hide When Out of Car* hides your cockpit overlay.

---

## Getting Started

1. In iRacing, set graphics to **Windowed / Borderless** (no overlay can draw over exclusive full screen).
2. Open iPitWall — your connected Windows monitors appear automatically on the canvas.
3. No iRacing running? Click **Demo** in the top bar (or open **Replays**) to compose with live 49-car telemetry.
4. Drag widgets from **Assets** or drop one of the included starter **Boards** onto any screen.
5. Verify **Overlay** is active and select your target screens (`1 / 2 / 3`).
6. Driving in VR? See [Your headset, what to do](#your-headset-what-to-do).

## Download & Updating

- **[Get the latest installer from the Releases page](https://github.com/RonnyVergara/iPitWall/releases)** — download `iPitWall-Setup-<version>.exe` (Windows, 64-bit) and run it.
- The installer is **not code-signed yet**, so Windows SmartScreen may prompt you: click *More info → Run anyway*. Every release includes `SHA256SUMS.txt` so you can verify your download hash.
- **Updates are automatic:** iPitWall checks for updates in the background and prompts you to **Restart to Update** (or use *Help → Check for Updates…*).

## Report a Problem

1. In iPitWall, open **Help → Export Diagnostic Report…** to save a ZIP containing logs and crash reports (no personal settings or layouts leave your PC unless you share them).
2. [Open an issue](https://github.com/RonnyVergara/iPitWall/issues) describing what you did, what you expected, and what happened — attach the ZIP if possible.

---

This repository hosts the public releases and issue tracker for iPitWall; the application source code is private.
iPitWall is an independent project. It is not affiliated with, endorsed by or sponsored by iRacing.com, any car manufacturer, racing team, racing series, hardware maker or software publisher. All names, logos and trademarks belong to their respective owners and are only used to identify them.
In iPitWall, *Help → Third-Party Licenses* lists the software and images it includes, with their licenses.
