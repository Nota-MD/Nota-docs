# Colors and Shape

Nota's theme variables are divided into two groups: shape and color.

## Shape Variables

Common variables:

```css
[data-ui-style="dusk"] {
  --radius: 4px;
  --radius-sm: 2px;
  --radius-lg: 8px;
  --control-height: 30px;
  --spacing: 8px;
  --toolbar-height: 34px;
  --statusbar-height: 26px;
}
```

Unknown variables fall back to Nota's `:root` defaults, so you only need to declare the parts you want to change.

## Color Variables

Each tier should be defined separately for light and dark:

```css
[data-ui-style="dusk"][data-ui-mode="light"] {
  --bg: #ffffff;
  --bg-subtle: #f5f5f5;
  --bg-raised: #ffffff;
  --fg: #222222;
  --border: #d8d8d8;
  --accent: #e95420;
  --accent-fg: #ffffff;
}

[data-ui-style="dusk"][data-ui-mode="dark"] {
  --bg: #242424;
  --bg-subtle: #303030;
  --bg-raised: #3b3b3b;
  --fg: #f0f0f0;
  --border: #4c4c4c;
  --accent: #f3732e;
  --accent-fg: #24100a;
}
```

## Text Contrast

Body text against the background should reach at least 4.5:1. Secondary text should also not be so low that it becomes unreadable.

The text color on the accent color is specified by `--accent-fg`. Orange, yellow, and light blue usually require dark text;
dark blue and dark green usually require white text.

## Component Rules

Component rules that cannot be expressed with variables can also be written, but must include the theme id:

```css
[data-ui-style="dusk"] .sidebar {
  border-right: 2px solid var(--accent);
}

[data-ui-style="dusk"] .tab-active {
  box-shadow: inset 0 -2px 0 var(--accent);
}
```

Keep selectors short and stable; do not rely on internal DOM order.

## 3D Buttons

Nota provides generic bevel variables:

```css
[data-ui-style="dusk"] {
  --bevel: inset 1px 1px 0 #ffffff, inset -1px -1px 0 #808080;
  --bevel-sunken: inset 1px 1px 0 #808080, inset -1px -1px 0 #ffffff;
}
```

`--bevel` is used for raised elements, and `--bevel-sunken` is used for pressed or persistently active buttons.
