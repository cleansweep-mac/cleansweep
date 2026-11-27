# CleanSweep

CleanSweep is an opinionated, stripped-down fork of [Pearcleaner](https://github.com/alienator88/Pearcleaner) that emphasizes file safety, created when upstream development was put on hold. The name is a nod to [Quarterdeck](https://en.wikipedia.org/wiki/Quarterdeck_Office_Systems)'s [CleanSweep 95](https://en.wikipedia.org/wiki/Norton_CleanSweep).

## Requirements & Installation

### Requirements
- macOS 15.6 (Sequoia) or later
- Apple Silicon only
- Full Disk Access

### Installation
1. Download the latest release `.dmg` from the Releases page.
2. Drag `CleanSweep.app` into your `/Applications` directory.

---

## How It Works

When uninstalling an application, CleanSweep inspects the following locations:

🔍 `~/Library/` and `/Library/`, searched up to two levels deep

🔍 `~/.config/`

🔍 `~/Applications/` and `/Applications/`

🔍 Subfolders within `/var/folders/.../C` and `/var/folders/.../T`

🔍 Dot-folders in the user's home directory (e.g., `~/.docker`)

🔍 A Spotlight search within the user's Library and application directories ✳️

ℹ️ Matching files are determined by the application's bundle identifier, bundle ID variants, executable name, embedded bundle IDs, and team ID. Additonally, dedicated matching rules exist for specific applications.

ℹ️ For every operation, CleanSweep creates a timestamped folder inside the Trash to hold removed files, alongside an audit log detailing the original path of each item (`CleanSweep-Removal.json`). If this log cannot be created or written, CleanSweep halts the uninstallation.

✳️ When search sensitivity is set to Deep, Spotlight searches all of a user's home folder.

---

## Search Sensitivity

CleanSweep supports three search sensitivity levels. This can be configured in **Settings**.

| Search Level | Description |
|---|---|
| **Strict** *(Default)* | Restricts discovery to exact bundle IDs and direct signature matches. |
| **Enhanced** | Expands matching to include partial app names in application directories. |
| **Deep**  | Executes Spotlight queries across the user's entire home folder. |

---

## Safety Guidelines

⚠️ File operations bypass shell execution entirely. All filesystem actions are performed through native system APIs, preventing arbitrary command injection.

⚠️ Files requiring administrative privileges are moved using `/bin/mv`, invoked directly.

⚠️ User root directories (`~`, `~/Desktop`, `~/Documents`, `~/Downloads`) cannot be deleted as parent containers and only matched items inside them can be removed.

⚠️ Group and iCloud containers potentially shared among multiple apps are unchecked by default in the GUI and omitted entirely by the CLI.

⚠️ CleanSweep will never delete a shared directory unless every item inside belongs strictly to the targeted application.

⚠️ A directory is never removed if it contains any file marked as excluded.

⚠️ System paths such as `/usr/local`, `~/.config`, `~/Library/Preferences/ByHost` and system temporary roots are never removed.

⚠️ Symbolic links and aliases are never traversed.

⚠️ Under *Strict* and *Enhanced* modes, uninstalling an application will not remove shared preferences or caches belonging to sister apps (e.g., Google Chrome vs. Chrome Canary).

⚠️ Under *Strict* mode, internal helper process names are ignored during searches. Under *Enhanced* and *Deep* modes, bundled helper names will not match identically named binaries in `/usr/local`.

⚠️ Under *Strict* and *Enhanced* modes, name-matched files inside another developer's directory are only targeted if that directory is explicitly named after the app or its developer.

⚠️ In the GUI, unverified files returned via Spotlight in *Deep* mode remain unchecked by default.

---

## Command-Line Interface

CleanSweep provides a standalone CLI binary, `sweep`, that enforces the same safety guardrails and matching logic as the graphical interface.

### Commands

| Command | Action |
|---|---|
| `sweep list <path>` | Scans and lists all associated files without removing anything. |
| `sweep info <app>` | Previews the removal candidates, count, and total size using the saved search sensitivity. Does not quit the app or remove anything. |
| `sweep uninstall <path>` | Removes only the primary application bundle. |
| `sweep uninstall-all <path>` | Scans, presents matching files, prompts for confirmation, and removes all leftovers. |

### Optional Parameters
💡 `-y` or `--yes` bypasses confirmation. This is not recommended

💡 `--no-review` removes selected items without the final review or confirmation. Cannot be combined with `--yes`

💡 `--search strict|enhanced|deep` overrides the UI's search level

### CLI Examples

```bash
# Choose an app from the folders configured in Settings
sweep list

# View all matched files
sweep list /Applications/Example.app

# Preview removal using the saved search sensitivity
sweep info /Applications/Example.app

# Preview with Deep search without changing the UI setting
sweep info --search deep /Applications/Example.app

# Choose which app files to remove, then confirm
sweep uninstall-all /Applications/Example.app

# Override the UI setting with Strict search for this removal
sweep uninstall-all --search strict /Applications/Example.app

# Select files, then remove them without a final review or confirmation
sweep uninstall-all --no-review /Applications/Example.app

# Select all candidates and bypass confirmation
sweep uninstall -y /Applications/Example.app
```

---

## Additional Information
ℹ️ Run `sweep list` to choose an app with **Tab / Down Arrow** or **Shift-Tab / Up Arrow**, then **Enter / Space**. Next choose **Application bundle only** or **Application bundle and related files**. For the latter, choose **Strict**, **Enhanced**, or **Deep**, initially set to your saved sensitivity (or `--search` override). These choices do not change Settings. You then get the file checklist and final removal confirmation. **Q / Esc** cancels. Basic terminals offer numbered choices; piping or redirecting the app list prints it without prompting or removing anything.

ℹ️ `list`, `info`, and `uninstall-all` accept `--search strict`, `--search enhanced`, or `--search deep` to override the UI's search level for that command only. Without this option, they use the saved UI setting. The override does not change that setting. For an interactive app list, it sets the initial sensitivity choice; `uninstall` does not accept it because it only removes the bundle.

ℹ️ In a terminal, both uninstall commands show a checklist, initially all selected. Use **Tab / Down Arrow** and **Shift-Tab / Up Arrow** to move, and **Space** to check or uncheck the focused item. **A** selects all; **N** keeps all. Long paths are displayed in full, wrapping onto additional lines. Press **Enter** to review the selected paths and total size, then confirm with `y`; **Q**, **Esc**, or **Control-C** cancels. Selecting a folder includes its contents. Keeping every item removes nothing.

ℹ️ Terminals without screen controls (`TERM=dumb` or unset), or commands with redirected output, use numbered commands instead: `keep 2 4-6`, `delete 3`, `all`, `none`, `list`, `done` to review, and `quit` to cancel.

ℹ️ `--no-review` keeps file selection but skips the final review and confirmation. It works with `uninstall`, `uninstall-all`, and the interactive `list` flow. Pressing **Enter** in the file checklist (or entering `done` in the numbered interface) immediately removes the selected items. Cancelling or keeping every item removes nothing. Terminal input is required for removal; `list` remains read-only when piped or given an app path. `--no-review` cannot be combined with `--yes`.

ℹ️ Passing `-y` or `--yes` selects all candidates and bypasses selection and confirmation. It is required when standard input is not a terminal. This is not recommended.

> [!NOTE]
> `sweep` will not run under `sudo`

> [!TIP]
> If any item fails to remove, `sweep` prints the affected paths, logs the failure reason, and exits with a non-zero exit code. *Previously removed files are not rolled back.*

> [!WARNING]
> `sweep uninstall-all` automatically removes Spotlight-discovered items that the GUI leaves unchecked.

---

## Features Removed

The following features were stripped:

🚫 App Bundling

🚫 App Lipo

🚫 App Translations Pruning

🚫 App Updater

🚫 App URL Scheme

🚫 Custom colors

🚫 Development Environment Manager

🚫 Dock drag-and-drop uninstallation

🚫 File Search

🚫 Finder "Open with" integration

🚫 Homebrew Manager

🚫 In-app Undo

🚫 Language translations and localization

🚫 Orphaned File Search

🚫 Package Manager

🚫 Plugin Manager

🚫 Privileged Helper Tool

🚫 Sentinel Monitor

🚫 Third-party runtime dependencies

🚫 Uninstallation History

---

## Things Of Note

✍🏻 CleanSweep does not use Finder to move files to Trash. Because of this, Finder's "Put Back" is not available.

✍🏻 CleanSweep does not use a privileged helper app. When removing protected files, a password is requested.

✍🏻 Deep sensitivity searches more aggressively and may match unassociated files. Carefully review search results.

---

## License

Apache 2.0 with [Commons Clause](https://commonsclause.com/). You can use, modify, and share this source code, but the license does not permit selling the software or a modified version of it. See [LICENSE](LICENSE) for the full text.

## Credits

- [Pearcleaner](https://github.com/alienator88/Pearcleaner) by [Alin Lupascu](https://github.com/alienator88)
