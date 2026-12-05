# Icons and Fonts

Theme resources use paths relative to the CSS file itself.

## Directory Example

```text
ui-styles/
└── dusk/
    ├── theme.css
    ├── close.svg
    └── interface-font.woff2
```

`theme.css` and the resources are all within the same theme package. Relative paths must not escape `dusk/`.

## Replacing Icons

Icons are mapped by logical name:

```css
@font-face {
  font-family: "Dusk Interface";
  src: url("./interface-font.woff2") format("woff2");
}

[data-ui-style="dusk"] {
  --font-ui: "Dusk Interface", sans-serif;
  --icon-folio-close-symbolic: url("./close.svg");
}
```

Icon files should be SVG, using single-color paths. Nota takes the shape via `mask-image`, and the color comes from the current text color.

## Icon Naming

Map from the logical names used by components, for example:

```text
folio-close-symbolic
folio-document-open-symbolic
folio-insert-image-symbolic
nota-spellcheck-symbolic
```

The variable format is fixed:

```css
--icon-<logical-name>: url("./path.svg");
```

## Font Licensing

When distributing fonts with a theme, you must:

- Keep the complete license within the theme directory
- Keep modification notices and sources
- Do not use fonts that prohibit redistribution
- Do not mix font licenses into Nota's root `LICENSE`

## Bitmap Fonts

Bitmap fonts must be used at their native pixel size. For example, do not arbitrarily scale a 16px font to 20px and still claim it is a bitmap font.

```css
[data-ui-style="dusk"] {
  --font-ui: "Dusk Bitmap", monospace;
  --ui-font-size: 16px;
  font-synthesis: none;
}
```

## Resource Inlining

Before injecting a theme, Nota converts relative images, SVGs, and fonts into inline data. If a file is missing, only the corresponding resource is skipped,
and the entire application will not crash.
