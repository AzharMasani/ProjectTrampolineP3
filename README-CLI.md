# Command-line git instructions (optional)

The main [README](README.md) explains how to contribute using only the GitHub website. Use this guide instead if you already have git installed on your computer. The rules are the same: `main` is protected, and every change goes through a pull request with 1 approval.

## Setup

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

## Submitting an idea from the command line

```bash
git checkout main
git pull
git checkout -b idea/short-title
# create ideas/YYYY-MM-DD_github-username_short-title.md
git add ideas/
git commit -m "Add idea: short title"
git push -u origin idea/short-title
```

Then open a pull request on GitHub and ask for a review. See [`ideas/README.md`](ideas/README.md) for the file naming scheme and template.
