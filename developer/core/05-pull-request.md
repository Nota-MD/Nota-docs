# Submit a Pull Request

## Branch

Create a focused branch from the latest `main`:

```sh
git switch main
git pull
git switch -c fix/menu-focus
```

## Commit Message

The commit message should state the problem and the result, not just write "update".

```text
Fix focus returning to the body after closing the sidebar

When closing the sidebar, hand focus to the current editing area to avoid focus remaining on an unmounted button.
```

## PR Content

Use the main repository's PR template and fill in each item:

- Goal of the change
- Scope of AI involvement
- Test environment
- Actual operation steps
- Actual results
- Unverified boundaries
- Screenshots, screen recordings, or logs

## Before Merging

- All automated checks pass
- Review comments have been addressed
- The submitter has personally completed testing of the main path and error paths
- Code, documentation, and third-party lists remain in sync

Do not force-push a branch that has already entered public review.
