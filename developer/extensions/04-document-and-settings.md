# Reading Documents and Saving Settings

This chapter adds the two most commonly used host capabilities: reading the current document and saving the extension's own settings.

## 1. Reading Documents

Manifest:

```toml
capabilities = [
  "document.read",
  "settings.own",
  "ui.panel",
]
```

Read the entire Markdown document:

```lua
local text = nota.document.get_text()
```

Read statistics:

```lua
local stats = nota.document.stats()
nota.log.info("words=" .. stats.words)
```

`document.read` only allows reading the currently open document and does not provide arbitrary file reading.

## 2. Saving Settings

```lua
local greeting = nota.settings.get("greeting") or "Hello"
nota.settings.set("greeting", "Welcome")
```

Settings files are isolated by extension id:

```text
plugin-settings/example.hello.toml
```

Values only support text, numbers, and booleans; arrays and tables are not supported. When structured data is needed, encode it yourself as JSON text.

## 3. Letting the Host Render Settings

Declare in the manifest:

```toml
[[settings]]
key = "greeting"
kind = "text"
label = "Greeting"
help = "Shown in the hello panel."
placeholder = "Hello"
```

Nota will display this item under **Settings → Extensions**.

Range control example:

```toml
[[settings]]
key = "refresh_seconds"
kind = "range"
label = "Refresh interval"
help = "Seconds between updates."
min = 1
max = 60
default = 5
step = 1
unit = "s"
```

## 4. Boundaries of Writing to Documents

Writing requires `document.write`. Do not replace the entire document without the user's confirmation.

A safer design:

1. Show the content to be written in the panel
2. The user clicks confirm
3. Then call the write API

## 5. Verifying Isolation

After completing this chapter, check:

- When `network.http` is not declared, `nota.http == nil`
- When `document.write` is not declared, the write function does not exist
- Settings only appear in their own file
- After uninstalling and reinstalling the same id, the original settings can still be read
