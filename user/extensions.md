# Installing Extensions

The Nota installer does not come with extensions preinstalled. Official extensions are maintained in
[Nota-plugins](https://github.com/Nota-MD/Nota-plugins).

## Installation

1. Open **Settings → Extensions**
2. Select **Install from File…**
3. Select the `.nota-plugin` package
4. Restart Nota (plugins are loaded at startup)

After installation, you can enable, disable, export, or uninstall extensions.

## Official Extensions

- **AI Assistant**: Uses the OpenAI-compatible API you configure
- **Git**: Status, diffs, commits, and history
- **Slidev**: Preview Markdown slides
- **Writing Statistics**: Current session speed, long-term records, and shareable images

## Permissions

Each extension declares its capabilities in `plugin.toml`. Extensions that do not declare `network.http` cannot access the network; extensions that do not declare
`document.write` cannot modify the document body.

Before installing a third-party extension, check:

- Where the package comes from
- Which capabilities it requests
- Whether it has a trusted signature

A signature only proves that the package has not been modified since it was signed; it does not mean the author is necessarily trustworthy.

## Data Locations

An extension's own settings and data are located at:

- Linux: `~/.config/nota/plugin-settings/`, `~/.local/share/nota/plugin-data/`
- Windows: `%APPDATA%\nota\plugin-settings\`, `%APPDATA%\nota\plugin-data\`
- macOS: `~/Library/Application Support/nota/plugin-settings/`, `~/Library/Application Support/nota/plugin-data/`

When an extension is uninstalled, its own settings files are retained by default.
