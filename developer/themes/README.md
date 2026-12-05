# Writing Your Own Theme

Nota has two independent theme axes:

| Type | What it controls | Directory |
|---|---|---|
| UI theme | Menus, sidebar, buttons, tabs, status bar, icons, and UI fonts | `ui-styles/` |
| Document theme | Body pages, headings, code blocks, and body typography | `themes/` |

Themes use a self-contained layout of "directory + `theme.css` + resources in the same directory". For the complete rules, see
[Theme Package Specification](00-spec.md).

Tutorial order:

1. [Theme Package Specification](00-spec.md)
2. [Your First UI Theme](01-first-theme.md)
3. [Colors and Shapes](02-colors-and-shape.md)
4. [Icons and Fonts](03-icons-and-fonts.md)
5. [Your First Document Theme](04-document-theme.md)
6. [Testing and Publishing](05-publishing.md)

Themes are not program patches. Do not require Nota to add a dedicated Rust branch for a particular theme; themes should be implemented through general-purpose CSS
variables and selectors.
