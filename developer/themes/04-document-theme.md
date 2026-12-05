# First Document Theme

A document theme only affects the editor area and does not affect the menu, sidebar, or buttons.

## 1. Create the File

Create the following in the document theme directory:

```text
paper/
└── theme.css
```

The directory name `paper` is the theme id.

## 2. Minimal Theme

The document root can use Typora's common `#write`; Nota maps it to the editor document root.

```css
#write {
  --doc-bg: #fffdf8;
  --doc-fg: #25211d;
  --fg: #25211d;
  --fg-muted: #655d54;
  --fg-faint: #8a8178;
  --border: #e2d9cf;
  --bg-subtle: #f7f2eb;
  --bg-raised: #fffaf3;
  --accent: #b8542b;
  --accent-fg: #ffffff;
  --select-text-bg-color: #b9d2ff;
  --select-text-font-color: #161616;
  --selection-outline: #2558a8;

  --font-doc: "Noto Serif CJK SC", "Songti SC", serif;
  --doc-font-size: 1em;
  --doc-line-height: 1.85;
  --doc-para-gap: 0.85em;
}

h1,
h2,
h3,
h4,
h5,
h6 {
  font-weight: 600;
}

blockquote {
  border-left: 3px solid var(--accent);
  color: var(--fg-muted);
}
```

## 3. Heading Levels

A theme can define:

```css
--doc-h1-size
--doc-h2-size
--doc-h3-size
--doc-h4-size
--doc-h5-size
--doc-h6-size
--doc-h-weight
--doc-h-line-height
```

## 4. Code Blocks

```css
pre,
code {
  font-family: var(--font-mono);
}

pre {
  border: 1px solid var(--border);
  border-radius: 6px;
  background: var(--bg-subtle);
}
```

The color variables for code blocks also include:

```css
--code-comment
--code-keyword
--code-string
--code-number
--code-function
--code-attr
--code-tag
```

## 5. Do Not Touch the UI

Document themes do not need to write `[data-ui-style]`, and should not attempt to modify the shell such as `.sidebar`, `.menubar`, etc.
Nota mechanically restricts theme selectors to beneath the editor area, so shell rules will not successfully leak.

## 6. Selection

Text selection and table range selection share one adaptive color palette. A theme can provide
`--select-text-bg-color`, `--select-text-font-color`, and
`--selection-outline`; insufficient contrast will be automatically supplemented by Nota based on the page background and `--accent`,
rather than being uniformly overridden to black and white.

## 7. Dark Pairing

A standalone document theme can itself be dark. When preparing a theme for both light and dark use, it is recommended to provide two files:

```text
paper.css
paper-dark.css
```

Let the two themes share typography and separate only the colors; this is easier to maintain.
