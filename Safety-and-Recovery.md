# Safety and recovery

Use **0.2.2 or later** for the application and editor-data protections
described here. Versions 0.2.1 and 0.2.2 fixed cases where an application
or editor data inside a cache or temporary folder could be treated as junk.

## Application and VS Code protection

Transom checks filesystem items while scanning and checks them again just
before cleanup. A folder's name or category is not enough to authorize
deletion. The execution check also protects items listed by an earlier scan.

The checks preserve:

- Recognized macOS `.app` bundles, their contents and folders containing them.
- Recognized portable VS Code/Electron installations and bundled dependencies.
- Installations in `~/Applications` and Windows `%LOCALAPPDATA%\Programs`.
- VS Code updater staging such as `.ShipIt` directories.
- Known VS Code-family settings, extensions, workspace state and unsaved-file
  backups, including `.vscode` directories, macOS `Application Support/Code`,
  Windows `%APPDATA%\Code` and standard portable data folders.
- Custom user-data folders recognized by their `User` settings or workspace
  storage layout, including when they are inside caches or temporary folders.

Known profiles for VS Code Insiders, Code OSS, VSCodium, Cursor and Windsurf
are also protected. On Windows, the known profile's disposable `Cache`,
`Code Cache`, `GPUCache` and `logs` folders can still be cleaned; `User`,
`Backups` and extensions are preserved. A cache containing another recognized
editor profile is preserved too.

User-cache cleanup stays within the platform's allowed cache locations. If a
folder cannot be inspected completely because it is unreadable, the scan is
cancelled or the inspection limit is reached, Transom preserves it.
macOS application-leftover cleanup also preserves entries when installed-app
ownership cannot be verified and rechecks ownership before removal. Windows
leftover detection covers uninstalled Store/MSIX packages and keeps generic
desktop-app data whose ownership cannot be established.

These checks identify known paths and application/storage layouts. Review
personal files and unusual software layouts before selecting them for cleanup.

## Trash, Recycle Bin and permanent operations

Ordinary filesystem cleanup defaults to macOS Trash or Windows Recycle Bin.
Windows preserves original-location restore information. If a file cannot
be recycled, the operation fails instead of silently deleting it permanently.

Choosing **Delete permanently** or CLI `--delete` removes files permanently.
Emptying Trash is also permanent: macOS Trash-category items are deleted
permanently even in ordinary cleanup mode, and Windows Recycle Bin emptying
requires explicit permanent-delete mode.

Command items such as Homebrew cleanup, simulator removal and Docker cleanup
run the indicated tool and cannot move that tool's removed data to the bin.
The panel identifies command items in the cleanup confirmation.

## Recovering an item

On macOS, open **Trash** in Finder and restore the affected item to its
original location. On Windows, open **Recycle Bin**, select the item and
choose **Restore**. Do this before emptying the bin.

If an item was permanently deleted or the bin was emptied, use an available
backup such as Time Machine or File History. Cleanup history records time,
mode, totals and categories, not an inventory of every deleted path.

If the executable is missing, reinstall the editor from its official source
after restoring any recoverable settings and files. Before the next cleanup,
update Transom and run a fresh scan. Report unexpected results with the
version, operating system, category and affected path in
[GitHub Issues](https://github.com/anabiiil/transom/issues); omit private file contents.
