# Satisfactory SaveManager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-2563eb?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-dc2626?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-9333ea?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-16a34a?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
</div>

**Satisfactory SaveManager** is a lightweight, cross‑platform utility designed to simplify the handling of save files for the factory‑building game *Satisfactory*. The tool provides an intuitive graphical interface and a powerful command‑line mode, allowing players to back up, restore, rename, and organize their saves with confidence. By automating routine tasks and offering robust safety checks, SaveManager helps you keep your hard‑earned progress safe from accidental loss, corruption, or unwanted overwrites.

---

## Overview

Factory building in *Satisfactory* can be a time‑consuming and rewarding experience. However, the game's default save system offers limited flexibility: saves are stored in a single folder, versioning is manual, and there is no built‑in mechanism for bulk operations. **Satisfactory SaveManager** fills this gap by providing a dedicated workspace for all save‑related activities. Whether you are a casual player who simply wants an easy way to back up a single save before a big expansion, or a power user who regularly cycles through multiple save slots, this tool adapts to your workflow.

Key design goals include:

* **Safety first** – all operations are performed on copies, never on the original files, unless explicitly confirmed by the user.
* **Cross‑platform compatibility** – the same binary works on Windows, macOS, and Linux, leveraging the .NET 8 runtime.
* **Extensibility** – the command‑line interface (CLI) is script‑friendly, making it suitable for integration into automated backup solutions or modding pipelines.
* **User‑friendly UI** – a clean, modern Windows‑Forms (or Avalonia) based interface provides drag‑and‑drop support, visual previews, and contextual help.

The repository contains the full source code, build scripts, documentation, and a set of unit tests that verify core functionality. Contributions are welcome, and a contribution guide is provided in the `CONTRIBUTING.md` file.

---

## Key Features

- **Automatic Discovery** – Detects the default *Satisfactory* save directory on all supported operating systems, with an optional manual path override.
- **Versioned Backups** – Creates timestamped backup copies for every save operation, enabling easy rollback to any previous state.
- **Bulk Operations** – Select multiple saves at once to copy, move, rename, or delete them in a single action.
- **Profile Management** – Store multiple configuration profiles (e.g., “Daily Backup”, “Pre‑Update Snapshot”) that define source and destination folders, retention policies, and naming conventions.
- **Retention Policy Engine** – Automatically prune old backups based on age, count, or custom rules to keep disk usage under control.
- **Integrity Verification** – Compute and compare SHA‑256 hashes before and after copy operations to guarantee data integrity.
- **Cross‑Platform CLI** – All UI actions are mirrored in a command‑line tool (`sfsavemgr`) that supports JSON‑based configuration files and can be invoked from scripts or scheduled tasks.
- **Localization Ready** – All UI strings are externalized, making it straightforward to add new language packs.
- **Extensive Logging** – Detailed logs (both console and file) capture every step, including timestamps, operation outcomes, and error messages.
- **Undo Stack** – Recent operations can be undone within the same session, providing a safety net for accidental actions.
- **Custom Naming Templates** – Use placeholders such as `{date}`, `{time}`, `{slot}` to generate meaningful backup names automatically.
- **Progressive UI** – Real‑time progress bars and status messages keep you informed during long copy or move operations.
- **Unit‑Tested Core Logic** – Over 150 unit tests cover file handling, naming, retention, and hash verification to ensure reliability across releases.
- **Portable Build** – No installer is required; simply extract the zip archive and run the executable.

---

## Configuration

### 1. Global Settings (`config.yaml`)

The primary configuration file lives alongside the executable and is named `config.yaml`. Below is a sample with explanations for each section.

```yaml
# -------------------------------------------------
# Global SaveManager configuration
# -------------------------------------------------
app:
 # UI language (en, de, fr, zh, etc.)
 language: en
 # Log level: Trace, Debug, Info, Warn, Error, Fatal
 logLevel: Info
 # Maximum size (in MB) for the in‑memory undo buffer
 undoBufferSize: 200

paths:
 # Default location of Satisfactory saves (auto‑detected if empty)
 saveDirectory: ""
 # Default backup destination (can be a network share)
 backupDirectory: "C:/SatisfactoryBackups"

profiles:
 # Example profile for daily backups
 daily:
    source: "{saveDirectory}"
    destination: "{backupDirectory}/Daily"
    retention:
      maxAgeDays: 30
      maxCount: 14
    namingTemplate: "Save_{slot}_{date}_{time}"
    compress: true   # gzip the backup folder
    verifyHash: true

 # Example profile for pre‑update snapshots
 preUpdate:
    source: "{saveDirectory}"
    destination: "{backupDirectory}/PreUpdate"
    retention:
      maxAgeDays: 90
      maxCount: 5
    namingTemplate: "Snapshot_{date}_{time}"
    compress: false
    verifyHash: true
```

**Explanation of key fields**

| Field | Purpose |
|-------|---------|
| `app.language` | Determines the UI language; falls back to English if a translation is missing. |
| `app.logLevel` | Controls verbosity of the log file (`logs/savemanager.log`). |
| `paths.saveDirectory` | Overrides auto‑detection; use absolute paths. |
| `paths.backupDirectory` | Base folder where all profile destinations are created. |
| `profiles.<name>.source` | Source directory for the profile; placeholders are resolved at runtime. |
| `profiles.<name>.destination` | Target directory where backups will be placed. |
| `profiles.<name>.retention` | Defines how many backups to keep and for how long. |
| `profiles.<name>.namingTemplate` | Template for backup folder names; supported placeholders are `{slot}`, `{date}`, `{time}`. |
| `profiles.<name>.compress` | If `true`, the backup folder is compressed into a `.zip` archive after the copy. |
| `profiles.<name>.verifyHash` | Enables SHA‑256 verification after each operation. |

### 2. Environment Variables

For CI/CD or containerized deployments, the following environment variables can override configuration values:

| Variable | Overrides |
|----------|-----------|
| `SF_SAVE_DIR` | `paths.saveDirectory` |
| `SF_BACKUP_DIR` | `paths.backupDirectory` |
| `SF_LOG_LEVEL` | `app.logLevel` |
| `SF_LANGUAGE` | `app.language` |

The application reads these variables at startup, providing a flexible way to adapt to different host environments without editing the YAML file.

### 3. UI Preferences (Stored in `preferences.json`)

The graphical client stores UI state (window size, last used profile, recent files) in a small JSON file. Users can edit it manually if desired, but the UI always writes a fresh version on exit.

```json
{
 "window": { "width": 1024, "height": 768, "maximized": false },
 "lastProfile": "daily",
 "recentBackups": [
    "C:/SatisfactoryBackups/Daily/Save_1_2024-09-15_14-30-00",
    "C:/SatisfactoryBackups/PreUpdate/Snapshot_2024-09-12_09-00-00"
 ]
}
```

---
