# Adding Commands and Menus

Commands are actions that an extension can execute; menus are merely entry points for invoking commands.

## 1. Registering a Command

Modify `main.lua`:

```lua
local M = {}
local nota_api

function M.on_load(nota)
  nota_api = nota

  nota.command.register("hello.run", function()
    return {
      message = "Hello from a command",
      date = nota.time.now().ymd,
    }
  end)
end

return M
```

A command name is unique only **within the current extension**. When the frontend invokes it, it carries both the extension id and the command name.

## 2. Placing a Command in the "Plugins" Menu

The menu requires the `ui.menu` capability:

```toml
capabilities = ["ui.menu"]
```

Register the menu:

```lua
nota.ui.register_menu({
  label = "Run Hello",
  command = "hello.run",
})
```

After restarting Nota, **Extensions → Plugins → Run Hello** will appear.

## 3. Displaying Notifications

Notifications require `ui.notify`:

```toml
capabilities = ["ui.menu", "ui.notify"]
```

```lua
nota.command.register("hello.run", function()
  nota.ui.notify("Hello from Nota", "success")
end)
```

`level` can be `info`, `success`, `warn`, or `error`.

## 4. Receiving Arguments

The command callback receives an `args` parameter:

```lua
nota.command.register("hello.greet", function(args)
  local name = args and args.name or "world"
  nota.ui.notify("Hello, " .. name)
end)
```

## 5. Why a Menu Item Is Immediately Grayed Out

A menu's `command` must point to a **command that has already been registered**. If the command name is misspelled, the entry may be unable to execute.

Keep the id, command name, and menu entry consistent, and verify by actually clicking it after restarting.
