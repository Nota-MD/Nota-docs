# Testing and Publishing

## 1. UI Theme Test Matrix

At minimum, check:

- Light mode
- Dark mode
- Menu open and hover
- Sidebar, tab bar, status bar
- Settings dialog
- Input focus
- Disabled buttons
- Long file tree and scrollbars

## 2. Documentation Theme Test Matrix

At minimum, check:

- Six heading levels
- Bold, italic, strikethrough
- Blockquotes, lists, task lists
- Tables
- Inline code and code blocks
- Formulas
- Diagrams
- Images and videos
- Print and HTML export

## 3. Font Checks

- Fonts are clear at their original size
- Both Chinese and Western text can be displayed
- Bold is not incorrectly synthesized
- Reasonable fallbacks exist when fonts are missing
- Font licenses are distributed with the theme

## 4. Publishing Structure

A recommended theme package contains:

```text
theme-name/
├── theme.css
├── README.md
├── LICENSE
└── assets/
```

The README should explain:

- The corresponding Nota version
- Which directory to install into
- The final CSS filename
- Sources of fonts and icons
- Known limitations

## 5. Official Themes

Official themes are submitted to [Nota-themes](https://github.com/Nota-MD/Nota-themes).

Third-party themes can be published independently, but do not require the main program to include dedicated code for that theme.

## 6. Final Checks Before Publishing

- Asset relative paths are complete
- No directory traversal
- No unauthorized assets
- Both light and dark modes are readable
- Focus is visible on all controls
- Visual inspection has been completed with at least one set of real documents
- Installation and uninstallation steps are reproducible
