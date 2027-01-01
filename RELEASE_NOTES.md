## FlasHelper v1.0.3d (1.0.3.4)

[한국어 RELEASE_NOTES](https://github.com/flashelper-official/FlasHelper/blob/main/RELEASE_NOTES.ko.md)

- **Release Page:** https://github.com/flashelper-official/FlasHelper/releases/tag/v1.0.3d
- **Download (x64 Default):** [FlasHelperV103d.zip](https://github.com/flashelper-official/FlasHelper/releases/download/v1.0.3d/FlasHelperV103d.zip)
- **Download (x86 Fallback):** [FlasHelperV103d\_x86.zip](https://github.com/flashelper-official/FlasHelper/releases/download/v1.0.3d/FlasHelperV103d_x86.zip)

`v1.0.3d` improves **layout preset save reliability** and **window layout and panel size save/restore stability**.

### 🔄 What's New

- **Reliable Layout Preset Saving & Error Reporting**:
  - Sanitized invalid window bounds before saving a layout preset from the title bar (`⊞`) or system tray menu, and fixed the issue where a saved confirmation message appeared even when saving failed.
  - When a save error occurs, the actual reason is now shown in the status bar and a warning dialog, and non-ASCII preset names are stored cleanly without Unicode escaping.
- **Immediate Layout Sync & Panel Size Restore Stability**:
  - Layout changes (preset selection, custom layout dialog, and show/hide panel toggles) now immediately persist to the window position file as well, preventing rollbacks on reload or restart.
  - Closing or saving while a single panel is stretched in a split layout no longer overwrites your saved custom panel width.
  - Removed duplicate saves during shutdown and streamlined startup so saved window dimensions are applied cleanly without an extra initial resize pass.
  - Improved window scale, width, and height parsing on locales that use a comma (`,`) decimal separator, and switched macro panel settings to atomic file saves.

## FlasHelper v1.0.3c (1.0.3.3)

`v1.0.3c` introduces a per-macro **Apply Global Random %** option, **Show Click Ring** (applied to both helper slots and macros), **Batch Macro Settings**, and the **Recording Cleanup & Pattern Combiner**, along with **window icon display and pause/resume timing fixes**.

### 🔄 What's New

- **Per-Macro Global Random % Option**:
  - Added an **Apply Global Random %** checkbox to the macro add/edit dialog and the Macro Editor. Macros with the option on follow the main window's global random-percent setting at runtime, while macros with it off always run with their original timings.
  - The option is stored together with each macro — in both macro set files and individual macro files — and takes effect per macro. Per-step `±N%` random delays written inside a macro keep working as before regardless of this option.
  - Existing macros keep their previous behavior until the option is explicitly saved with them: macros run from slots apply the global random percent by default, and macros in the Macro Panel do not apply it by default.
- **No Input Burst After Pauses**:
  - When a macro resumes after being paused, waiting on an exclusive section, or waiting for the target window to become active, events that were delayed during the wait no longer fire all at once. The remaining time intervals are preserved, so playback continues at the original pace.
- **Show Click Ring & Color Picker Added (Helper Slots & Macros)**:
  - Added a **Show Click Ring** toggle with a side-by-side color picker (swatch and button) to the main **Advanced Settings** popup so you can turn it on or off and choose your preferred color anytime.
  - When enabled, a brief transparent ring effect appears on screen whenever **helper slots** or **macros** perform a mouse click (Left/Right/Middle/X1/X2), and your chosen color is saved across restarts. The overlay is excluded from screen captures and translated across all 15 supported languages.
- **Batch Edit for Selected Macros**:
  - Select 2 or more macros with `Ctrl`/`Shift` and right-click **Batch Edit Selected Macros...** to update their **repeat count** and **3-state random-percent mode** (Follow Global / Custom % / Off) all at once.
- **Recording Cleanup & Pattern Combiner**:
  - Use the right-click **Analyze & Combine Patterns...** menu to clean up tiny mouse-movement noise, merge consecutive delays, extract repeated action patterns, and combine them into a new macro without modifying the originals.
- **Title Bar & Dialog Window Icons**:
  - Applied the FlasHelper icon across the main window title bar and all child dialogs.

## FlasHelper v1.0.3b (1.0.3.2)

`v1.0.3b` focuses on **Macro Panel (`.mse`), Profile & Slot Sync Stability**, **Macro Editor Localization & Input State Window Recovery**, and **Browser App Mode & External Macro IPC Security Hardening**.

### 🔄 What's New

- **Macro Panel (`.mse`), Profile & Slot Stability Fixes**:
  - Automatically saves unsaved `.mse` edits before preset/profile switching, loading another `.mse`, window closing, and hotkey exit, while preserving unsaved changes in shared panel mode and marking overwrites as modified.
  - Preserves edits made right before switching profiles when switching back, and adds save-failure alerts plus full-path tooltips on the `.mse` filename box.
  - Automatically exports in-memory steps when opening a slot's macro in the Macro Editor if its `.json` file is missing or empty, and live-syncs the slot `Action Mode` dropdown (`Play:<name>`) with `Config\macros\*.json`.
  - Fixed `Immediate Start` special slots on preset switch so they wait for the target program even when `FlasHelper` currently has focus.
- **Horizontal Tilt Wheel (`Wheel Left` / `Wheel Right`) Support**:
  - Added horizontal tilt-wheel (`Wheel Left` / `Wheel Right`) mouse actions across the Macro Panel, Macro Editor, Macro Recorder, and Input State Window.
- **Macro Editor Localization & Input State Window Recovery**:
  - Localized `Text` step details (`Text: ...`) in the Macro Editor across non-Korean UI languages.
  - Centered the Keyboard/Mouse Input State window on the main window, clamped it to the current monitor's work area, and recovered off-screen windows instead of closing them.
- **Security & Diagnostics Hardening**:
  - Hardened browser app-mode launches (Edge/Chrome/Whale) by passing arguments safely without string-interpolation injection risks.
  - Restricted the external `.json` macro pipe to the current Windows user session in addition to the install folder.
  - Improved internal error diagnostics across automation, condition evaluation, and window handling so unexpected failures are no longer silently ignored.

## FlasHelper v1.0.3a (1.0.3.1)

`v1.0.3a` introduces **Unified Slots (1–24) with Horizontal/Vertical layouts**, **Title Bar (`⊞`) & System Tray Layout Presets (Save / Load / Delete)**, and **Tray Profile/Theme Switching, Separate Macro Panel Duplicate Hotkey Check & `ALT` Beep Fix**, along with **window layout & size-restore stabilization** and **strengthened WPF layout self-test verification**.

### 🔄 What's New

- **Unified Slots (1–24), Horizontal/Vertical Layouts & Balanced 2-Row Mini Mode**:
  - Unified all **1–24 slots** so any slot can freely use standard, `[Solo]`, or `[Macro]` actions without the legacy 1–6 / 7–12 split.
  - Added an **Action** popup on the slot header to configure **slot count (1–24)** and **layout direction (Horizontal / Vertical)**, with exact cell-based window delta sizing when expanding/collapsing the `Hotkey` column and automatic down-scaling for hotkey labels on narrow widths.
  - When more than 12 slots are active, Mini Mode indicators automatically split into two balanced rows (50/50 for even counts, +1 on the top row for odd counts).
- **Title Bar (`⊞`) & System Tray Layout Presets (Save / Load / Delete)**:
  - Added a `⊞` button on the title bar and a **Layout Presets** submenu in the system tray to save, load, and delete named layout presets (`layout_presets.json`), preserving window bounds, font scale, 3-panel layout, expander states, slot direction/count, and expanded states.
- **Tray Profile/Theme Switching, Separate Macro Panel Duplicate Check & `ALT` Beep Fix**:
  - Added **Switch Profile** and **Switch Theme** submenus to the system tray right-click menu with active-item checkmarks.
  - Added **Check Macro Panel Duplicate Hotkeys** inside Macro Panel Settings: when disabled, overlapping macro start hotkeys run simultaneously without a warning popup; when enabled, warnings and simultaneous-execution blocking apply (while Macro Panel ↔ Helper slot conflicts follow **Duplicate Hotkey Check** in Advanced Settings).
  - Suppressed Windows default system beeps (`WM_SYSCHAR`/`WM_MENUCHAR`) when switching presets or triggering `ALT`-combo hotkeys such as `ALT+1` and `ALT+2`.
- **Window Layout & Size Restore Stabilization**:
  - Prevented leaving the primary monitor work area (`WorkArea`) on preset switch, reset, and section-height recalculation (preserving multi-monitor placement)
  - Prevented unnecessary small scrollbars on the Main panel in `Vertical3` layouts
  - Fixed state-cache (`_stateHeightCache`) restore so a user-shrunk baseline height is no longer forced back to the default height
  - Adjusted `MinHeight` so it no longer blocks shrinking in the `Main`-only state (all expanders collapsed), and improved `Horizontal3` Main-only height calculation
  - Fixed forced amplification to `695px` and toggle-order height inconsistencies in `LeftSplit` / `RightSplit` `Slot-tall` layouts at shrunk heights (below `695px`) with collapsed expanders across restart, vertical resize, and mixed `Ctrl+1`/`Ctrl+M` toggles
- **WPF Layout Self-Test Verification Strengthened (`29/29 PASSED`)**:
  - All 29 `SelfTestRunner` scenarios passed (real-use cycles, micro-resizes, restart + mixed toggles, English run via `-RunEng`, and partial re-verification via `-FailedOnly`/`-Tests`)
  - Verification video: [FlasHelper — Automated WPF Layout Self-Test Verification (YouTube)](https://www.youtube.com/watch?v=Z4VKATsPFx4)

## FlasHelper v1.0.3

`v1.0.3` introduces **Macro Settings Tray, Marker & Image Result Integration and Cleanup**, **Run/Input State Window Improvements with External `.json` Macro Association & Multi-Window Support**, **Custom Program Title / Task Manager Process Name Sync**, and a **Visual 3-Panel Window Layout Customizer with Size Preservation/Restore**.

### 🔄 What's New

- **Macro Settings Tray, Marker & Cleanup**:
  - Implemented **Start Minimized to System Tray** and **Blink Icon & Balloon Notification on Toggle** using a system tray icon with Open/Exit menu and double-click restore.
  - Wired **Show Start/Stop Color Recognition Markers on Screen** and **Show Start Image Match Result** in Macro Settings, and removed unimplemented IME layout/detection placeholders from the dialog.
  - Added **Start/Stop Main Helper**, **Toggle Macro Panel Mode**, **Run Individual Macro** (left-upward submenu with `◀` indicator), and **Emergency Stop** to the tray context menu, plus theme-, opacity-, and click-through-aware tray balloon notifications.
- **Run/Input State Windows & External `.json` Macro Association**:
  - Updated the **Macro Run State** window to list all steps with live active-step highlighting and a **Clear Log** button, and mirrored injected macro keyboard/mouse inputs live in the **Keyboard/Mouse Input State** window.
  - Added **Auto-run macro when opening external .json file** (disabled by default) in Advanced Settings, backed by folder-scoped single/multi-instance IPC (`NamedPipe`) and macro JSON schema validation.
  - Added **Allow multiple program instances (multi-window)** in the main **Advanced Settings** panel (disabled by default to restore/focus the existing window; when enabled, an adjacent **Prompt on duplicate launch** option lets users choose between a confirmation dialog or immediate multi-window launch).
- **Custom Program Title & Task Manager Process Name Sync**:
  - Fixed `MacroPanelSettings.Load()` so custom titles starting with `FlasHelperV...` (e.g., `FlasHelperV102Test`) are preserved instead of being reset to the default version name, and synced the window title immediately on startup.
  - Updated `ProcessAliasLauncher` to create an independent alias executable copy and patch its PE `FileDescription` resource so both the **Processes** and **Details** tabs in Windows Task Manager display the custom program name while keeping `ProductName` intact for stale alias cleanup.
- **Visual 3-Panel Layout Customizer & Responsive Window Sizing**:
  - Added 8 layout presets plus an interactive **Customize Layout...** dialog (`6` split structures × `3` swappable panels = `36` combinations) with click-to-swap / drag-and-drop preview and individual **Show Settings** / **Show Slots** toggles.
  - Preserved user-resized window dimensions via delta-based sizing when toggling panels, expanding/collapsing the `Hotkey` column, or folding Settings sections, and saved/restored layout presets alongside **Save/Load Window Pos**.
  - Added automatic **Default Size** recovery buttons in the title bar (`↺`) and bottom of the Slot panel when the main Settings panel is hidden, plus a **Default Size** action in the system tray menu.

## FlasHelper v1.0.2f (1.0.2.6)

`v1.0.2f` adds a **Stopwatch OSD**, **Find & Replace / Replace All in the Macro Editor**, and a **searchable Help Guide**, along with **execution stability, safety, and 15-language localization improvements**.

### 🔄 What's New

- **Stopwatch ON/OFF in Advanced Settings**:
  - Added a `Stopwatch` toggle in Advanced Settings to display a live elapsed-time and Running/Paused/Standby OSD (with drag-to-move, right-click reset, and an optional `Evade on Click-Through` sub-option for click-through + cursor evasion during Overlay mode).
- **Macro Editor Find & Replace / Replace All**:
  - Added a **Find & Replace** button and `Ctrl+F` / `Ctrl+H` shortcuts in the Macro Edit window.
  - Supports **Use Selected**, **Replace in selected items only**, **Find Next**, **Replace**, and **Replace All** to batch-update delays, mouse actions, and keyboard steps with instant duration and count updates.
- **Searchable Built-In Help Guide**:
  - Added a Help Guide window accessible from the title bar `?` button and the `Help` button in Advanced Settings, organized by category with live `Ctrl+F` keyword search.
- **Global `FontScale` Sync Across All Popups & Child Windows**:
  - Adjusting the font scale on the main panel now scales Advanced Options, Macro Editor, action/condition dialogs, Theme Editor, Stopwatch OSD, and the Help Guide proportionally.
- **Native 64-Bit (`x64`) Build Transition**:
  - Switched from a 32-bit (`x86`) build to a **native 64-bit (`win-x64`) build**, allowing 64-bit Windows systems to run directly on the `x64` .NET Desktop Runtime without needing an extra `x86` runtime.
- **Stability, Safety & Localization Improvements**:
  - Fixed potential concurrency issues when starting/stopping individual slots and corrected preset auto-start condition checks.
  - Fixed macro panel hotkey matching so pressing a modifier combo (e.g., `Ctrl+Shift+F2`) no longer triggers a separate single-key macro on the same base key (e.g., `F2`).
  - Fixed `if_color` / `if_image` branch line-number remapping and range validation in the Macro Editor so True/False branches no longer collide, and safely clamped invalid interval values.
  - Improved preset auto-start detection so active slots loaded from saved settings are reliably recognized.
  - Connected automatic retry on transient URL/file launch failures, `{last_x}` / `{last_y}` / `{macro_name}` context template substitution, and duplicate macro start protection.
  - Protected critical Windows system processes from accidental termination by macro close actions and enforced HTTPS validation when opening update links.
  - Fixed an issue where some labels in Brazilian Portuguese (`pt-BR`) fell back to English and completed translations across all 15 supported languages.

## FlasHelper v1.0.2e (1.0.2.5)

`v1.0.2e` improves overall stability and usability, including **hook crash prevention**, **left/right-click hotkey blocking**, **Mini Mode opacity & macro/editor hotkeys**, **reliable audio playback & exclusive-zone gating**, and **15-language support**.

### 🔄 What's New

- **Prevent Unexpected Crashes, UI Hangs & Auto-Recover Stalled Hooks**:
  - Fixed a low-level mouse/keyboard hook callback issue that could cause the app to terminate unexpectedly, and improved reliability so pressed keys and mouse buttons are always released on emergency stop.
  - Added SPTM hook-health monitoring with cooldown-guarded auto-recovery and UI shutdown timeout guards to prevent unresponsive hangs.
- **Block Left/Right Mouse Clicks Across All Hotkeys**:
  - Disallowed assigning or triggering `Left Click` and `Right Click` across all global and slot hotkeys (including exit), and automatically cleaned up legacy saved entries.
- **Mouse Wheel Left/Right Tilt (`WHEELLEFT`/`WHEELRIGHT`) & Input State Monitor Support**:
  - Added capture and execution support for horizontal tilt-wheel inputs (`WHEELLEFT`/`WHEELRIGHT`, including modifier combos) across all global and slot hotkeys, plus real-time Up/Down/Left/Right wheel LEDs in the Macro Input State window.
- **Preserve Window Opacity When Restarting in Mini Mode**:
  - Fixed an issue where restarting directly into Mini Mode reset window opacity back to `100%` instead of keeping the saved level.
- **Updater Reliability Improvements**:
  - Added retry handling during update extraction to prevent failures caused by temporary file locks.
- **Live Opacity `-`/`+` Buttons, Hotkeys (`PAGEDOWN`/`PAGEUP`) & Popup Transparency Sync**:
  - Added 5% `-`/`+` opacity buttons with right-click rebindable hotkeys (default `PAGEDOWN`/`PAGEUP`) that also work immediately in Mini Mode.
  - Synced window opacity and Mouse-Over 100% behavior across the Advanced Options popup and all Macro Panel child dialogs.
- **Mini Mode Status/Mode Controls & Macro/Editor Toggle Hotkeys**:
  - Fixed Mini Mode buttons to display custom bound hotkeys dynamically, added theme-aware executable (`●`/`❚❚`) and Solo/Mixed badges with direct click-to-toggle support on the Mini Mode status bar.
  - Added right-click rebindable ON/OFF hotkeys (unbound by default) to the `Macro` and `Editor` buttons so they can be toggled directly without exiting Mini Mode.
- **Secondary Hotkeys Option, Customizable Bind Modifier & Editor Support**:
  - Added a `Use Secondary Hotkeys` toggle (OFF by default) in Advanced Settings with a right-click customizable bind modifier (default `CTRL+ALT`), supporting secondary hotkeys across both the main window and the **Macro Editor** (including `X1`/`X2`/Middle mouse buttons).
  - Also fixed `X2` start vs. modifier-combo emergency watchdog false triggers, `CTRL+ALT` macro/editor toggle detection, instant tooltip updates on key changes, capture-mode `F12`/`F1` color/move recording, and transparency + Mouse-Over 100% sync for the Color Condition window and all Macro Panel popups.
- **Exclusive Zone, Sound Playback & 15-Language/Theme UI Polish**:
  - Prevented queued condition macros from firing prematurely while another macro holds an exclusive execution block, and switched start/stop/beep sound playback to direct `SoundPlayer` WAV/synthesized output so audio works reliably even when Windows System Sounds are muted.
  - Added Turkish (`tr`), Polish (`pl`), and Italian (`it`) for **15 total languages**, and improved theme contrast on checkboxes, radio buttons, and popups.

## FlasHelper v1.0.2d

`v1.0.2d` fixes **missing startup update checks when launching directly into Mini Mode**.

### 🔄 What's New

- **Fix Startup Update Check in Mini Mode (`MainWindow`, `UpdateManager`)**:
  - Ensured update checks and the update prompt run reliably after `ContentRendered` even when the app restarts directly into Mini Mode.
- **Mouse Button (`X1`/`X2`/`Wheel Up`/`Wheel Down`) Support Across All Hotkeys (`HotkeyManager`)**:
  - Added capture and execution support for `X1`, `X2`, Middle, Right-click, **`Wheel Up` (`WHEELUP`)**, and **`Wheel Down` (`WHEELDOWN`)** (including modifier combos) across Start, Stop, global, and slot hotkeys.
- **Click/Wheel-Only Macro Steps Without Forced `(0, 0)` (`MacroAddMouseDialog`, `MacroStepConverter`)**:
  - Unchecking Absolute Position when configuring a mouse click or wheel action now records and executes only the click/wheel action at the current cursor position without inserting a `Relative (0, 0)` offset.
- **Preserve Active Overlay (Click-Through) State Across Preset Switches (`MainWindow`)**:
  - Fixed an issue where switching presets via hotkey in either the Main Panel or Mini Mode turned off an active click-through overlay even when the target preset also had click-through enabled.
- **Reduced Hook, UI, and Thread Overhead During Macro Execution (`HotkeyManager`, `UiControlManager`, `MacroDispatcher`)**:
  - Bypassed injected synthetic keystrokes early in the keyboard hook, skipped invisible slot-flash UI updates in Mini/Minimized mode, avoided spawning unused color-condition threads, and replaced busy spin-waits on standard delays with `Thread.Yield()`.
- **Fix Profile Overwrite on Profile Switch (`ProfileConfigManager`, `TotalManager`, `LogicEngine`)**:
  - Prevented theme restoration and UI control sync during profile switching from overwriting the target profile with the previous profile's settings/slots, and restored the target profile's saved `current_preset` and preset hotkeys.

## FlasHelper v1.0.2c

`v1.0.2c` brings **preset hot-swap opacity preservation**, **prevention of false modifier-hotkey triggers (`ALT+F`)**, **automatic pressed-input release on normal stop**, and a **selectable 4-outer-corner failsafe option**.

### 🔄 What's New

- **Preset Hot-Swap Opacity Preservation & Slider Responsiveness**:
  - Preserved the active window opacity across `ALT+1` / `ALT+2` preset swaps and improved opacity slider click-and-drag responsiveness.
- **150% Scaling Macro Panel Scrollbar Fix**:
  - Prevented unnecessary main-panel scrollbars when opening or closing the Macro Panel at 150% scaling.
- **Prevent False Modifier Hotkey Triggers (`ALT+F`)**:
  - Fixed false hotkey triggers caused by transient modifier state after `ALT+1`/`ALT+2` hot-swaps or `ALT+TAB`.
- **Auto-Release Held Keys & Mouse Buttons on Normal Stop**:
  - Extended held-input cleanup to normal stop (`End`/`F6`) as well as emergency stop so actually pressed mouse buttons and keys are released cleanly.
- **Emergency-Stop Click Guard & 4-Outer-Corner Option**:
  - Prevented accidental Left/Right-click assignment to the Emergency Stop hotkey.
  - Added the **`Use All 4 Outer Corners`** option in Advanced Settings to choose between top-left `(0,0)` only and all 4 outer screen corners (localized in all 12 languages).

## FlasHelper v1.0.2b

`v1.0.2b` expands **helper slot mouse & modifier hotkey support**, adds **automatic scrollbar compensation at 150% scaling**, and reinforces **SSOT, Atomic I/O, and cross-division delegation compliance**.

### 🔄 What's New

- **Expanded Helper Slot Hotkeys (`HotkeyManager`)**:
  - Added capture and playback support for **X1, X2, Middle-click**, **`CTRL`/`ALT`/`SHIFT` modifier combinations**, `F13`–`F24`, NumPad operators, and OEM symbol keys
  - Latched modifier states during key capture and suppressed post-capture mouse-up events to prevent accidental browser navigation or context menus
- **150% Scaling & Startup Scrollbar Compensation**:
  - Tightened `Expander` spacing and added automatic `LeftScrollViewer` height compensation during both window reset and app startup (`Loaded`/`ContentRendered`) so no unnecessary scrollbar appears at 150% DPI/FontScale
- **Color/Image Condition `Send Key` Parsing & Display Fix**:
  - Stopped appending `(Current Pos)` / `(X, Y)` coordinates when saving `Send Key` actions, storing them cleanly as `Send Key [Key]`
  - Updated `MacroDispatcher` and `LanguageManager` to prioritize `[Key]` bracket extraction so configured keys fire reliably when conditions match
- **Mouse Hold Slot Duration & Zero-Wait Continuous Restart**:
  - Implemented proper press-and-hold execution across `Left/Right Hold`, `S+Hold`, and `[Ind] Hold` slots for the full configured `Delay` duration with guaranteed `finally` key/button release
  - Skipped redundant outer delay sleep after hold actions so a `0` Wait value immediately starts the next hold cycle
- **Independent Slots (`7–12`) Isolated from Main Macro (`F5`/`F6`)**:
  - Separated `IsMainMacroRunningFunc` from `IsAnyExecutionActiveFunc` so `F5` can start the main macro even while independent slots are running
  - Prevented normal `Start()`/`Stop()` calls from cancelling active independent slots, and ensured independent slots trigger immediately on startup without requiring the main macro to run first
- **Target Program Active-Window Guard During Execution**:
  - Added active-window checks across `MacroDispatcher`, independent slots, color conditions, and the Macro Panel engine so macros pause input automatically whenever focus leaves the selected target program
- **SSOT, Atomic I/O & Delegation Hardening**:
  - Updated `SwitchPreset` to bypass `HasRunTag` via direct `SheriffOffice.SaveConfigFileWithBackup` routing (`Direct Sheriff Routing`) and preserved the root `"profile"` key in the master container
  - Added `.bak` integrity verification and reverse recovery (`Symmetric Recovery`) to `SheriffOffice.LoadConfigFile`, and centralized `ProfileConfigManager` writes through `SheriffOffice.SaveJsonFileAtomic`
  - Exposed `RetryFileOperation<T>` as `public static` and wired live `DevelopmentDivision` and `SpecialResponseDivision` instances into `TotalManager`

## FlasHelper v1.0.2a

`v1.0.2a` enhances **running-macro visibility across the Macro Panel and Mini Mode** alongside **theme contrast, scaling, and usability improvements**.

### 🔄 What's New

- **Running Macro Highlight in Macro Panel**:
  - Highlights currently running macro items in the Macro Panel using the active theme's accent brushes (`AccentBgBrush` / `AccentFgBrush`), remaining clearly visible regardless of item selection or live theme switching
  - Automatically scrolls (`ScrollIntoView`) to a macro item when it starts via hotkey or automated trigger
- **Mini Mode Running Macro Indicator & Layout Fixes**:
  - Displays the currently running Macro Panel item name(s) (`▶ Name`) in a theme-accented badge below the `CPS / KPS` readout in Mini Mode
  - Wrapped `MiniCanvas` in a `Viewbox` so Mini Mode scales proportionally with `FontScale`
  - Fixed the `1px` overlap between `MiniStatusBorder` and slot indicators, added `CharacterEllipsis` trimming to `BtnMiniStatus`, and updated `[Ctrl+1]`, `[Ctrl+2]`, `CPS`, and `KPS` labels to use theme-adaptive `WindowFgBrush`
- **Theme Editor Manager & Dynamic Theme Discovery**:
  - Automatically discovers any `.xaml` theme files placed in `Config\Themes\` and populates the theme selector (`CbTheme`) dynamically, just like language packs
  - Right-clicking the theme selector or any theme item in its dropdown opens the **Theme Editor Manager (`ThemeEditorWindow`)** preloaded with that theme, featuring a color picker, HEX input, alpha slider, Save As New, Restore Default, and custom theme deletion
- **Macro Panel Usability & Button Contrast Improvements**:
  - Double-clicking a macro item in `Macro Ready` mode now toggles execution (start/stop) directly
  - Added a right-click context menu on the macro list (`Run/Stop`, `Edit`, `Copy`, `Delete`, `Move Up/Down`)
  - Added an `IsEnabled="False"` opacity trigger (`0.4`) to the global `Button` template so disabled controls are visually distinct across modes
  - Updated `BtnHueSetting` foreground to `AccentFgBrush` for proper contrast on dark themes

## FlasHelper v1.0.2

A general-purpose Windows automation utility designed to improve productivity for repetitive tasks.

`v1.0.2` migrates the runtime to **.NET 10.0 (LTS)** with strengthened hook and input stability, and introduces **web & file launch/close actions (`OPEN_URL`/`CLOSE_URL`, `OPEN_FILE`/`CLOSE_FILE`)**, **unified image & color search with center-coordinate mouse integration**, **instant condition match testing**, **custom speed multipliers (0.1x–100x)**, and **UI/localization consistency improvements**.

### 🔄 What's New

- **Runtime Upgrade**: Migrated from end-of-support .NET 8.0 to **.NET 10.0 (LTS, x86)** for ongoing security updates and long-term support
- **Hook & Input Stability**:
  - Eliminated synchronous UI dispatcher waits inside low-level capture hook callbacks (`WH_KEYBOARD_LL`) to prevent input stalls and OS hook drops
  - Fixed capture timer cleanup, optimized GDI pixel reads, and migrated input simulation to the modern `SendInput` API
- **Open / Close URL Actions (`OPEN_URL` / `CLOSE_URL`)**:
  - Supports both default browser tabs and **Edge / Chrome / Whale isolated app window (`--app`) mode** with PID tracking so `CLOSE_URL` closes only macro-opened windows without affecting existing browser tabs
  - Enforces `http://` and `https://` scheme validation and configurable post-open delay (`WaitAfterOpenMs`)
- **Open / Close File & PowerShell (`.ps1`) Support (`OPEN_FILE` / `CLOSE_FILE`)**:
  - Launches executables (`.exe`, `.bat`, `.cmd`, `.msi`, `.ps1`) and documents with optional arguments, working directory, and post-open wait, plus PID-tracked safe termination via `CLOSE_FILE`
  - Displays an in-dialog security notice when selecting `.ps1` scripts (no interruption during playback)
  - Combined Open/Close URL and Open/Close File into two clean radio-branched dialogs to prevent button clipping
- **Unified Image & Color Search with Center Coordinate Sync (`IMAGE_SEARCH` / `COLOR_SEARCH`)**:
  - Integrated search mode directly into the existing Image & Color Condition dialogs with region scan, instant cursor move, and found/not-found branching
  - Updated existing image/color wait & branch actions to sync `LastFoundCenter`, and added a **`Use last found image/color center (40000, 40000)`** option in the Mouse Action dialog
- **Instant Condition Match Test**:
  - Added a **Test (`🔍 Test`)** button and localized tooltips next to the condition check button in the Color & Image Condition Settings window to verify real-time screen matching
- **Custom Speed Multiplier & UI/Localization Consistency**:
  - Replaced `Instant` with `Custom...` (0.1x–100x, max 5 items) in both Macro Panel and Timeline Editor, applied directly to simulation and playback
  - Unified widths of Macro Add/Edit and Macro Record windows to match the Macro + Main Panel width
  - Localized all 19 dialogs' hardcoded `OK`/`Cancel` buttons (`Ui_Confirm`/`Ui_Cancel`) across all 12 languages
  - Fixed live language switching for all 12 default profile names (`IsDefaultProfileName`), Mini Mode toggle button, and Standby status text (`BtnLeftStatus`)
- **GitHub Releases `.zip` Self-Updater & Notification Control**:
  - Automatically checks GitHub Releases (`flashelper-official/FlasHelper`) on startup and notifies once per version until manually re-checked via the **Check for Updates** button in the Advanced Settings popup
  - Downloads the release `.zip` and generates a temporary `.bat` script in `%TEMP%` to wait for process exit, extract via `tar` (with PowerShell fallback) while preserving the `Config` folder, clean up temp files, and relaunch
  - Automatically opens the GitHub Releases page in the browser if the installation folder lacks write permissions

### 🚀 Requirements & How to Run

- **Required Runtime:** Windows 10 / 11 (32-bit & 64-bit) · [.NET Desktop Runtime 10.0 (x86)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later required
- **How to Run:** Extract all files from `FlasHelperV102b.zip` into a folder and run **`FlasHelper.exe`**.
  *(Note: Do not move `.exe` alone; keep the bundled `.dll`, `.json` files, and `Config` folder in the same directory.)*
