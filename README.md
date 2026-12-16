<div align="center">

```text
+================================================================================+

|  :: WESTWOOD STUDIOS TACTICAL UPLINK ::  [ BUILD 1.001 // YURI'S REVENGE ]     |
+================================================================================+

|                                                                                |
|   ██╗   ██╗ ██████╗ ██╗   ██╗██╗   ██╗ █████╗ ███████╗███████╗██╗   ██╗██████╗ |
|   ╚██╗ ██╔╝██╔═══██╗██║   ██║██║   ██║██╔══██╗██╔════╝██╔════╝██║   ██║██╔══██╗|
|    ╚████╔╝ ██║   ██║██║   ██║██║   ██║███████║███████╗███████╗██║   ██║██████╔╝|
|     ╚██╔╝  ██║   ██║╚██╗ ██╔╝╚██╗ ██╔╝██╔══██║╚════██║╚════██║██║   ██║██╔═══╝ |
|      ██║   ╚██████╔╝ ╚████╔╝  ╚████╔╝ ██║  ██║███████║███████║╚██████╔╝██║     |
|      ╚═╝    ╚═════╝   ╚═══╝    ╚═══╝  ╚═╝  ╚═╝╚══════╝╚══════╝ ╚═════╝ ╚═╝     |
|                                                                                |
|  > SYSTEM: Win98/XP/7/10/11 (x86/x64)   > TARGET: gamemd.exe / Mental Omega    |
|  > STATUS: EVA ONLINE [READY]           > MODULES: 14 REPOSITORIES LOADED      |
+================================================================================+
```

**`[ REVERSE ENGINEER ]` · `[ ENGINE MODDER ]` · `[ PIPELINE ARCHITECT ]`**
*Keeping classic RTS engines alive, bit-exact, and moddable since the CD-ROM era.*

</div>

---

### 📟 `SYSTEM_INFO.NFO` — Who Am I?

```text
  HANDLE   : YoVVassup
  SECTOR   : C&C: Red Alert 2 / Yuri's Revenge / Mental Omega 3.3.6 (Ares & Phobos)
  MISSION  : Clean-room DLL reimplementations, Syringe runtime hooks, static INI/MAP
             analyzers, Bink video/audio toolchains, and zero-duplication mod launchers.
  MOTTO    : "No .ini edits required. Zero external dependencies. Backward compatible."
```

---

### ⚡ `PIPELINE.BAT` — Ecosystem Architecture

```text
[ MEDIA & ARCHIVES ]                                          [ LAUNCH & DEPLOY ]
  Converted_BIK (MP4 -> BIK 1080p) ─┐
  BagFileTool   (WAV -> BAG/IDX)   ─┼─► MOVision_Builder ───► mo3-mod-manager
  Ra2CsfFile    (CSF Studio CLI)   ─┘   (230+ Missions Pack)  (NTFS Hard-Link UI)
                                                 │
[ VALIDATION & MAPPING ]                         ▼
  INI2MAP-Tester (150+ Rules/Map Checks) ◄───────┼───────► Foundation Generator+ (GUI)
                                                 │
[ RUNTIME INJECTION :: gamemd.exe ]              ▼
  ├── Bink Layer   : OpenBinkw32 (Clean-room C11/MASM) • Proxy_Bink32w (67 ver + OGG)
  ├── Viewport/UI  : RA2YR-Zooming (1x–4x Render Zoom) • ObjectInfo (Trigger Debugger)
  └── Gameplay/QoL : MO_ExperienceEnhancements • MORandomizer • MixLoader
```

---

### 💾 `INSTALL_LOG` — Domain Coverage & Arsenal

```text
  ENGINE & BINK VIDEO   [████████████████████] 100%  (OpenBinkw32, Proxy_Bink32w, Zoom)
  GAMEPLAY & QOL HOOKS  [████████████████████] 100%  (MOExperience, Randomizer, MixLoader)
  STATIC ANALYSIS & GUI [████████████████████] 100%  (INI2MAP-Tester, ObjectInfo, Foundation+)
  AUDIO, CSF & PACKERS  [████████████████████] 100%  (CsfStudio, BagFileTool, Converted_BIK)
  MODPACKS & LAUNCHERS  [████████████████████] 100%  (MOVision_Builder, mo3-mod-manager)
```

---

### 💿 Featured Disks (Flagship Projects)

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>📀 <code>DISK 01:</code> OpenBinkw32</h4>
      <p>Clean-room, bit-exact reimplementation of RAD Game Tools' <code>binkw32.dll</code> (v1.0q) with zero third-party dependencies.</p>
      <code>C11</code> · <code>MASM x86</code> · <code>Drop-in DLL</code>
    </td>
    <td width="50%" valign="top">
      <h4>📀 <code>DISK 02:</code> INI2MAP-Tester</h4>
      <p>Static map & INI rules validator for RA2, YR, Mental Omega, Ares & Phobos — <b>150+ checks</b> with standalone JSON/HTML reports.</p>
      <code>Tcl 8.6</code> · <code>C</code> · <code>1,286 Unit Tests</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📀 <code>DISK 03:</code> RA2YR-Zooming (ViewCtrl)</h4>
      <p>Render-level viewport zoom plugin (<code>1.0x–4.0x</code>) keeping sidebar & cursor unscaled with cursor-anchored camera & click remapping.</p>
      <code>C++</code> · <code>Syringe</code> · <code>100% Line Coverage</code>
    </td>
    <td width="50%" valign="top">
      <h4>📀 <code>DISK 04:</code> MOVision_Builder</h4>
      <p>Automated CLI build pipeline for <b>Mental Omega Vision (Clean Edition)</b> — 230+ missions, solo co-op, RU localization & DXVK/CnC-DDraw.</p>
      <code>Batch CLI</code> · <code>ModDB Addon</code>
    </td>
  </tr>
</table>

---

### 📂 `DIR /W` — Full Repository Index (14 Modules)

<details open>
<summary><b>📁 [01] ENGINE, RENDERING & BINK VIDEO (3)</b></summary>
<br>

- **`OpenBinkw32`** — Clean-room, bit-exact reimplementation of RAD Game Tools' `binkw32.dll` (v1.0q) with zero external dependencies. `[C11 · MASM]`
- **`Proxy_Bink32w`** — Drop-in `binkw32.dll` proxy supporting 67 Bink versions, WAV/OGG audio track replacement (`.mix` parsing), and aspect-ratio scaling. `[C++17 · Win32]`
- **`RA2YR-Zooming`** — **ViewCtrl**: render-level viewport zoom plugin (`1.0x–4.0x`) keeping sidebar & cursor unscaled with accurate click/selection remapping. `[C++ · Syringe · YRpp]`

</details>

<details open>
<summary><b>📁 [02] GAMEPLAY & QOL PLUGINS (3)</b></summary>
<br>

- **`MO_ExperienceEnhancements`** — Enhanced fork of *MOExperience* for Mental Omega 3.3.6: full-map zoom, pause command queuing, smart middle-click formations, detachable superweapon sidebar & bugfixes. `[C++ · Syringe · Ares]`
- **`MORandomizer`** — Runtime weapon shuffler across same-class, cross-class, and local selection modes with crash-safe blacklists, instant restore, and INI hot-reload. `[C++ · Syringe · YRpp]`
- **`MixLoader`** — Lightweight DLL plugin mounting custom `.mix` archives with top priority before stock files via `MixLoader.ini`. `[C++20 · Syringe · YRpp]`

</details>

<details>
<summary><b>📁 [03] VALIDATION, DEBUGGING & MAP TOOLS (3)</b></summary>
<br>

- **`INI2MAP-Tester`** — Static map & INI rules validator for RA2, YR, Mental Omega, Ares & Phobos: 150+ structural, AI, trigger & sound checks with standalone JSON/HTML reports. `[Tcl 8.6 · C]`
- **`ObjectInfo`** — Modernized debug overlay & interactive Trigger / AI Trigger debugger with live memory inspection and custom INI presets. `[C++20 · Syringe · YRpp]`
- **`ares-foundation-generator-plus`** — Desktop GUI editor for custom building foundations (`INI`/`PNG`) featuring orthogonal/isometric views, template overlays, auto-outline & symmetry tools. `[Python · Pygame · Nuitka]`

</details>

<details open>
<summary><b>📁 [04] AUDIO, LOCALIZATION & ASSET PIPELINES (3)</b></summary>
<br>

- **`Ra2CsfFile`** — **CsfStudio**: extended CLI & library for `.csf` string tables with 8-format bidirectional conversion (`INI/JSON/YAML/XLSX/CSV/TXT`), diff/merge, `.map` label checks & codepage fixes. `[C# · .NET]`
- **`BagFileTool_Legacy`** — Enhanced CLI tool for packing, modifying & extracting Westwood `.bag`/`.idx` audio banks (PCM & IMA ADPCM) with batch folder support and auto-indexed `audioXX` generation. `[C# · .NET]`
- **`Converted_BIK`** — Automated MP4-to-BIK (v1.0) conversion pipeline (`600p–1080p`), multi-language WAV audio mixer, and validated `.mix` archive packager. `[Batch · FFmpeg · RAD Tools]`

</details>

<details open>
<summary><b>📁 [05] MODPACKS & LAUNCHERS (2)</b></summary>
<br>

- **`MOVision_Builder`** — Automated CLI build pipeline for *Mental Omega Vision (Clean Edition)* packaging 230+ custom missions, solo co-op modes, Russian localization, soundtrack & DXVK/CnC-DDraw presets. `[Batch · CLI]`
- **`mo3-mod-manager`** — Desktop mod manager & launcher using **NTFS hard links** for zero-duplication mod switching, isolated player profiles, and 1-click ZIP installation. `[C# · WPF]`

</details>

---

### 🖥️ `CONFIG.SYS` — Tech Stack

```text
  LOW-LEVEL & HOOKS  ::  C++17/20 • C11 • MASM (x86) • Win32 API • Syringe • YRpp • Ares • Phobos
  DESKTOP & CLI      ::  C# (.NET / WPF) • Python (Pygame / Nuitka) • Tcl 8.6
  MEDIA & AUTOMATION ::  Windows Batch • FFmpeg • RAD Game Tools (Bink 1.0) • DXVK • CnC-DDraw
```

---

<div align="center">

```text
--------------------------------------------------------------------------------
  [ ESTABLISHING BATTLEFIELD CONTROL... STANDBY ]
  Best viewed at 800x600x16 High Color • Powered by Syringe, C++ & Nostalgia
--------------------------------------------------------------------------------
```

</div>
