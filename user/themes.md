# Installing Themes

Official themes are maintained in [Nota-themes](https://github.com/Nota-MD/Nota-themes).

Nota separates interface themes and document themes:

- **Interface themes** change the application shell
- **Document themes** change the content page

## Interface Themes

1. Open **Settings → Appearance**
2. Select **Style Folder…**
3. Place the theme directory (containing `theme.css` and the resources it references) into that directory
4. Return to Nota and select the theme under "Interface Style"

Theme CSS can reference images, icons, and fonts via relative paths. Resources must remain within the allowed directory alongside the CSS.

## Document Themes

1. Open **Settings → Document Themes**
2. Select **Open…**
3. Place the theme directory (containing `theme.css` and resources) into the themes directory
4. Select from the **Theme** menu

Document themes only affect the editing area and do not change the sidebar, menus, or buttons.

## Missing Preferred Fonts

When a preferred font specified by a theme is not present, Nota will prompt you. You can install the font system-wide, or use the
fonts bundled with the theme package; when installing bundled fonts, please retain the license files as well.
