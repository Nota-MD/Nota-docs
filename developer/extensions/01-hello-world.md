# First Hello World

## 1. Create the directory

Create the following in the Nota user plugin directory:

```text
hello/
├── plugin.toml
└── main.lua
```

The default directory on Linux is:

```text
~/.local/share/nota/plugins/
```

## 2. Write the manifest

`plugin.toml`:

```toml
[plugin]
id = "example.hello"
name = "Hello Nota"
version = "0.1.0"
api = "v2.5"
description = "A minimal Nota extension."
license = "BSD-2-Clause"
authors = ["Your Name"]
entry = "main.lua"

capabilities = []
```

Field meanings:

| Field | Purpose |
|---|---|
| `id` | Unique identifier for the extension; used for installation, settings, and the data directory |
| `api` | Host API version; currently `2` |
| `entry` | Entry Lua file |
| `capabilities` | Explicitly requested capabilities |

## 3. Write the entry point

`main.lua`:

```lua
local M = {}

function M.on_load(nota)
  nota.log.info("Hello from Nota")
end

return M
```

Extensions cannot access the global `nota`. The host passes in the API table specific to the current extension at `on_load`, so it should be
stored in the module:

```lua
local M = {}
local nota_api

function M.on_load(nota)
  nota_api = nota
end
```

## 4. Load the extension

Restart Nota. Logs are not shown by default; during development you can set:

```sh
NOTA_DEBUG=1 npm run app
```

If the extension fails to load, **Settings → Extensions** will show the reason.

## 5. Common errors

### `api` mismatch

The current host provides `v2.5` and accepts minor versions no higher than `v2.5` within the same major version.

### `entry` points to a nonexistent file

The entry point must be located inside the plugin directory and must not contain `..` or an absolute path.

### Using `nota` directly at the top level

`nota` exists only in `on_load(nota)`. When the module top level executes, this API table does not yet exist.
