# Writing Your Own Extension

Nota extensions use Lua 5.4. An extension is a directory containing at least:

```text
hello/
├── plugin.toml
└── main.lua
```

This tutorial progresses step by step in the style of a programming book:

1. [The First Hello World](01-hello-world.md)
2. [Adding Commands and Menus](02-command-and-menu.md)
3. [Drawing a Panel](03-panel.md)
4. [Reading Documents, Saving Settings](04-document-and-settings.md)
5. [Multiple Files, Testing, and Packaging](05-packaging.md)
6. [Complete Extension Example: Field Notes](06-complete-demo.md)

The complete API reference is located in the main repository at
[`docs/13-lua-api.md`](https://github.com/Nota-MD/Nota/blob/main/docs/13-lua-api.md).

## Security Model

Extensions are not unrestricted scripts. They can only use the APIs declared in the manifest's `capabilities` and assembled by the host.

For example, without declaring `network.http`, `nota.http` does not exist; without declaring `document.write`,
`nota.document.set_text` does not exist.
