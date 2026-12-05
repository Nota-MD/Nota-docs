# Workspace, Tabs, and Outline

## Opening a Workspace

Choose a directory from **File → Open Folder**. The "Files" page on the left will display supported Markdown and text files.

Nota only reads workspaces you explicitly open; it does not scan your entire home directory.

## Tabs

Opening multiple files creates tabs. A dot on a tab indicates that it has not been saved yet.

Common operations:

- `Ctrl+S`: Save the current document
- `Ctrl+Shift+S`: Save As
- `Ctrl+W`: Close the current tab
- Right-click a tab: Open in New Window, Rename, Move, or Close

## Outline

The "Outline" page on the left generates a table of contents from the headings in the current document. Click an entry to jump to the corresponding heading.

When strict mode is enabled, `#标题` is not counted as a heading; it must be written as `# 标题`.

## External Modifications

After a file in the workspace is modified by another program, Nota displays a prompt and allows you to:

- View the differences between the disk version and the editor version
- Replace the editor content with the disk version
- Keep the editor content

You will be asked before replacing; unsaved content will not be silently lost.
