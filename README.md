<div align="center">

<!-- Animated EVA Terminal Header -->
<img src="https://demolab.com" alt="EVA Terminal Header" />

[![ModDB](https://shields.io)](https://moddb.com)
[![Focus](https://shields.io)](https://github.com)
[![Platform](https://shields.io)](https://github.com)

</div>

---

### ⚡ Ecosystem Architecture

How all **14 tools** connect across the *Red Alert 2 / Yuri's Revenge / Mental Omega* asset pipeline and runtime engine:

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

<div align="center">

<a href="https://github.com">
  <img src="https://vercel.app" alt="OpenBinkw32" />
</a>
<a href="https://github.com">
  <img src="https://vercel.app" alt="INI2MAP-Tester" />
</a>
<a href="https://github.com">
  <img src="https://vercel.app" alt="RA2YR-Zooming" />
</a>
<a href="https://github.com">
  <img src="https://vercel.app" alt="MOVision_Builder" />
</a>

</div>

---

### 🗂️ Full Arsenal (14 Repositories)

<details open>
<summary><b>🎬 Engine, Rendering & Video (3)</b></summary>
<br>

- **[OpenBinkw32](https://github.com)** `C11` `MASM` — Clean-room, bit-exact reimplementation of RAD Game Tools' `binkw32.dll` (v1.0q) with zero external dependencies.
- **[Proxy_Bink32w](https://github.com)** `C++17` `Win32` — Drop-in `binkw32.dll` proxy supporting 67 Bink versions, WAV/OGG audio track replacement (`.mix` parsing), and aspect-ratio scaling.
- **[RA2YR-Zooming](https://github.com)** `C++` `Syringe` `YRpp` — **ViewCtrl**: render-level viewport zoom plugin (`1.0x–4.0x`) keeping sidebar & cursor unscaled with accurate click/selection remapping.

</details>

<details open>
<summary><b>🎮 Gameplay & QoL Plugins (3)</b></summary>
<br>

- **[MO_ExperienceEnhancements](https://github.com)** `C++` `Syringe` `Ares` — Enhanced fork of *MOExperience* for Mental Omega 3.3.6: full-map zoom, pause command queuing, smart middle-click formations, detachable superweapon sidebar & bugfixes.
- **[MORandomizer](https://github.com)** `C++` `Syringe` `YRpp` — Runtime weapon shuffler across same-class, cross-class, and local selection modes with crash-safe blacklists, instant restore, and INI hot-reload.
- **[MixLoader](https://github.com)** `C++20` `Syringe` `YRpp` — Lightweight DLL plugin mounting custom `.mix` archives with top priority before stock files via `MixLoader.ini`.

</details>

<details open>
<summary><b>🔍 Validation, Debugging & Map Tools (3)</b></summary>
<br>

- **[INI2MAP-Tester](https://github.com)** `Tcl 8.6` `C` — Static map & INI rules validator for RA2, YR, Mental Omega, Ares & Phobos: 150+ structural, AI, trigger & sound checks with standalone JSON/HTML reports.
- **[ObjectInfo](https://github.com)** `C++20` `Syringe` `YRpp` — Modernized debug overlay & interactive Trigger / AI Trigger debugger with live memory inspection and custom INI presets.
- **[ares-foundation-generator-plus](https://github.com)** `Python` `Pygame` `Nuitka` — Desktop GUI editor for custom building foundations (`INI`/`PNG`) featuring orthogonal/isometric views, template overlays, auto-outline & symmetry tools.

</details>

<details open>
<summary><b>🎵 Audio, Localization & Asset Pipelines (3)</b></summary>
<br>

- **[Ra2CsfFile](https://github.com)** `C#` `.NET` — **CsfStudio**: extended CLI & library for `.csf` string tables with 8-format bidirectional conversion (`INI/JSON/YAML/XLSX/CSV/TXT`), diff/merge, `.map` label checks & codepage fixes.
- **[BagFileTool_Legacy](https://github.com)** `C#` `.NET` — Enhanced CLI tool for packing, modifying & extracting Westwood `.bag`/`.idx` audio banks (PCM & IMA ADPCM) with batch folder support and auto-indexed `audioXX` generation.
- **[Converted_BIK](https://github.com)** `Batch` `FFmpeg` `RAD Tools` — Automated MP4-to-BIK (v1.0) conversion pipeline (`600p–1080p`), multi-language WAV audio mixer, and validated `.mix` archive packager.

</details>

<details open>
<summary><b>📦 Modpacks & Launchers (2)</b></summary>
<br>

- **[MOVision_Builder](https://github.com)** `Batch` `CLI` — Automated CLI build pipeline for *Mental Omega Vision (Clean Edition)* packaging 230+ custom missions, solo co-op modes, Russian localization, soundtrack & DXVK/CnC-DDraw presets.
- **[mo3-mod-manager](https://github.com)** `C#` `WPF` — Desktop mod manager & launcher using **NTFS hard links** for zero-duplication mod switching, isolated player profiles, and 1-click ZIP installation.

</details>

---

### 📊 Telemetry & Stack

<div align="center">

![C++](https://shields.io)
![C](https://shields.io)
![C#](https://shields.io)
![Python](https://shields.io)
![Tcl](https://shields.io)
![Assembly](https://shields.io)
![Windows](https://shields.io–11-0078D6?style=flat-square&logo=windows&logoColor=white)

<br>

<img src="https://vercel.app" alt="GitHub Stats" />
<img src="https://vercel.app" alt="Top Languages" />

</div>
