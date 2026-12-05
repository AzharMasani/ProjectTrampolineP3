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

```bash
git checkout main
git pull
git checkout -b idea/short-title
# create ideas/YYYY-MM-DD_github-username_short-title.md
git add ideas/
git commit -m "Add idea: short title"
git push -u origin idea/short-title
```

Then open a pull request on GitHub and ask for a review.
