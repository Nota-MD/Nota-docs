# First UI Theme

## 1. Prepare the directory

Open Nota's **Settings → Appearance → Style folder…**. Create:

```text
ui-styles/
└── dusk/
    └── theme.css
```

The directory name is the theme id: `dusk`.

## 2. Write minimal CSS

```css
[data-ui-style="dusk"] {
  --radius: 4px;
  --radius-sm: 2px;
  --radius-lg: 8px;
  --control-height: 30px;
}

[data-ui-style="dusk"][data-ui-mode="light"] {
  --bg: #ffffff;
  --bg-subtle: #f4f4f4;
  --bg-raised: #ffffff;
  --fg: #202124;
  --fg-muted: #5f6368;
  --fg-faint: #72777f;
  --border: #d8dadd;
  --border-strong: #bcbfc3;
  --accent: #e95420;
  --accent-fg: #ffffff;
}

[data-ui-style="dusk"][data-ui-mode="dark"] {
  --bg: #242424;
  --bg-subtle: #303030;
  --bg-raised: #3b3b3b;
  --fg: #f1f1f1;
  --fg-muted: #bcbcbc;
  --fg-faint: #a4a4a4;
  --border: #4c4c4c;
  --border-strong: #626262;
  --accent: #f3732e;
  --accent-fg: #24100a;
}
```

## 3. Select the theme

Return to **Settings → Appearance**; Nota will re-read the style directory. Select **dusk**.

If it does not appear, restart Nota.

## 4. Why every selector carries the id

UI themes are injected as-is, and their scope is the entire application. All rules must begin with:

```css
[data-ui-style="dusk"]
```

Otherwise they will also take effect under other themes.

## 5. Do not override behavior

A theme should change visuals, and should not:

- hide key actions
- change click areas to the point of being hard to use
- make focus outlines disappear entirely
- block input with animations

For a first version, being able to change the background color, text, borders, and accent color is enough.
