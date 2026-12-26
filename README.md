# ProjectTrampolineP3

## Contribution rules

- **`main` is protected.** Nobody pushes to `main` directly. All changes go through a pull request (PR).
- **Every PR needs 1 approval** before it can be merged.
- **Pushing new commits to an approved PR removes the approval.** It must be approved again.
- Force-pushing to `main` and deleting `main` are blocked.
- Only the repository owner can bypass these rules.

## Sharing ideas

Ideas go in the [`ideas/`](ideas/) folder, one Markdown file per idea, submitted through a pull request.

**File naming scheme:**

```
YYYY-MM-DD_github-username_short-title.md
```

- `YYYY-MM-DD`: the date you created the idea
- `github-username`: your GitHub username, lowercase
- `short-title`: 2–5 lowercase words joined by hyphens
- Underscores separate the parts; hyphens join words. No spaces.

**Example:** `ideas/2026-12-05_azharmasani_bounce-height-tracker.md`

See [`ideas/README.md`](ideas/README.md) for the idea template.

## Getting started

You only need a web browser and a free GitHub account. Nothing to install.

### 1. Accept the invite
Check your email (or https://github.com/notifications) and accept the collaborator invitation.

### 2. Open the repository
Go to https://github.com/AzharMasani/ProjectTrampolineP3 and make sure you are signed in.

> **Already comfortable with git on your computer?** See [README-CLI.md](README-CLI.md) for the command-line version.

## Everyday workflow (all in your browser)

### 1. Create a branch and add or edit a file

**To edit an existing file:**
1. Open the file in the repository and click the **pencil icon** (Edit this file).
2. Make your changes.
3. Click **Commit changes...**.

**To add a new file:**
1. Go to the folder where it belongs (for example `ideas/`).
2. Click **Add file** → **Create new file**.
3. Type the file name (including `.md`) and write your content.
4. Click **Commit changes...**.

**To upload a file:** click **Add file** → **Upload files**, drag your files in, then click **Commit changes...**.

In the commit dialog:
- Write a short message describing what you changed and why.
- Choose **Create a new branch for this commit and start a pull request**.
- Give the branch a short, descriptive name, such as `feature/short-description`.
- Click **Propose changes**.

Because `main` is protected, you can never commit straight to it. Always pick the new-branch option.

### 2. Open a pull request
After **Propose changes**, GitHub opens the **Open a pull request** page.
1. Write a title and a short description of your change.
2. In the right sidebar, click **Reviewers** and pick a reviewer.
3. Click **Create pull request**.

If you closed that page, go to the **Pull requests** tab and click **Compare & pull request** next to your branch.

### 3. Get 1 approval, then merge
After a reviewer approves, click **Merge pull request** → **Confirm merge**. If you add more changes after approval, ask for a fresh review.

### 4. Clean up
After merging, click **Delete branch** on the pull request page.

## Adding more changes to an open pull request

1. Open your pull request and click the **Files changed** tab, or switch to your branch using the branch dropdown on the repository's main page.
2. Edit the file with the pencil icon.
3. Click **Commit changes...** and choose **Commit directly to the `feature/short-description` branch** (your own branch, not `main`).

The pull request updates automatically. Remember that new commits remove any existing approval.

## Keeping your branch up to date

If `main` has moved on while you were working, the pull request page shows **This branch is out-of-date with the base branch**.
1. Click **Update branch**.
2. If it says there are conflicts, click **Resolve conflicts**. GitHub shows the conflicting lines marked with `<<<<<<<`, `=======` and `>>>>>>>`. Edit the file to keep what you want and delete those markers.
3. Click **Mark as resolved**, then **Commit merge**.

## Reviewing a pull request

1. Open the PR on GitHub and go to the **Files changed** tab.
2. Hover over a line and click the blue **+** to leave a comment on it.
3. Click **Review changes** → **Approve** (or **Request changes**) → **Submit review**.

## Quick reference

| Task | Where in GitHub |
|---|---|
| Edit a file | Open the file → pencil icon |
| Add a new file | **Add file** → **Create new file** |
| Upload files | **Add file** → **Upload files** |
| Switch branch | Branch dropdown at the top left of the file list |
| See commit history | **Commits** link above the file list |
| See what changed in a PR | PR → **Files changed** tab |
| Undo a change | Edit the file again and commit the fix (or ask the reviewer for help) |
| Find your pull requests | **Pull requests** tab |
