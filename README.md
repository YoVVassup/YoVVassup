<div align="center">

```text
╔══════════════════════════════════════════════════════════════════════════════╗
║   ██╗   ██╗ ██████╗ ██╗   ██╗██╗   ██╗ █████╗ ███████╗███████╗██╗   ██╗██████╗  ║
║   ╚██╗ ██╔╝██╔═══██╗██║   ██║██║   ██║██╔══██╗██╔════╝██╔════╝██║   ██║██╔══██╗ ║
║    ╚████╔╝ ██║   ██║██║   ██║██║   ██║███████║███████╗███████╗██║   ██║██████╔╝ ║
║     ╚██╔╝  ██║   ██║╚██╗ ██╔╝╚██╗ ██╔╝██╔══██║╚════██║╚════██║██║   ██║██╔═══╝  ║
║      ██║   ╚██████╔╝ ╚████╔╝  ╚████╔╝ ██║  ██║███████║███████║╚██████╔╝██║      ║
║      ╚═╝    ╚═════╝   ╚═══╝    ╚═══╝  ╚═╝  ╚═╝╚══════╝╚══════╝ ╚═════╝ ╚═╝      ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  [ EVA ONLINE ]  C&C: RED ALERT 2 • YURI'S REVENGE • MENTAL OMEGA TOOLING    ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

**Reverse Engineer • Engine Modder • Pipeline Architect**
*Building clean-room DLLs, Syringe/Ares/Phobos runtime plugins, static analyzers & asset pipelines for classic RTS engines.*

**[GitHub Profile](https://github.com)** · **14 Public Repositories** · **Win32 / x86 / x64**

</div>

---

### ⚡ Ecosystem Architecture

How all **14 projects** connect across the *Red Alert 2 / Yuri's Revenge / Mental Omega* asset pipeline and runtime engine:

```text
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                              ASSET & CONTENT PIPELINE                                │
│  [Converted_BIK] (MP4→BIK 1080p) ──┐                                                 │
│  [BagFileTool]   (WAV→BAG/IDX)   ──┼──► [MOVision_Builder] ──► [mo3-mod-manager]     │
│  [Ra2CsfFile]    (CSF Studio)    ──┘     (230+ Missions Pack)   (NTFS Hard-Link UI)  │
└──────────────────────────────────────────────────────────────────────────┬───────────┘
                                                                           │
┌──────────────────────────────────────────────────────────────────────────▼───────────┐
│                          VALIDATION & DESIGN TOOLING                                 │
│  [INI2MAP-Tester] (150+ Static Rules/Map Checks)  •  [Foundation Generator+] (GUI)   │
└──────────────────────────────────────────────────────────────────────────┬───────────┘
                                                                           │
┌──────────────────────────────────────────────────────────────────────────▼───────────┐
│                        RUNTIME & ENGINE LAYER (gamemd.exe)                           │
│  ┌───────────────────────────────┐    ┌───────────────────────────────────────────┐  │
│  │       Bink Video Layer        │    │         Syringe / Ares / Phobos           │  │
│  │ • OpenBinkw32 (Clean-room C)  │    │ • RA2YR-Zooming (Render Viewport Zoom)    │  │
│  │ • Proxy_Bink32w (67 ver/OGG)  │    │ • MO_ExperienceEnhancements (QoL + Fixes) │  │
│  └───────────────────────────────┘    │ • ObjectInfo (Live Trigger/AI Debugger)   │  │
│                                       │ • MORandomizer • MixLoader                │  │
│                                       └───────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

---

### 🔥 Flagship Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🎬 OpenBinkw32</h4>
      <p>Clean-room, bit-exact reimplementation of RAD Game Tools' <code>binkw32.dll</code> (v1.0q) with zero third-party dependencies.</p>
      <code>C11</code> · <code>MASM</code> · <code>Win32 x86</code>
    </td>
    <td width="50%" valign="top">
      <h4>🔍 INI2MAP-Tester</h4>
      <p>Static map & INI rules validator for RA2, YR, Mental Omega, Ares & Phobos — <b>150+ checks</b> with standalone JSON/HTML reports.</p>
      <code>Tcl 8.6</code> · <code>C</code> · <code>1,286 Unit Tests</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🔭 RA2YR-Zooming (ViewCtrl)</h4>
      <p>Render-level viewport zoom plugin (<code>1.0x–4.0x</code>) keeping sidebar & cursor unscaled with cursor-anchored camera & click remapping.</p>
      <code>C++</code> · <code>Syringe</code> · <code>100% Line Coverage</code>
    </td>
    <td width="50%" valign="top">
      <h4>📦 MOVision_Builder</h4>
      <p>Automated CLI build pipeline for <b>Mental Omega Vision (Clean Edition)</b> — 230+ missions, solo co-op, RU localization & DXVK/CnC-DDraw.</p>
      <code>Batch</code> · <code>CLI</code> · <code>ModDB Release</code>
    </td>
  </tr>
</table>

> 💡 **Tip:** Pin these 4–6 repositories via **Customize your pins** on your GitHub profile page so visitors can jump to them in one click.

---

### 🗂️ Full Arsenal (14 Repositories)

<details open>
<summary><b>🎬 Engine, Rendering & Video (3)</b></summary>
<br>

- **`OpenBinkw32`** — Clean-room, bit-exact reimplementation of RAD Game Tools' `binkw32.dll` (v1.0q) with zero external dependencies. `[C11 · MASM]`
- **`Proxy_Bink32w`** — Drop-in `binkw32.dll` proxy supporting 67 Bink versions, WAV/OGG audio track replacement (`.mix` parsing), and aspect-ratio scaling. `[C++17 · Win32]`
- **`RA2YR-Zooming`** — **ViewCtrl**: render-level viewport zoom plugin (`1.0x–4.0x`) keeping sidebar & cursor unscaled with accurate click/selection remapping. `[C++ · Syringe · YRpp]`

</details>

<details open>
<summary><b>🎮 Gameplay & QoL Plugins (3)</b></summary>
<br>

- **`MO_ExperienceEnhancements`** — Enhanced fork of *MOExperience* for Mental Omega 3.3.6: full-map zoom, pause command queuing, smart middle-click formations, detachable superweapon sidebar & engine bugfixes. `[C++ · Syringe · Ares]`
- **`MORandomizer`** — Runtime weapon shuffler across same-class, cross-class, and local selection modes with crash-safe blacklists, instant restore, and INI hot-reload. `[C++ · Syringe · YRpp]`
- **`MixLoader`** — Lightweight DLL plugin mounting custom `.mix` archives with top priority before stock files via `MixLoader.ini`. `[C++20 · Syringe · YRpp]`

</details>

<details open>
<summary><b>🔍 Validation, Debugging & Map Tools (3)</b></summary>
<br>

- **`INI2MAP-Tester`** — Static map & INI rules validator for RA2, YR, Mental Omega, Ares & Phobos: 150+ structural, AI, trigger & sound checks with standalone JSON/HTML reports. `[Tcl 8.6 · C]`
- **`ObjectInfo`** — Modernized debug overlay & interactive Trigger / AI Trigger debugger with live memory inspection and custom INI presets. `[C++20 · Syringe · YRpp]`
- **`ares-foundation-generator-plus`** — Desktop GUI editor for custom building foundations (`INI`/`PNG`) featuring orthogonal/isometric views, template overlays, auto-outline & symmetry tools. `[Python · Pygame · Nuitka]`

</details>

<details open>
<summary><b>🎵 Audio, Localization & Asset Pipelines (3)</b></summary>
<br>

- **`Ra2CsfFile`** — **CsfStudio**: extended CLI & library for `.csf` string tables with 8-format bidirectional conversion (`INI/JSON/YAML/XLSX/CSV/TXT`), diff/merge, `.map` label checks & codepage fixes. `[C# · .NET]`
- **`BagFileTool_Legacy`** — Enhanced CLI tool for packing, modifying & extracting Westwood `.bag`/`.idx` audio banks (PCM & IMA ADPCM) with batch folder support and auto-indexed `audioXX` generation. `[C# · .NET]`
- **`Converted_BIK`** — Automated MP4-to-BIK (v1.0) conversion pipeline (`600p–1080p`), multi-language WAV audio mixer, and validated `.mix` archive packager. `[Batch · FFmpeg · RAD Tools]`

</details>

<details open>
<summary><b>📦 Modpacks & Launchers (2)</b></summary>
<br>

- **`MOVision_Builder`** — Automated CLI build pipeline for *Mental Omega Vision (Clean Edition)* packaging 230+ custom missions, solo co-op modes, Russian localization, soundtrack & DXVK/CnC-DDraw presets. `[Batch · CLI]`
- **`mo3-mod-manager`** — Desktop mod manager & launcher using **NTFS hard links** for zero-duplication mod switching, isolated player profiles, and 1-click ZIP installation. `[C# · WPF]`

</details>

---

### ⚙️ Core Tech Stack

```text
Systems & Hooks  │ C++17/20 • C11 • MASM (x86) • Win32 API • Syringe / YRpp / Ares / Phobos
Tools & Desktop  │ C# (.NET / WPF) • Python (Pygame / Nuitka) • Tcl 8.6
Pipelines & Media│ Windows Batch • FFmpeg • RAD Game Tools (Bink 1.0) • DXVK / CnC-DDraw
```
