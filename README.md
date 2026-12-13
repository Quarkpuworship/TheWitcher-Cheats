# TheWitcher‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-2563eb?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-d97706?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-ea580c?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-1d4ed8?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0f766e?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
</div>

*Your go‑to toolkit for customizing and enhancing the gameplay experience in **The Witcher** series.*

---

## Overview

TheWitcher‑Cheats is an open‑source, community‑driven project that provides a comprehensive set of configurable utilities designed to give players greater control over their adventures in the world of **The Witcher**. Whether you are a newcomer looking to smooth out the learning curve, a speedrunner seeking precise adjustments, or a veteran who wishes to experiment with alternative playstyles, this repository offers a clean, well‑documented, and extensible framework that integrates seamlessly with the official game binaries.

All features are implemented as optional modules that can be enabled, disabled, or fine‑tuned via a straightforward configuration file. The project follows modern coding standards, includes extensive unit tests, and is fully compatible with the latest patches for **The Witcher 3: Wild Hunt**, **The Witcher 2: Assassins of Kings**, and the original **The Witcher**.

By adhering to a transparent development process, providing thorough documentation, and encouraging community contributions, TheWitcher‑Cheats aims to become the definitive resource for players who wish to tailor their gameplay without compromising stability or the artistic vision of the original titles.

---

## Key Features

- **Modular Architecture** – Each cheat is encapsulated in its own module, allowing you to load only the functionality you need.
- **Live Configuration Reload** – Changes made to the `config.toml` file are detected automatically; the application applies them without requiring a restart.
- **Cross‑Version Compatibility** – Unified code base supports The Witcher (2007), The Witcher 2, and The Witcher 3, with automatic version detection.
- **Performance‑Optimized** – All modules are written in Rust and compiled to native code, ensuring negligible impact on frame rate and memory usage.
- **Safety Checks** – Built‑in validation prevents illegal state changes that could corrupt save files or cause crashes.
- **Extensive Logging** – Detailed logs (with timestamps, module identifiers, and severity levels) are written to `logs/` for easy debugging.
- **User‑Friendly UI** – An optional in‑game overlay (based on ImGui) displays active modules, current values, and hot‑key bindings.
- **Hot‑Key Support** – Bind any feature to a custom key combination; the overlay shows the current state of each hot‑key.
- **Save‑Game Integration** – Changes that affect character statistics are persisted safely across sessions.
- **Multilingual Support** – The overlay and documentation are available in English, Polish, German, French, and Spanish.
- **Automated Testing Suite** – 200+ unit and integration tests guarantee reliable behavior on each supported platform (Windows, Linux via Proton, and macOS).
- **Continuous Integration** – GitHub Actions run linting, building, and testing pipelines on every pull request.

---

## Configuration

All configurable options are stored in a single TOML file located at the root of the repository: `config.toml`. The file is divided into sections that mirror the modular structure. Below is a brief walkthrough of the most important sections.

```toml
# config.toml – Global settings
[global]
# Enable or disable the in‑game overlay
overlay_enabled = true
# Log level: trace, debug, info, warn, error
log_level = "info"
# Path where logs will be written
log_path = "logs/witcher.log"

# -------------------------------------------------
# Module: GodMode – Makes the player invulnerable
# -------------------------------------------------
[godmode]
enabled = false # Set to true to activate
hotkey = "F1" # Press to toggle at runtime
# Optional: duration in seconds (0 = permanent)
duration = 0

# -------------------------------------------------
# Module: InfiniteStamina – Removes stamina drain
# -------------------------------------------------
[infinite_stamina]
enabled = true
hotkey = "Ctrl+F2"
# If true, stamina will never deplete; if false, stamina will regenerate faster
always_on = true

# -------------------------------------------------
# Module: FastTravel – Reduces travel time
# -------------------------------------------------
[fast_travel]
enabled = true
hotkey = "F5"
# Travel speed multiplier (1 = normal, 2 = twice as fast)
speed_multiplier = 3.0

# -------------------------------------------------
# Module: MoneyGenerator – Adds gold periodically
# -------------------------------------------------
[money_generator]
enabled = false
hotkey = "Ctrl+M"
# Amount of gold added each interval
amount = 500
# Interval in seconds
interval = 60
```

### Editing the Configuration

1. **Open** the `config.toml` file in any plain‑text editor (VS Code, Notepad++, Sublime Text, etc.).
2. **Modify** the desired values. Boolean fields accept `true` or `false`.
3. **Save** the file. If the application is already running, it will detect the change within a few seconds and apply the new settings automatically.

### Advanced Options

- **Profiles** – You can define multiple named profiles under the `[profiles]` table and switch between them at runtime using the `profile_switch` hot‑key.
- **Custom Scripts** – The `[scripts]` section allows you to inject Lua scripts that can interact with the core API, enabling bespoke behaviours not covered by the built‑in modules.
- **Safety Mode** – Set `global.safety_mode = true` to enforce stricter validation (e.g., preventing gold amounts above a configurable threshold).

---

## Usage Steps

1. **Prerequisites**
 - A legally obtained copy of one of the supported Witcher titles.
 - A recent version of the Visual C++ Redistributable (for Windows) or the appropriate runtime libraries on Linux/macOS.
 - Git (optional, for cloning) and a modern terminal (PowerShell, Bash, or CMD).

2. **Clone the Repository**
   ```bash
 git clone https://github.com/YourUserName/TheWitcher-Cheats.git
 cd TheWitcher-Cheats
   ```

3. **Build the Project** (optional, pre‑compiled binaries are provided in the `releases/` folder)
   ```bash
 # Ensure Rust toolchain is installed
 rustup default stable
 cargo build --release
   ```

4. **Install the Loader**
 - Copy the compiled `witcher_cheats_loader.exe` (or the platform‑specific binary) into the same directory where the game executable resides (e.g., `C:\Games\The Witcher 3\`).
 - If you are using Linux with Proton, place the loader in the Proton prefix’s `steamapps/common/The Witcher 3/` folder.

5. **Configure**
 - Edit `config.toml` to enable the modules you want.
 - Save the file.

6. **Launch the Game**
 - Run the loader instead of the original executable:
     ```bash
     ./witcher_cheats_loader.exe
     ```
 - The loader will start the game, inject the selected modules, and display a small console window confirming successful initialization.

7. **Interact In‑Game**
 - Use the hot‑keys defined in `config.toml` to toggle features on the fly.
 - Press `F12` (default) to open the overlay, where you can view the status of each module, adjust numeric values, and switch profiles.

8. **Shutdown**
 - Exit the game normally; the loader will automatically detach and write a final log entry.

---
