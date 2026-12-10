# 🍋 Lim0n4ikzGames Clicker

<p align="right">🇬🇧 <strong>English</strong> · <a href="README.ru.md">🇷🇺 Русский</a></p>

**Lim0n4ikzGames Clicker** is an automatic clicker for Windows with support for keyboard keys, mouse buttons, sequences, key combinations, coordinate-based clicks, and scenario recording.

The application allows you to automate repetitive actions using customizable intervals, hotkeys, and profiles.

---

## ✨ Features

* 🖱️ Automatic mouse button clicking
* ⌨️ Automatic keyboard key pressing
* 🔗 Support for key combinations
* 🔄 Support for action sequences
* ⏱️ Customizable intervals between actions
* 🎲 Randomized intervals between actions
* 🔒 Key hold mode
* ⚡ Instant press mode
* 📍 Repeatable coordinate-click sequences
* 🎬 Record and replay scenarios with keyboard and mouse actions
* 📊 Click counter, current and per-run average CPS; the average stays visible after stopping
* 🎯 Automatically stop after a specified number of clicks
* ⏱️ Run-time limit available in every mode
* 🎮 Start and stop hotkeys
* 💾 Automatic settings saving
* 📋 Custom user profiles
* 🌐 Russian and English language support
* 🌙 Dark interface
* 🖥️ Runs in the background after launch

---

## ⚠️ Antivirus warning

Some antivirus products may display a possible-threat warning because the application controls the keyboard and mouse, is packaged with PyInstaller, and is not digitally signed. Antivirus software may treat these characteristics as suspicious during automated analysis. To stay safe, download the installer only from the project's [official GitHub repository](https://github.com/lim0n4ikz/Lim0n4ikzGamesClicker).

---

## 🖥️ Screenshot

<p align="center">
  <img src="screenshots/main.en.png" alt="Lim0n4ikzGames Clicker" width="700">
</p>

---

## 🎮 Operation Modes

The application supports six operation modes. Any mode can be set to stop after a chosen number of minutes. Scenario mode also supports a limit on complete runs; if multiple limits are enabled, the first one reached stops the clicker.

### 1. 🔒 Hold Key

The selected key is held down for a specified amount of time.

You can configure:

* the key;
* hold duration;
* interval between actions;
* randomized interval.

---

### 2. 🔄 Sequential Press

Allows you to record a sequence of keyboard keys or mouse buttons.

For example:

```text
1 → 2 → 3 → LMB → SPACE
```

After recording, the application will repeat the specified sequence.

Actions are separated using:

```text
,
```

---

### 3. ⚡ Instant Press

Presses a keyboard key or mouse button once without holding it.

For example:

```text
SPACE
```

or:

```text
LMB
```

You can configure the minimum and maximum interval between presses.

---

### 4. 🔗 Instant Combination

Allows multiple keys to be pressed simultaneously.

For example:

```text
CTRL + C
```

or:

```text
SHIFT + SPACE
```

Keys in a combination are separated using:

```text
+
```

---

### 5. 📍 Coordinate Clicks

Records an ordered sequence of clicks and swipes on a selected monitor. Click the overlay to add a click point, or press `F8` to capture the current cursor position. To record a swipe, hold `Shift` and drag; choose which mouse button will be held during playback in the recorder. `Backspace` removes the last action both while recording and in the editor afterward; `Esc` finishes recording. Clicks and swipes are replayed in recording order and saved with the profile. With smooth movement enabled, the cursor moves to each next action before performing it and stays at the end of a swipe until the next action. Smooth movement can use a fixed or randomized duration; when it is enabled, no separate interval between clicks is used. Without smooth movement, a fixed or randomized interval between actions can be set. The interval between complete cycles is configured separately.

---

### 6. 🎬 Recorded Scenario

Choose **Recorded Scenario** in the main window and use **Record scenario** or **Edit scenario** directly in that mode. Recording is also available in the profile editor when you want to keep a scenario with a profile. Press the Start hotkey (default `F6`) to begin capturing, then the Stop hotkey (`F7`) to finish. The recording includes key presses and releases, mouse clicks and holds, cursor movement and drags, wheel scrolling, and the original delays between actions. A standalone scenario is saved in `scenario.json`; profile scenarios stay with their profiles. After each run, the scenario repeats using a fixed or random interval. Scenario mode also supports a limit on complete runs; the general time limit is available in every mode.

Click **Edit scenario** to open the editor. Select an action to change its type, key or button, coordinates, and delay; add, delete, or reorder actions. The scenario-mode tutorial is available through **Show tutorial** in Settings.

> **Important:** Recording captures input across all applications, including typed text. Do not record passwords or sensitive information.

---

## ⌨️ Hotkeys

The default hotkeys are:

| Action   | Key  |
| -------- | ---- |
| ▶️ Start | `F6` |
| ⏹️ Stop  | `F7` |

Hotkeys can be changed in the application settings.

Global hotkeys can also be disabled if needed.

---

## 🖱️ Supported Mouse Buttons

The application supports:

* `LMB` — Left Mouse Button
* `RMB` — Right Mouse Button
* `MMB` — Middle Mouse Button
* `X1`
* `X2`

Keyboard keys can also be used.

---

## ⏱️ Intervals

For automatic actions, you can configure:

* minimum interval;
* maximum interval;
* hold duration;
* delay between actions.

### 🎲 Randomized Interval

When randomized intervals are enabled, the application chooses a delay between the specified minimum and maximum values.

For example:

```text
Minimum: 0.5 sec
Maximum: 1.0 sec
```

Each subsequent action may be performed after a different delay within the specified range.

---

## 📋 Profiles

The application includes a profile system.

A profile allows you to save a separate clicker configuration and quickly switch between different sets of settings.

Profiles are grouped by game. Click a group heading to expand or collapse it; each game's emoji is part of its heading and stays visible when collapsed. **Manage profiles** in Settings opens a tree with profiles nested under their games. Select a game to add, rename, reorder, change its emoji, or delete it; when deleting a game with profiles, choose whether to move them to **No game** or delete them too. Select profiles with their checkboxes to delete them. The **No game** group stays first. If several games are expanded, adding a profile asks which game to use. In the profile editor, you can choose a game, rename the profile, and select an emoji. The pencil menu lets you copy a profile, move it to another game, or change its order within the group. Search matches profile names and games.

The application is distributed without initial profiles. The list starts empty until users add their own profiles. Existing saved profiles are preserved when updating the application.

---

## 💾 Settings Persistence

Application settings and profiles are saved automatically. The selected clicker mode and expanded game groups are restored when the application is reopened.

In the installed Windows version, they are stored in:

```text
%LOCALAPPDATA%\Lim0n4ikzGamesClicker\
```

Main files:

```text
settings.json
profiles.json
scenario.json
```

`settings.json` contains application settings.

`profiles.json` contains saved profiles.

`scenario.json` stores the standalone scenario created in the main mode.

Settings and profiles are automatically saved when the application is closed.

## 🌐 Website Profile Library

The homepage links to a separate profile catalog at `profiles.html`, where you can search by game, profile name, or mode, select the profiles you want, and download them or the complete game pack. Users can [submit a profile for review](https://forms.gle/d7TzPZy7ig7Bsyde6); approved submissions will be added to the public library. Submissions must be exported directly from Lim0n4ikzGames Clicker; manually created or edited files are not accepted.

---

## 🌐 Interface Language

The application supports:

* 🇷🇺 Russian
* 🇬🇧 English

The language can be changed directly in the application settings.

---

# 📦 Installation

For normal installation, **you do not need Python or any manual dependency installation**.

Use the provided installer:

```text
Lim0n4ikzGamesClickerSetup.exe
```

### Installation

1. Run:

```text
Lim0n4ikzGamesClickerSetup.exe
```

2. Follow the installer instructions.
3. Wait for the installation to complete.
4. Launch **Lim0n4ikzGames Clicker** using the created shortcut.

After installation, the application is ready to use.

---

## 🔄 Update checks

On startup, the application checks [`versions.json`](https://github.com/lim0n4ikz/Lim0n4ikzGamesClicker/blob/main/versions.json) in the GitHub default branch. If a newer version is available, it displays the changes for every release after the installed version and offers to open the installer download page.

To publish an update:

1. Set the same release number in `APP_VERSION` in `main.py`, `MyAppVersion` in `Lim0n4ikzGamesClicker.iss`, `latest_version`, and the new release's `version` field in `versions.json`.
2. Set the installer URL in `versions.json`.
3. Add a `releases` entry with `changes.ru`, `changes.en`, `telegram_post.features`, and `telegram_post.fixes`. Put every Russian change in exactly one Telegram category. Keep previous release entries so users on older versions can see the full changelog.
4. Publish the installer on GitHub Releases at the URL specified by `download_url`.

---

## 📋 Importing and exporting profiles

Click the magnifying-glass icon next to the profile list heading and search by profile name or game. Open Settings using the gear button and choose **Export profiles** or **Import profiles**. Export all profiles, selected game groups, or individual profiles, then save the JSON file. The suggested export filename automatically includes the date and time in `DDMMYYHHMM` format without separators, for example `3110260040`. When importing an older file without game groups, assign all profiles to one game or choose a game for each profile. For files with game groups, map each imported game to an existing group or enter a new group name. Imported profiles whose names already exist are added with a unique marker, such as **(import 2)**, instead of being skipped. Import files must use the application's JSON profile format and be no larger than 5 MB.

---

## 🎨 Application settings

The application can offer an interactive tutorial on first launch, when new clicker modes are added, or after a release marked for training. Choose **Later** or close the offer with the window's X to see it again next time. **Don't show again** dismisses ordinary mode-tutorial offers, but a future release explicitly marked for training can still show its offer. In Settings, **Show tutorial** opens the mode tutorials and **Settings tutorial** explains the app's settings. Tutorials highlight relevant controls without running any actions.

Settings also let you choose the dark, turquoise, purple, green, orange, gray, blue, red, or pink theme. The run-time limit is configured in the main window's parameters and applies to every mode. Settings include a manual update check, a **Public profile library** link, a “Report a bug (Bug-report)” button that opens the [feedback form](https://forms.gle/MZvS2rtF4Sae8eAV6), profile import and export, and emergency stop key assignment. The emergency key is always active, even when regular hotkeys are disabled; use a dedicated key such as Pause/Break or F12, not the start key or one frequently used in a game. The selected theme, language, and emergency key are saved between launches. Developer information and Discord are shown at the bottom.

---

# 🛠️ Building from Source

If you want to build the application yourself, you can use PyInstaller.

## 🧪 Safe test launch

Run `run_test.bat` from the project folder. It uses the current source code and stores test settings, profiles, and standalone scenarios separately in `%LOCALAPPDATA%\Lim0n4ikzGamesClicker-Test`. On first launch, the test copy reads the project's existing settings and profiles, but subsequent changes are saved only to the test folder. The original `settings.json`, `profiles.json`, and `scenario.json` are not modified.

This tests the source application, not the installer. To safely test an installer, use a separate Windows account.

## Requirements

The following are required:

* Windows
* Python
* PySide6
* pynput
* PyInstaller

Install the dependencies using:

```cmd
pip install PySide6 pynput pyinstaller
```

---

## 🔨 Build Methods

### Method 1 — Using the BAT File

The easiest way to build the application is to run:

```cmd
build_Lim0n4ikzGamesClicker.bat
```

The BAT file automatically executes the required build commands.

---

### Method 2 — Manually Using PyInstaller

For a manual build, use:

```text
Lim0n4ikzGamesClicker.spec
```

Run:

```cmd
pyinstaller Lim0n4ikzGamesClicker.spec
```

After a successful build, the generated files will appear in:

```text
dist\
```

---

## 🎨 Application Icon

The application uses the following icon:

```text
lim0n4ikzgames.ico
```

When building the application manually, make sure the icon file is present in the project and included in the build configuration.

---

# 📁 Project Structure

Example project structure:

```text
Lim0n4ikzGamesClicker/
│
├── lim0n4ikzgames.ico
├── Lim0n4ikzGamesClicker.spec
├── build_Lim0n4ikzGamesClicker.bat
├── Lim0n4ikzGamesClickerSetup.exe
│
├── settings.json
├── profiles.json
├── scenario.json
│
└── source files
```

---

# ⚙️ Default Settings

| Setting                | Value     |
| ---------------------- | --------- |
| ▶️ Start Hotkey        | `F6`      |
| ⏹️ Stop Hotkey         | `F7`      |
| ⌨️ Click Key           | `SPACE`   |
| Minimum Interval       | `0.5 sec` |
| Maximum Interval       | `1.0 sec` |
| Hold Duration          | `1.0 sec` |
| Delay Between Actions  | `0.2 sec` |
| 🎲 Randomized Interval | Enabled   |
| 🌐 Language            | Russian   |
| ⌨️ Hotkeys             | Enabled   |

---

# ⛔ Stopping the Clicker

Automatic actions can be stopped using the following hotkey:

```text
F7
```

If different hotkeys are configured, they can be changed in the application settings.

`Esc` can also be used to cancel certain input operations, such as sequence recording or key capture.

---

# 🔐 Disclaimer

The application is intended for automating repetitive actions.

The use of automation in games and other applications may be restricted by their rules or terms of service. The user is responsible for how the software is used.

---

# 🧰 Technologies

The project uses:

* **Python**
* **PySide6** — graphical user interface
* **pynput** — keyboard and mouse control
* **PyInstaller** — executable application building

---

# 🐛 Bugs & Suggestions

If you find a bug or have a suggestion for an improvement, please create an **Issue** in the project repository.

When reporting a bug, please include:

* application version;
* Windows version;
* selected operation mode;
* keys or mouse buttons being used;
* steps required to reproduce the issue;
* error message, if one appears.

---

# ⭐ Support the Project

If you find the project useful, consider giving the repository a ⭐ **Star**.

It helps the project grow and shows that the application is useful to the community.

---

## 📄 License

No license is specified in the source code. If you choose a license for the project, add it here.

---

### 🍋 Lim0n4ikzGames Clicker

**Automation. Simplicity. Convenience.**
