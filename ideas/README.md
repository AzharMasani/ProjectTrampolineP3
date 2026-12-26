# Ideas

Put one idea per Markdown file in this folder and submit it through a pull request, like any other change.

## File naming scheme

```
YYYY-MM-DD_github-username_short-title.md
```

| Part | Rule | Example |
|---|---|---|
| `YYYY-MM-DD` | Date you created the idea | `2026-12-05` |
| `github-username` | Your GitHub username, lowercase | `azharmasani` |
| `short-title` | 2–5 words, lowercase, words joined by hyphens | `bounce-height-tracker` |

- Use only lowercase letters, numbers, hyphens (`-`) and underscores (`_`). No spaces.
- Underscores (`_`) separate the three parts; hyphens (`-`) join words inside a part.
- End with `.md`.

**Example:** `2026-12-05_azharmasani_bounce-height-tracker.md`

## Template

Copy this into your new file and fill it in:

```markdown
# Idea title

**Author:** @your-github-username
**Date:** YYYY-MM-DD
**Status:** Proposed

## Summary
One or two sentences describing the idea.

## Problem
What problem does this solve, or why is it worth doing?

## Proposal
How would it work? Add as much detail as you have.

## Open questions
Anything you're unsure about or want feedback on.
```

**Status** is one of: `Proposed`, `Accepted`, `In progress`, `Done`, `Rejected`.

## Submitting an idea

Everything happens in your browser:

1. Open the [`ideas/`](.) folder on GitHub.
2. Click **Add file** → **Create new file**.
3. In the name box, type your file name following the naming scheme above, for example `2026-12-05_azharmasani_bounce-height-tracker.md`.
4. Paste the template above into the editor and fill it in.
5. Click **Commit changes...**.
6. Write a short message such as `Add idea: bounce height tracker`.
7. Choose **Create a new branch for this commit and start a pull request**, name the branch `idea/short-title`, and click **Propose changes**.
8. On the next page, click **Create pull request**, and add a reviewer in the right sidebar.

Once someone approves it, click **Merge pull request**.

Using git on your computer instead? See the [command-line instructions](../README-CLI.md#submitting-an-idea-from-the-command-line).
