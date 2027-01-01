# FlasHelper (V103d)

[한국어 README](https://github.com/flashelper-official/FlasHelper/blob/main/README.ko.md)

- **Release Page:** [View v1.0.3d Release](https://github.com/flashelper-official/FlasHelper/blob/main/RELEASE_NOTES.md)
- **Download (x64 default):** [FlasHelperV103d.zip](https://github.com/flashelper-official/FlasHelper/releases/download/v1.0.3d/FlasHelperV103d.zip)
- **Download (x86 secondary):** [FlasHelperV103d_x86.zip](https://github.com/flashelper-official/FlasHelper/releases/download/v1.0.3d/FlasHelperV103d_x86.zip)

A general-purpose Windows automation utility designed to improve efficiency on repetitive tasks.

🛡️ Security Verification (VirusTotal)

- VirusTotal Scan Result: Clean (0 detections — no security vendors flagged this file as malicious)
- SHA-256 (`FlasHelperV103d.zip`): `dece0934b8f3571df7bddb0ae0de900631188f28618bcb4c2effaf1a41e02393`
- **VirusTotal Report:** [View VirusTotal Report](https://www.virustotal.com/gui/file/dece0934b8f3571df7bddb0ae0de900631188f28618bcb4c2effaf1a41e02393)
- This software includes global hotkey and input automation features, but its safety has been verified by all major antivirus engines.

## 📋 System Requirements

- **OS:** Windows 10 / Windows 11 (64-bit / x64)
- **Required Runtime:** **.NET Desktop Runtime 10.0 (LTS)** or higher (**x64** version required)
  - Distributed as a native 64-bit (**x64**) build; please ensure the **x64** version of .NET Desktop Runtime is installed.
  - If any x64 Desktop Runtime (`.NET 10.0 / 11.0`) is already installed on your PC, the application will launch directly without additional installation.
  - If not installed, launching the app automatically prompts you to download the **.NET Desktop Runtime (x64)**.
- 👉 Download: https://dotnet.microsoft.com/en-us/download/dotnet/10.0

## 🚀 Installation & Usage

1. Extract the `.zip` archive downloaded from the Releases page under `https://github.com/flashelper-official/FlasHelper/` into a folder of your choice.
   *(Important: Do not move `FlasHelper.exe` alone; keep all bundled `.dll` and `.json` files alongside the `Config` folder in the same directory.)*
2. Double-click **`FlasHelper.exe`** to launch.
3. On first launch, the application automatically detects your OS language and initializes default themes and settings in the `Config` folder. You can switch languages anytime in the settings menu.

## ✨ Key Features

- **Multi-Slot Automation**: Supports Simultaneous (parallel), Sequential (alternates 1→2→3 once per cycle), and Continuous (completes each slot's configured repeat count before moving to the next) modes
- **Timeline Macro Editor**: Keyboard/mouse recording, conditional branching (`If`, `While`, `Until`, `Goto`, `Loop`), `Exclusive Zone` synchronization, and Find & Replace / Replace All (`Ctrl+F` / `Ctrl+H`)
- **Screen Recognition & Search**: Image/color search (auto-tracking center coordinates with mouse move/click integration), RGB color match/mismatch detection, and screen region image similarity matching
- **Web & App Launch/Close Integration**: `OPEN_URL`/`CLOSE_URL` (supporting browser-isolated app windows) and executable, document, and PowerShell (`.ps1`) launch/close (`OPEN_FILE`/`CLOSE_FILE`)
- **Convenience & Safety Features**: Emergency Stop hotkey (default F7), screen-corner fail-safe (4-corner option), Mini Mode (Ctrl + 2), Click-Through Mode (Ctrl + 3), Stopwatch OSD (with optional Click-Through evasion), searchable built-in Help Guide (`?`), and 12 themes
- **Flexible Screen Layout Arrangement**: 8 layout presets and a custom layout editor (36 combinations), per-panel show/hide toggles, and unified window size, position, and layout save/restore
- **System Tray & External `.json` Integration**: Quick tray controls and balloon notifications, double-clicking `.json` files in File Explorer to launch, per-folder isolation, and multi-window (duplicate instance) control
- **Real-Time Status Tracking & Process Name Sync**: Real-time monitoring via Execution/Input status windows and Task Manager process name synchronization with custom program titles
- **Multi-Language Support (15 Built-in Languages + Custom Languages)**: Korean, English, Japanese, Simplified Chinese, Indonesian, French, Traditional Chinese, German, Spanish, Portuguese (Brazil), Russian, Vietnamese, Turkish, Polish, and Italian
  - **Adding a Custom Language**: Copy an exported language file (e.g., `Languages/en/en.json`), translate it, and save it as `Languages/{code}.json` or `Languages/{code}/{code}.json` (e.g., `Languages/th.json`) in the same folder as `FlasHelper.exe`. Set `"_lang_name"` inside the JSON to customize its name in the language dropdown. *(Note: RTL languages such as `ar`, `he`, `fa`, and `ur` are excluded.)*

### 🖼️ Screenshots

- **Timeline Macro Editor** (Condition matching, test results & timeline editing)

<img width="1091" height="690" alt="macroeditor" src="https://github.com/user-attachments/assets/1093e896-7784-407c-8345-ea22f3a313f5" />

- **Main Panel & Condition Setup** (Macro creation, condition branching & region overlay)

<img width="853" height="698" alt="macropaneladd" src="https://github.com/user-attachments/assets/7a0f418b-3ca6-462d-92c4-94edcfe0776c" />

- **Language & Advanced Settings** (Safety guards, screen layout & multi-window options, language selection & update check)

<img width="771" height="700" alt="advanced" src="https://github.com/user-attachments/assets/3c083188-582e-4c46-bede-fc5c2049cb4d" />

## ⚠️ Notice & Disclaimer

This software is a general-purpose automation tool designed to improve productivity for repetitive tasks. Users are solely responsible for how they use this software. Using this tool in violation of the Terms of Service (ToS) of any third-party software, websites, or online games is strictly prohibited. The developer assumes no liability for any account bans, legal disputes, or damages resulting from the misuse of this software.

## 💖 Support

All features of this software are 100% free with no restrictions. If you find this tool helpful, you can support the developer via the link below.

👉 buymeacoffee Support: https://buymeacoffee.com/flashelper

## Copyright & Open Source Notice

Copyright (c) 2026 FlasHelper. All rights reserved.

Copyright belongs to the developer. Free use is permitted, but unauthorized modification, reverse engineering (decompilation), and redistribution (including altering support links) without permission are strictly prohibited.
