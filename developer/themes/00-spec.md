# Theme Package Specification

Nota has two independent theme axes:

- **UI theme**: menus, sidebar, buttons, tabs, status bar, icons, and UI fonts;
- **Document theme**: body text, code blocks, tables, images, formulas, printing, and export.

Neither may require the main program to add theme-specific branches.

## Recommended Directory Layout

```text
themes/
└── focus/
    ├── theme.css
    ├── assets/
    ├── fonts/
    └── LICENSE.md

ui-styles/
└── dusk/
    ├── theme.css
    ├── icons/
    └── fonts/
```

Only theme directories are accepted; flat `<id>.css` files in the root directory will not be loaded.

The main CSS may be `theme.css`, or `<id>.css` with the same name as the directory. Theme ids may only contain
ASCII letters, digits, `-`, and `_`, with a length of 1–64.

## Document Themes

The body root is compatible with Typora's `#write`:

```css
#write {
  max-width: 46em;
  font-family: var(--font-doc);
  line-height: 1.8;
}
```

The host maps it to the ProseMirror root in the editor area and scopes bare element rules to
`.editor-pane`. Document themes cannot modify the shell.

The structure of components such as code blocks, task lists, and formulas is determined by Nota's own DOM. Typora's
`pre.md-fences` / `.md-task-list-item` cannot be assumed to work as-is.

Nota already provides basic structural mappings for `pre.md-fences`, task items, block formulas, and Mermaid containers.
For specific compatibility results and known differences, see the main repository
[`typora-theme-compatibility.md`](https://github.com/Nota-MD/Nota/blob/main/docs/reference/typora-theme-compatibility.md).

### Selection Contrast

Selection colors can be provided by the theme:

```css
#write {
  --select-text-bg-color: #a6c8ff;
  --select-text-font-color: #161616;
  --selection-outline: #0f62fe;
}
```

Nota also accepts `--selection-bg` and `--selection-ink`. The host computes the fill, text, and outline
based on the actual page background; when below the minimum contrast, it automatically derives safe colors from `--accent`.
Therefore, themes do not need to hardcode black and white for individual light or dark color schemes, and table range selection uses the same set of results.

Target values are: selection fill at least 2.5:1 relative to the page, selected text at least 4.5:1, and outline at least 3:1.

## UI Themes

Every component rule must carry the theme id:

```css
[data-ui-style="dusk"] {
  --radius: 4px;
  --control-height: 30px;
}

[data-ui-style="dusk"][data-ui-mode="light"] {
  --bg: #f5f2ec;
  --fg: #25221e;
}

[data-ui-style="dusk"][data-ui-mode="dark"] {
  --bg: #24272b;
  --fg: #f0ede7;
}
```

## Assets

- Asset paths are relative to the main CSS;
- Only assets within the theme package directory can be read;
- Images, SVGs, and fonts are inlined before injection;
- Fonts or styles are not loaded over the network;
- Fonts bundled with the package must include the complete license;
- Icons are declared via `--icon-<logical-name>: url(...)`.

## Before Release

For UI themes, at minimum check menus, sidebar, buttons, settings, about, light mode, dark mode, keyboard focus, and disabled states.

For document themes, at minimum check headings, lists, blockquotes, code blocks, tables, images, formulas, Mermaid, find,
text selection, table range selection, spellcheck squiggles, printing, and export.

For the complete specification, see the main repository
[`theme-package-spec.md`](https://github.com/Nota-MD/Nota/blob/main/docs/reference/theme-package-spec.md).
