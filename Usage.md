# Using Transom

## Native app

On macOS, run `transom ui` or open the installed `Transom.app`. On Windows,
open the Start Menu shortcut or `Transom.exe` from the portable folder.

1. Open **Settings** and choose your project folders if you want stale
   dependency scanning. The default stale threshold is 60 days; the default
   large-file threshold is 500 MB.
2. Start a scan in the group you want to inspect. Scanning only reads files.
3. Review each item's path, size and risk. **Reveal** opens Finder or File
   Explorer at that item. Only `safe` items are selected automatically.
4. Review the cleanup estimate and selected items, then confirm **Clean**.
   Ordinary file cleanup moves items to Trash or Recycle Bin by default.
5. Check **History** for the cleanup summary. Inspect any failed items;
   Transom preserves protected or unverifiable paths.

| Risk | Meaning |
| --- | --- |
| `safe` | Regenerable caches, logs or build products |
| `review` | Stale dependencies, old downloads or application leftovers; review first |
| `caution` | Personal files such as large files and duplicates |

Trash/Recycle Bin emptying and cleanup commands have different recovery
behavior. Read [Safety and recovery](Safety-and-Recovery) before using them.
Moving files to the bin does not immediately release their disk space.

## CLI on macOS

```bash
transom version
transom scan
transom scan --category user-caches,user-logs --verbose
transom clean --category user-caches,user-logs --safe-only --dry-run
transom clean --category user-caches,user-logs --safe-only
```

`clean` performs a fresh scan, shows its plan and asks for confirmation.
`--dry-run` previews the operation without changing files. `--safe-only`
limits the selection to items classified as safe; it does not disable
application or editor-data protection.

For project dependencies or user files, choose the category explicitly:

```bash
transom scan --category stale-deps --root "$HOME/Projects" --stale-days 90
transom scan --category large-files --large-min-mb 1000
transom clean --category duplicates --dry-run
```

`--delete` requests permanent deletion. `--yes` skips the CLI confirmation;
it does not bypass path guards. Use `transom <command> --help` for all flags.

## CLI on Windows

Run the companion CLI from its installation or portable folder:

```powershell
.\transom-cli.exe version
.\transom-cli.exe scan --category user-caches,user-logs
.\transom-cli.exe clean --category user-caches,user-logs --safe-only --dry-run
.\transom-cli.exe ui
```

Project roots accept full Windows paths, UNC shares and `~/Projects` or
`~\Projects`. Windows offers Visual Studio and NuGet categories and omits
Xcode, Homebrew, simulators and Apple Mail.

For a browser window instead of the native app, use `transom ui --browser`
on macOS or `.\transom-cli.exe ui --browser` on Windows.
