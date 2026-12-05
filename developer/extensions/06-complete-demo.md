# Complete Extension Example: Field Notes

This chapter no longer breaks functionality into unrelated code fragments. It provides a complete extension that can be copied, loaded, tested, and packaged:

[`field-notes/`](field-notes/README.md)

The example follows the Nota 0.20.0-unstable extension API **v2.5**. Reading it together with the official plugins
[`Nota-plugins`](https://github.com/Nota-MD/Nota-plugins) makes it easier to develop a complete feel for it than just reading the API list.

## 1. What this extension does

Field Notes has four UI entry points and one data file:

- The right panel displays the current document title, word count, character count, line count, and revision number;
- **Capture snapshot** saves lightweight metadata to the plugin's own data directory;
- **Insert summary at cursor** inserts a Markdown summary through an editor transaction;
- The menu item is a second entry point for the same set of commands;
- The settings page controls the history limit, whether to show the path, and the inserted heading.

It deliberately does not request `network.http`, `fs.read`, `fs.write`, or `process.*`. A complete demo does not mean that all capabilities should be requested.

## 2. File structure

```text
field-notes/
├── plugin.toml
├── main.lua
├── inspect.lua
├── lang/
│   └── zh-CN.toml
├── tests/
│   └── inspect_test.lua
└── README.md
```

`main.lua` only handles the host API, lifecycle, and UI assembly. `inspect.lua` is a pure function module that does not depend on `nota` and can be tested in plain Lua.

Multi-file loading only allows relative modules within the current extension directory:

```lua
local inspect = require("inspect")
```

Absolute paths, `..`, symlinks that escape the directory, and `.so` will all be rejected by the host. Submodules should not attempt to `require("main")` in reverse, as that would create a circular dependency.

## 3. Manifest

See [`plugin.toml`](field-notes/plugin.toml) for the complete manifest. Key parts:

```toml
[plugin]
id = "nota.example.field-notes"
version = "1.0.0"
api = "v2.5"
entry = "main.lua"
langs = ["en", "zh-CN"]

capabilities = [
  "document.read",
  "document.write",
  "ui.notify",
  "ui.panel",
  "ui.menu",
  "settings.own",
  "data.own",
]
```

The three version numbers are not the same thing:

| Field | Meaning |
|---|---|
| `version = "1.0.0"` | The version of this extension itself |
| `api = "v2.5"` | The extension API it requires the host to provide |
| `nota.version` | The runtime host application version |

The host accepts minor versions within the same major version that are not higher than its own. An extension requiring `v2.5` will be rejected on a `v2.5` host; an extension written for an older version will not become invalid because the host is upgraded to `v2.5`.

## 4. Request capabilities by purpose

| Capability | Purpose |
|---|---|
| `document.read` | Title, path, dirty state, and statistics |
| `document.write` | Insert a summary at the cursor |
| `ui.notify` | Success or failure feedback |
| `ui.panel` | Right panel, refresh, and zoom in the editing area |
| `ui.menu` | Put commands into the "Extensions" menu |
| `settings.own` | Save three user settings |
| `data.own` | Save snapshot history |

When `document.write` is not requested, `nota.document.set_text`, `append_text`, and `insert_at_cursor` do not exist. When `data.own` is not requested, the entire `nota.data` table does not exist.

## 5. Lifecycle

The entry point must return a module table:

```lua
local M = {}

function M.on_load(nota)
  -- register commands first, then menus that point to them
end

function M.on_unload() end

return M
```

`on_load(nota)` is the only time you get the current extension's dedicated API table. Do not reference the global `nota` at the module top level.

`on_unload` must allow the same extension to be loaded again. Disabling truly unloads the Lua state; do not leave behind external resources that can only be cleaned up by relying on old closures.

## 6. Commands before menus

Command names are unique only within this extension. Menu items store command names, not Lua function addresses:

```lua
nota.command.register("capture", function()
  return capture(nota)
end)

nota.ui.register_menu({
  label = T("Capture snapshot"),
  command = "capture",
  menu = "plugins",
})
```

If you register the menu first and then the command, loading itself may succeed, but the target will only be found to be missing when clicked. The complete example deliberately places all commands before the menus.

## 7. Panels are pull-based, not timed content pushes

`render` executes each time it is requested:

```lua
nota.ui.register_panel({
  id = "field-notes",
  title = T("Field Notes"),
  render = function()
    return panel_content()
  end,
})
```

Panel content is drawn by the host DSL, and the plugin only returns declarative data. This example uses:

- `hero`
- `fields`
- `buttons`
- `separator`
- `heading`
- `list`
- `empty`

There are no `HTML` strings, and no entry points like `dangerouslySetInnerHTML`. The plugin provides content, and the host decides the visuals.

After adding `live = true` to a panel, the host will re-pull it once per second, but do not treat it as a timer, and do not make network requests or start child processes in `render`. This example refreshes on demand:

```lua
nota.ui.refresh("field-notes")
```

## 8. Document writing should choose the correct transaction

This example uses:

```lua
nota.document.insert_at_cursor(markdown)
```

It hands the intent of "insert a piece of text" to the current editor, and ProseMirror commits a real transaction, so undo, cursor, and scroll position are all preserved.

Do not use `set_text(full_text)` to implement "insert at cursor". That replaces the entire document and breaks the undo stack. Also do not have the plugin guess Markdown character offsets; block boundaries make offsets and editor positions different coordinate systems.

Check the return value:

```lua
local ok, inserted = pcall(nota.document.insert_at_cursor, text)
if not ok or inserted ~= true then
  -- show an error
end
```

## 9. Settings

The host draws these three fields itself in **Settings → Extensions**:

```toml
[[settings]]
key = "history_limit"
kind = "range"
min = 3
max = 30
default = 8
step = 1

[[settings]]
key = "include_path"
kind = "toggle"
default_on = false

[[settings]]
key = "note_label"
kind = "text"
default_text = "Field note"
```

The plugin must still clamp and validate when reading, because the settings file may be manually modified by the user:

```lua
local limit = inspect.clamp_int(
  nota.settings.get("history_limit"),
  8,
  3,
  30
)
```

Settings files are isolated by extension id, and values are text, numbers, or booleans. Settings are not a database; use `nota.data` when you need multiple records.

## 10. The plugin's own data

History records are written with:

```lua
nota.data.read("history.txt")
nota.data.write("history.txt", text)
nota.data.remove("history.txt")
```

The example uses a text format with one record per line and tab-separated fields. Before writing, newlines, tabs, and `|` in titles and paths are stripped to avoid breaking record boundaries. Data files have a 1 MiB limit, so a "history summary" should not become a second document repository.

Deleting the plugin data directory only affects this extension's memory; the Markdown documents themselves are unaffected.

## 11. Internationalization

Source strings are in English, and Chinese translations are placed in `lang/zh-CN.toml`:

```toml
"Capture snapshot" = "保存快照"
"Snapshot saved." = "快照已保存。"
```

Language files use the rule that "the source text is the key". Modifying the English source text is equivalent to modifying the key; old translations will safely fall back to English, but will leave stale translations behind. Run the i18n check in the docs repository or plugin repository before release.

## 12. Error handling

Environmental failures and author errors should be kept separate:

- The data file does not exist yet: `nota.data.read` returns `nil`, which is a normal state;
- The document is empty: the command returns `{ ok = false, reason = "empty-document" }` and also shows a notification;
- The editor rejects insertion: convert the rejection into a user-readable notification;
- A setting value is manually changed to an invalid value: fall back to the default and clamp into range.

Use `pcall` at host boundaries. Pure function modules should directly return testable values; do not use `pcall` to mask calculation errors.

## 13. Testing

Pure function tests do not start Nota:

```sh
cd field-notes
lua tests/inspect_test.lua
```

The tests cover:

- Separator sanitization;
- History appending and limits;
- Eviction order of old records;
- Record parsing;
- Untitled documents and optional path fields.

The host API also requires manual acceptance testing:

1. Copy the directory to the user plugin directory and restart;
2. Confirm the plugin load status and Chinese name;
3. Run Capture snapshot in an empty document;
4. Save three snapshots in a normal document;
5. Modify `history_limit` and save again;
6. Use Insert summary at cursor, and press Ctrl+Z once to check undo;
7. Close and reopen the panel, and confirm the data still exists;
8. Disable and re-enable the extension, and confirm there are no duplicate command or duplicate panel errors;
9. After deleting `history.txt`, confirm the plugin returns to empty history rather than failing to load.

## 14. Packaging and release

Run from the `Nota-plugins` repository:

```sh
python3 tools/pack-plugin.py /path/to/field-notes
```

The output filename comes from the manifest:

```text
nota.example.field-notes-1.0.0.nota-plugin
```

Before release, confirm:

- `version` has been increased;
- `api = "v2.5"` matches the target host;
- The package contains no test data, private keys, caches, or user documents;
- Actually install from the `.nota-plugin`, restart, disable, and uninstall;
- The README clearly states capabilities, data locations, and uninstall impact.

## 15. Continuing to extend

While maintaining the current structure, you can add features as follows:

- Split snapshot records into a pure `history.lua` module;
- Add a "compare two revisions" command using `nota.diff`;
- Request `fs.read` only when workspace files are needed; do not use `data.own` to pretend to be a filesystem;
- When table capabilities are needed, request the `table.*` capabilities of API v2.5 item by item;
- When networking is needed, request `network.http` separately, and clearly specify hosts and failure behavior.

The value of a complete example is not "the more features the better", but why each layer exists, where the permission boundaries are, what the user sees on failure, and how the author verifies it.
