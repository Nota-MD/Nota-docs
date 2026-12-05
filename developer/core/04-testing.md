# Testing and Documentation

## Minimum Checks

```sh
bash tools/check-version.sh
npm run typecheck
bash tools/test-frontend.sh
bash tools/i18n-check.sh
bash tools/doc-sync-check.sh
npm run build
cd src-tauri && cargo test --lib
```

## UI Changes

Passing unit tests does not mean the UI is usable. You need to actually open the window and complete:

1. Main-path operations
2. Cancel or error paths
3. Keyboard operations
4. Light and dark themes
5. At least one non-default UI theme

Screenshots should include the UI state that proves the result, not just an image showing "the window can open."

## Documentation Sync

Before modifying code, check the mapping in `docs/09-doc-sync-policy.md`. Code and documentation must be updated in the same commit.

## AI Involvement Statement

If AI assistance is used, state in the PR:

- What tools or models were used
- Whether it was involved in code, tests, documentation, or analysis
- Which parts were re-reviewed and modified by a human
- Which tests you actually ran yourself
