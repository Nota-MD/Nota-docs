# Complete your first change

For your first change, it is recommended to start with a clear, small issue, such as fixing a piece of UI copy.

## 1. Find the UI string

UI strings use `t("English source")`. The Chinese translations are located in:

```text
src/i18n/zh-ui.ts
src/i18n/zh-settings.ts
src/i18n/zh-runtime.ts
```

## 2. Modify the source text and the translation

Suppose you change `Close` to the clearer `Close dialog`:

```tsx
<button aria-label={t("Close dialog")}>…</button>
```

At the same time, update the corresponding key in the Chinese table:

```ts
"Close dialog": "关闭对话框",
```

Do not change only the Chinese translation while leaving the old English key; otherwise this translation will not take effect.

## 3. Update the tests

If a test hard-codes the old copy, update it accordingly. A more robust approach is to test behavior or key names rather than duplicating the entire copy.

## 4. Verify manually

Run `npm run app`, actually open the UI that contains this copy, and confirm:

- Chinese displays correctly
- The English UI displays correctly
- Close, cancel, and focus behavior are unchanged

## 5. Check the diff

```sh
git diff --check
git diff
```

The commit should contain only this change and its necessary tests and documentation.
