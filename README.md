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

### 1. Accept the invite
Check your email (or https://github.com/notifications) and accept the collaborator invitation.

### 2. Clone the repo
```bash
git clone https://github.com/AzharMasani/ProjectTrampolineP3.git
cd ProjectTrampolineP3
```

### 3. Set your name and email (once per machine)
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## Everyday workflow

### 1. Start from an up-to-date `main`
```bash
git checkout main
git pull
```

### 2. Create a branch for your change
Use a short, descriptive name.
```bash
git checkout -b feature/short-description
```

### 3. Make changes and commit
```bash
git status                 # see what changed
git add <file>             # or: git add .  (stage everything)
git commit -m "Describe what you changed and why"
```

### 4. Push your branch
```bash
git push -u origin feature/short-description
```

### 5. Open a pull request
Go to https://github.com/AzharMasani/ProjectTrampolineP3, click **Compare & pull request**, describe your change, and request a reviewer.

### 6. Get 1 approval, then merge
After a reviewer approves, click **Merge pull request**. If you push more commits after approval, ask for a fresh review.

### 7. Clean up
```bash
git checkout main
git pull
git branch -d feature/short-description
```

## Keeping your branch up to date

If `main` has moved on while you were working:
```bash
git checkout main
git pull
git checkout feature/short-description
git merge main
# fix any conflicts, then:
git add .
git commit
git push
```

## Reviewing a pull request

1. Open the PR on GitHub and go to the **Files changed** tab.
2. Leave comments on specific lines if something needs fixing.
3. Click **Review changes** → **Approve** (or **Request changes**).

## Quick reference

| Task | Command |
|---|---|
| See current branch and changes | `git status` |
| List branches | `git branch` |
| Switch branch | `git checkout <branch>` |
| Get latest changes | `git pull` |
| See commit history | `git log --oneline` |
| Undo changes to a file (not committed) | `git restore <file>` |
| Unstage a file | `git restore --staged <file>` |
