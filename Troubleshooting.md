# Troubleshooting

## Homebrew says Command Line Tools are too outdated

The previous Transom formula could trigger Homebrew's source-build toolchain
checks. Current releases use a **prebuilt cask**, so installing Transom does
not require updating Command Line Tools.

If the old formula is installed, migrate it once:

```bash
brew uninstall --formula transom
curl -fsSL https://raw.githubusercontent.com/anabiiil/transom/main/install.sh | sh -s -- --homebrew
transom version
transom ui
```

If the formula installation failed and nothing was installed, skip the
uninstall command. The [direct installer](Installation#direct-installer)
is also available without Homebrew. Building the native macOS app from source
still requires a working Command Line Tools installation.

## Homebrew asks you to trust the tap or cask

The `--homebrew` installer handles the trust step on versions that support
`brew trust`. To install manually:

```bash
brew tap anabiiil/tap
brew update
if brew help trust >/dev/null 2>&1; then
  brew trust --cask anabiiil/tap/transom
fi
brew install --cask anabiiil/tap/transom
transom ui
```

This trusts the Transom cask specifically. Older Homebrew versions without
a `trust` command skip that step.

## I updated the CLI, but the Mac app still looks old

Close the running Transom app, then check which CLI you are using:

```bash
type -a transom
transom version
```

A standalone copy in `~/.transom/bin` and a Homebrew copy may both exist.
Update the copy you use. After a direct-installer update, run
`"$HOME/.transom/bin/transom" ui`; after a cask update, run `transom ui`.
The released CLI contains the matching app bundle, and `ui` updates the
installed app when its version differs. Opening an old app directly does
not update it from a newer CLI.

## macOS blocks the first launch

The release is ad-hoc signed and is not notarized. For the app ZIP, use
**right-click → Open** after placing the app in Applications. If macOS
still blocks it, allow the verified download in **System Settings →
Privacy & Security**. The installer clears quarantine on its downloaded CLI.

## Windows reports a missing WebView2 Runtime

Install [Microsoft Edge WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/),
then reopen Transom. Choose the Transom x64 download for Intel/AMD PCs and
the ARM64 download for Windows on ARM. Go, Node and .NET are not runtime
requirements for the packaged app.

## Some folders are missing from the scan or refuse cleanup

Transom deliberately preserves recognized applications, editor state and
folders containing them. It also preserves folders that cannot be fully
inspected. Windows rejects junctions and other reparse points, and macOS
application leftovers require a complete ownership check.

Check the category, configured project roots and reported failure, then
scan again. A `safe` classification does not bypass cleanup protection.
Avoid changing an item's category or permissions just to force its removal.

## The reported cleanup did not increase free disk space

Files moved to Trash or Recycle Bin still occupy disk space until that bin
is emptied. Scan sizes and cleanup totals are estimates. Emptying the bin is
permanent; review its contents and restore anything needed first.

For unexpected behavior, [open an issue](https://github.com/anabiiil/transom/issues)
with your Transom version, operating system, cleanup category, affected path
and error message. Do not include personal files or credentials.
