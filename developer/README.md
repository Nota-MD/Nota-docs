# Developer Documentation

Nota's three development tracks are independent of one another:

| Track | Suited for | Starting point |
|---|---|---|
| Main program | Modifying the editor, desktop integration, core features | [Contributing to the main program](core/README.md) |
| Extensions | Adding commands, panels, and data with Lua | [Writing extensions](extensions/README.md) |
| Themes | Changing appearance only through CSS and assets | [Writing themes](themes/README.md) |

All three tracks require contributors to complete testing themselves. AI may participate in code, tests, and documentation, but it cannot replace the contributor in understanding
the changes, checking licenses, or declaring test results.

## Shared Principles

1. Read the existing implementation first, then write the second version.
2. Solve only one thing at a time.
3. Complete code and documentation in the same batch.
4. Changes involving the interface must be operated in a real window.
5. Do not copy code, fonts, icons, or theme assets whose source or license is unclear.
