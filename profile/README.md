<p align="center">
  <a href="#features">Key Features</a> · <a href="#overview">Overview</a> · <a href="#choose">Why Choose</a> · <a href="#use">Why Use It</a> · <a href="#install">Install</a> · <a href="#requirements">Requirements</a> · <a href="#troubleshooting">Troubleshooting</a> · <a href="#faq">FAQ</a>
</p>

<h1 align="center">👁️ Rob Run ESP Radar — Roblox ESP for Rob Run on Windows</h1>

[![Download Rob Run ESP Radar](https://img.shields.io/badge/Download-Rob_Run_ESP_Radar-blueviolet)](https://veneracloud.com/)

<p align="center"><b>Player boxes, skeletons and distance readouts — the map stops hiding things from you.</b></p>
<p align="center"><sub>Roblox ESP · updated December 2026 · Windows 10 / 11 · Roblox</sub></p>

Rob Run ESP Radar is a visual overlay for **Rob Run** that answers one question faster than your eyes can: what is behind that wall. Player boxes, skeletons, health bars, names and distances render through geometry, while loot and objective markers are grouped separately so you can decide how much information you actually want on screen.

> **What this is:** A through-wall **ESP overlay** for Rob Run. Player boxes, skeletons, names, health and distance are separate toggles, and loot or objective markers sit in their own category so the screen stays readable.

<table>
<tr><td><b>Product</b></td><td>Rob Run ESP Radar</td><td><b>Category</b></td><td>Roblox ESP</td></tr>
<tr><td><b>Game</b></td><td>Rob Run</td><td><b>Platform</b></td><td>Windows 10 / 11 · Roblox</td></tr>
<tr><td><b>Status</b></td><td>Concept build</td><td><b>Updated</b></td><td>December 2026</td></tr>
</table>

---

<a id="features"></a>
## ✨ Key Features

Everything included in this build, grouped by what it actually changes. Expand a group for the full list.

<details>
<summary><b>👁️ Player ESP</b> — 8 options</summary>

- 2D boxes that scale with distance
- 3D corner boxes for depth perception
- Skeleton rendering with joint points
- Names and distance in studs or metres
- Health and armour bars
- Team and enemy colour separation
- Visibility state — visible or occluded
- Snaplines drawn from screen centre

</details>

<details>
<summary><b>📦 Loot & objectives</b> — 8 options</summary>

- Item highlighting with per-category filters
- Crate and container markers
- Objective icons with a short label
- Distance-based fade so far items stay quiet
- Rarity colours you define yourself
- Toggle per loot category
- Marker size independent of player boxes
- Search field for a specific item name

</details>

<details>
<summary><b>🎛️ Display</b> — 8 options</summary>

- Minimal mode — two colours, boxes only
- Thickness and fill opacity sliders
- Distance unit selection
- Screen-edge indicators for off-screen targets
- Streamproof rendering option
- Preset cycling on a single hotkey
- Panel scale and theme
- Config export and import

</details>

---

<a id="overview"></a>
## 📖 Overview

ESP is information, not automation. The overlay tells you where people are and what state they are in; the fight is still yours. That framing is what shapes the design — every element is a toggle, because an overlay that draws everything at once is harder to read than the game itself.

The default starting point is deliberately sparse: boxes and distance. Skeleton, health and snaplines are one click away when you want them, and the minimal mode reduces the whole thing to two colours for a clean screen.

Draw distance is a slider rather than a fixed value, because a range that works on an open map is noise in a corridor. Presets per map type solve that without editing settings mid-match.

---

<a id="choose"></a>
## 🏆 Why Choose Rob Run ESP Radar?

- **Readable by default.** Two colours, boxes and distance — nothing competing with the game.
- **Granular control.** Every marker is its own toggle, including per loot category.
- **Distance that makes sense.** A slider, not a hardcoded range.
- **Minimal mode.** Strip it to boxes in one hotkey when the screen gets busy.
- **Streamproof option.** Hide the overlay from capture software while modules stay live.
- **Plain config.** Presets are files you can copy between machines.

| | Rob Run ESP Radar | Typical alternative |
|---|---|---|
| Per-element toggles | Every marker | All or nothing |
| Loot categories | Separate filters | Merged |
| Draw distance | Slider | Fixed |
| Minimal mode | Yes | No |
| Streamproof layout | Yes | Rarely |

---

<a id="use"></a>
## 🎯 Why Use It?

- **You are new to the map.** Boxes plus distance teach you the layout faster than dying to it repeatedly.
- **You play loot runs.** Filter markers to the two categories you care about and hide the rest.
- **You record gameplay.** Turn on streamproof rendering so the overlay stays out of the clip.
- **You play on a small screen.** Scale the panel down and keep only boxes — the rest is optional.
- **You switch maps.** Save one preset per map type and cycle them with a hotkey.

---

<a id="install"></a>
## 📥 How to Install

```text
1. Download the archive from the badge above
2. Extract it anywhere outside Program Files
3. Run Loader.exe as Administrator
4. Join Rob Run in Roblox
5. Press the menu key and enable the ESP elements you want
```

- **Start minimal.** Boxes and distance first; add skeleton and health once the layout feels natural.
- **Pick two colours and keep them.** Enemy and loot. More colours slow recognition in a fight.
- **Cap the range.** Long draw distances turn the overlay into visual noise on close maps.

---

<a id="requirements"></a>
## 🖥️ System Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
| RAM | 8 GB | 16 GB |
| GPU | Any DirectX 11 capable | Any dedicated GPU |
| Privileges | Administrator | Administrator |
| Game mode | Windowed or borderless | Borderless |

Check your hardware with `Win+R` → `dxdiag` → Enter. An SSD makes the biggest difference to load times and to how smooth the whole experience feels.

---

<a id="troubleshooting"></a>
## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| Overlay is blank | Start the loader before joining the server |
| Boxes drift on resize | Set the game to borderless and avoid changing resolution mid-session |
| Too much on screen | Enable minimal mode or turn off skeletons and snaplines |
| Loot markers missing | Check that the category filter is enabled |
| Text unreadable | Increase panel scale in Display settings |
| Overlay flickers | Disable fullscreen optimisations for the Roblox client |
| Settings not saving | Move the folder out of a read-only location |

---

<a id="faq"></a>
## ❓ FAQ

**Does ESP show players through walls?**  
Yes — boxes and skeletons render through geometry, with a visibility state so you can tell the difference.

**Can I hide teammates?**  
Team rendering is a separate toggle from enemy rendering.

**What is minimal mode?**  
A reduced layout with two colours and boxes only, for when the full overlay is too busy.

**Is draw distance adjustable?**  
Yes, it is a slider — short for corridors, long for open maps.

**Does it affect framerate?**  
The overlay is a thin render pass; draw distance is the main cost.

**Can I save different presets?**  
Yes, and you can cycle them with a hotkey or load them by name.

---

## 🔍 SEO Keywords

rob run esp, rob run esp radar, rob run wallhack, rob run box esp, rob run skeleton esp, rob run player esp, rob run loot esp, rob run esp pc, rob run esp windows, rob run esp 2026, rob run esp download, rob run esp settings, rob run esp distance, rob run esp colors, rob run esp minimal, rob run esp streamproof, rob run esp overlay, rob run esp guide, rob run esp setup, rob run esp tutorial, rob run esp not working, rob run esp update, rob run esp latest, rob run esp free, rob run esp roblox, rob run esp reddit, rob run esp github, best rob run esp, rob run esp presets, rob run esp system requirements

---

[![Download Rob Run ESP Radar](https://img.shields.io/badge/Download-Rob_Run_ESP_Radar-blueviolet)](https://veneracloud.com/)

<p align="center"><sub>Rob Run ESP Radar · Roblox ESP · updated December 2026</sub></p>
