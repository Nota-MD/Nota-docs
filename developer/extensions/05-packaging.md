# Multiple Files, Testing, and Packaging

## 1. Splitting Lua Files

A plugin directory can contain multiple Lua modules:

```text
hello/
├── plugin.toml
├── main.lua
├── panel.lua
└── util/
    └── text.lua
```

Use them in the entry point:

```lua
local panel = require("panel")
local text = require("util.text")
```

Modules can only be loaded relative to the current plugin directory; they cannot read other plugins or absolute paths.

## 2. Testing Pure Functions

Split computation and formatting into modules that do not depend on `nota`:

```lua
-- util/text.lua
local M = {}

function M.words(text)
  return #text
end

return M
```

Ordinary Lua tests can directly `require` this module. Test the host API-related parts with a fake `nota` table.

## 3. Manual Acceptance

Actually complete the following every time:

1. Start Nota
2. Check the extension load status
3. Open the panel
4. Execute each menu command
5. Check error paths
6. Restart Nota
7. Confirm that settings and data still exist

## 4. Packaging

The official plugin repository provides:

```sh
python3 tools/pack-plugin.py plugins/hello
```

Output:

```text
hello-0.1.0.nota-plugin
```

Enable signing:

```sh
python3 tools/pack-plugin.py --new-key ~/nota-signing-key.pem
python3 tools/pack-plugin.py plugins/hello --key ~/nota-signing-key.pem
```

The private key must not be committed to the repository, nor packaged into the extension.

## 5. Release Checklist

- `id` and version match the manifest
- All capabilities have an actual use
- No API keys are written into source code or tests
- The package contains no irrelevant caches or private keys
- Actual installation from the `.nota-plugin` succeeds
- After a restart, it can be loaded, executed, and uninstalled
- The README explains installation, capabilities, and the impact of uninstallation
