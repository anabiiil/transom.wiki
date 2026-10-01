# Transom

Transom is a disk cleaner for **macOS and Windows**. It finds caches, logs,
developer files, stale project dependencies and other large files, then lets
you review what to clean. Scanning is read-only.

The current release is **[0.2.2](https://github.com/anabiiil/transom/releases/tag/v0.2.2)**.
It includes protection for VS Code applications, updater staging, settings,
extensions and unsaved-file backups, including recognized custom user-data
folders. Upgrade before running another cleanup with an older version.

## Start here

| Guide | What it covers |
| --- | --- |
| [Installation and updates](Installation) | macOS, Homebrew, Windows Setup and portable downloads |
| [Using Transom](Usage) | Scanning, reviewing items, cleaning and CLI examples |
| [Safety and recovery](Safety-and-Recovery) | Application protection, Trash, Recycle Bin and restoring files |
| [Troubleshooting](Troubleshooting) | Homebrew trust, Command Line Tools, old app versions and WebView2 |

## What you can scan

- **System Junk:** known app caches, logs, user temporary files and Trash or Recycle Bin.
- **Developer:** package-manager caches, build caches and Docker cleanup. macOS
  includes Xcode and Homebrew; Windows includes Visual Studio and NuGet.
- **Projects:** stale `node_modules`, `vendor`, `.venv` and `target` directories
  inside your configured project folders.
- **Files:** large files, old downloads, duplicates and conservatively identified
  data left by uninstalled applications.

The native app uses the same control panel on both platforms. macOS uses
AppKit and WKWebView; Windows uses WebView2. Go and Node are only needed for
development, not for running release downloads.

[Source code](https://github.com/anabiiil/transom) ·
[Release history](https://github.com/anabiiil/transom/blob/main/CHANGELOG.md) ·
[Report an issue](https://github.com/anabiiil/transom/issues)
