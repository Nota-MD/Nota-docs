# Drawing Panels

Panels are displayed in the "Extensions" column on the right side and require `ui.panel`.

## 1. Add Capabilities

```toml
capabilities = ["ui.notify", "ui.panel", "ui.menu"]
```

## 2. Declare a Panel

```lua
nota.ui.register_panel({
  id = "hello",
  title = "Hello",
  location = "right",
  render = function()
    return {
      { kind = "heading", text = "Hello Nota" },
      { kind = "text", text = "This panel is rendered on demand." },
    }
  end,
})
```

`render` is a function, not a fixed table. The host calls it again every time it reads the panel content.

## 3. Add Buttons

First register a command, then use a button block in the panel:

```lua
nota.command.register("hello.refresh", function()
  nota.ui.refresh("hello")
end)

nota.ui.register_panel({
  id = "hello",
  title = "Hello",
  render = function()
    return {
      { kind = "heading", text = "Hello Nota" },
      { kind = "buttons", items = {
        { label = "Refresh", command = "hello.refresh" },
      } },
    }
  end,
})
```

## 4. Live Panels

Add:

```lua
live = true
```

The host will request `render` once per second. This is only suitable for lightweight in-memory computation; do not start processes or make network requests in a live panel.

## 5. Panel State

Store state in module variables:

```lua
local count = 0

nota.command.register("hello.increment", function()
  count = count + 1
  nota.ui.refresh("hello")
end)
```

`render` reads `count`, the command modifies it, and then actively refreshes the panel.

## 6. Debugging Principles

- `render` should return the **current** state every time
- Do not perform expensive operations in `render`
- After a command modifies state, actively call `nota.ui.refresh(panel_id)`
- Panel ids must not be duplicated within the same extension
