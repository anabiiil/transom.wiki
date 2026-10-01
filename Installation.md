# Installation and updates

Current release: **[0.2.2](https://github.com/anabiiil/transom/releases/tag/v0.2.2)**.
Close Transom before updating, then open the new version before cleaning.

## macOS

Release downloads support **macOS 12 Monterey or later**, on Apple Silicon
and Intel. Installing a release does not require Go, Xcode or updated Command
Line Tools.

### Direct installer

```bash
curl -fsSL https://raw.githubusercontent.com/anabiiil/transom/main/install.sh | sh
"$HOME/.transom/bin/transom" version
"$HOME/.transom/bin/transom" ui
```

The installer downloads the matching prebuilt CLI to `~/.transom/bin`.
Running it again updates that copy. The full path above ensures you open
that copy even if another `transom` is on your PATH.

`ui` installs or updates the embedded `Transom.app` in `/Applications`,
falling back to `~/Applications` if needed, and opens it. To use the shorter
`transom` command, add `~/.transom/bin` to your PATH as the installer describes.

### Homebrew

Transom is distributed as a **prebuilt cask**. The installer sets up the tap
and, on Homebrew versions that require it, trusts only the Transom cask:

```bash
curl -fsSL https://raw.githubusercontent.com/anabiiil/transom/main/install.sh | sh -s -- --homebrew
transom version
transom ui
```

If you installed the old formula, remove that CLI package first, then run
the cask installer above:

```bash
brew uninstall --formula transom
```

To update an existing cask installation:

```bash
brew update
brew upgrade --cask anabiiil/tap/transom
transom version
transom ui
```

For manual tap and trust commands, see [Troubleshooting](Troubleshooting).

### App download

Download [Transom-v0.2.2-macos.zip](https://github.com/anabiiil/transom/releases/download/v0.2.2/Transom-v0.2.2-macos.zip),
extract it and put `Transom.app` in `/Applications`, replacing the old copy
when updating. The app contains a universal CLI for both Mac architectures.

The macOS release is ad-hoc signed and is not notarized. If macOS blocks
the first launch, use **right-click → Open**, or allow the verified download
in **System Settings → Privacy & Security**.

## Windows

Use **Windows 10 or 11**, with the
[Microsoft Edge WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
Go, Node, Python and .NET are not needed to run the release.

| Your PC | Setup installer | Portable ZIP |
| --- | --- | --- |
| x64 / Intel / AMD | [x64 Setup](https://github.com/anabiiil/transom/releases/download/v0.2.2/Transom-0.2.2-Setup-amd64.exe) | [x64 ZIP](https://github.com/anabiiil/transom/releases/download/v0.2.2/transom_0.2.2_windows_amd64.zip) |
| ARM64 / Windows on ARM | [ARM64 Setup](https://github.com/anabiiil/transom/releases/download/v0.2.2/Transom-0.2.2-Setup-arm64.exe) | [ARM64 ZIP](https://github.com/anabiiil/transom/releases/download/v0.2.2/transom_0.2.2_windows_arm64.zip) |

**Setup:** run the matching EXE. It installs for your current account into
`%LOCALAPPDATA%\Programs\Transom`, adds a Start Menu shortcut and registers
an uninstall entry. Administrator access is not required. To update, close
Transom and run the new Setup EXE.

**Portable:** extract the ZIP to a folder of your choice and open
`Transom.exe`. To update, close Transom and replace the program files with
the new ZIP contents.

Both options include `transom-cli.exe`. Settings, cleanup history and the
WebView2 profile are stored in `%LOCALAPPDATA%\Transom`; uninstall preserves
that data. Windows builds are unsigned. If WebView2 is missing, install it
from Microsoft's link above, then open Transom again.

## Build from source

See the [repository build instructions](https://github.com/anabiiil/transom#build-from-source)
and [Windows build guide](https://github.com/anabiiil/transom/blob/main/windows/README.md#build).
Source builds need the Go version in `go.mod`; native macOS app builds also
need Xcode Command Line Tools.
