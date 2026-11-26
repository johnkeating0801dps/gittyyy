# Git Commands – Software Engineering Lab Manual

This README collects the Git commands shown or asked about in the uploaded Software Engineering Lab Manual: local and remote operations, scenario questions, collaboration, conflict resolution, and patches. Replace sample names, URLs, and file names with your own.

## 1. Version and identity

| Command | Description |
|---|---|
| `git --version` | Shows the installed Git version. |
| `git config --global user.name "Your Name"` | Sets your commit author name globally. |
| `git config --global user.email "you@example.com"` | Sets your commit author email globally. |
| `git config --global --list` | Displays global Git settings. |
| `git config user.name` | Displays the effective name for the current repository. |
| `git config user.email` | Displays the effective email for the current repository. |

## 2. Local repository, staging, commits and history

| Command | Description |
|---|---|
| `git init` | Initializes a Git repository in the current folder. |
| `git status` | Shows the current branch and modified, staged, or untracked files. |
| `git add file1.txt` | Stages one file for the next commit. |
| `git add .` | Stages new and modified files under the current folder. |
| `git commit -m "Add initial files"` | Saves staged changes as a commit. |
| `git log` | Displays commit history. |
| `git log --oneline` | Displays compact, one-line commit history. |
| `git diff` | Shows unstaged changes in tracked files. |
| `git diff --staged` | Shows staged changes. |
| `git commit --amend -m "Correct message"` | Changes the latest commit message; use when the commit has not been pushed/shared. |

## 3. Undoing changes

| Command | Description |
|---|---|
| `git restore file1.txt` | Discards unstaged edits in the file. This can permanently lose those edits. |
| `git restore --staged file1.txt` | Unstages the file but keeps its edits in the working folder. |
| `git revert <commit-hash>` | Creates a new commit that reverses an earlier commit. Safer for shared history. |
| `git reset --soft HEAD~1` | Removes the latest commit but keeps its changes staged. |
| `git reset --mixed HEAD~1` | Removes the latest commit and keeps its changes unstaged. |
| `git reset --hard HEAD~1` | Removes the latest commit and discards its working-tree changes. Use with great care. |

## 4. Branches

| Command | Description |
|---|---|
| `git branch` | Lists local branches. |
| `git branch -a` | Lists local and remote-tracking branches. |
| `git branch -r` | Lists remote-tracking branches only. |
| `git checkout main` | Switches to the `main` branch. |
| `git checkout feature/login` | Switches to the named existing branch. |
| `git checkout -b feature/search-filter` | Creates a branch and switches to it. |
| `git merge feature/signup` | Merges the named branch into the branch you are currently on. |
| `git branch -d feature-ui` | Safely deletes a local branch Git considers merged. |
| `git branch -D feature-experiment` | Force-deletes a local branch, even if unmerged. |
| `git branch -d feature-a feature-b feature-c` | Deletes multiple merged local branches. |

Switch away from a branch before deleting it.

## 5. Stash

| Command | Description |
|---|---|
| `git stash` | Temporarily saves tracked working changes so you can switch tasks/branches. |
| `git stash list` | Lists saved stashes. |
| `git stash pop` | Reapplies the latest stash and removes it from the stash list if successful. |
| `git stash apply` | Reapplies the latest stash but keeps it in the stash list. |

## 6. Ignore files and inspect line history

Create a `.gitignore` file containing patterns such as:

```gitignore
*.log
node_modules/
```

| Command | Description |
|---|---|
| `git blame -L 25,25 script.py` | Shows who last changed line 25, with commit information. |

`.gitignore` affects untracked files; it does not automatically stop Git tracking a file that is already tracked.

## 7. Remote repository commands

| Command | Description |
|---|---|
| `git clone https://github.com/username/repository-name.git` | Downloads a remote repository as a local working copy. |
| `git remote -v` | Lists configured remotes and their fetch/push URLs. |
| `git remote add origin https://github.com/username/repository-name.git` | Adds a remote named `origin`. |
| `git remote remove origin` | Removes the remote from local configuration; it does not delete the GitHub repository. |
| `git remote rename origin upstream` | Renames a configured remote. |
| `git remote set-url origin https://github.com/new-owner/new-repo.git` | Changes the URL of a remote. |
| `git remote show origin` | Shows detailed information about a remote and its tracked branches. |
| `git fetch origin` | Downloads remote updates without merging them into the current branch. |
| `git fetch origin feature/login` | Fetches a specific remote branch. |
| `git fetch --prune origin` | Fetches updates and removes stale remote-tracking references. |
| `git pull origin main` | Fetches and integrates remote `main` into the current branch. |
| `git push origin main` | Pushes local `main` commits to remote `main`. |
| `git push -u origin main` | Pushes `main` and sets its upstream tracking branch (useful for the first push). |
| `git push origin feature/your-feature-name` | Pushes only the specified feature branch. |
| `git push origin --delete feature/ui-update` | Deletes a branch from the remote repository. |

**Remember:** `fetch` downloads only; `pull` downloads and integrates; `push` uploads your commits.

## 8. Merge, rebase and conflicts

| Command | Description |
|---|---|
| `git checkout main` | Switches to the main branch. |
| `git pull origin main` | Updates local `main` from GitHub. |
| `git checkout feature/your-feature` | Switches to your feature branch. |
| `git merge main` | Integrates local `main` into the current feature branch. |
| `git rebase origin/main` | Replays the current branch's commits on top of fetched remote `main`. |
| `git rebase --continue` | Continues a rebase after resolving and staging conflicts. |
| `git merge --abort` | Cancels an in-progress merge when possible. |

Typical conflict-resolution sequence:

```bash
git status
# Open conflicted files and resolve <<<<<<<, =======, >>>>>>> markers.
git add file1.txt
git commit
```

Edit the file to keep one version or combine both, remove all conflict markers, then stage it. Complete a merge with `git commit`; during a rebase, use `git rebase --continue` instead.

## 9. Collaborative coding: shared repository

Typical collaborator workflow from the manual:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git remote -v
git clone https://github.com/username/repository-name.git
cd repository-name
git checkout -b feature/your-feature-name
git add .
git commit -m "Add a clear and descriptive commit message"
git push origin feature/your-feature-name
```

Descriptions:
- Configure your identity and inspect the remote.
- Clone the shared repository and enter its folder.
- Create a separate feature branch.
- Stage, commit, and push your work for review.

The owner reviews and merges the work through a GitHub **Pull Request**. A pull request is a GitHub review workflow, not the `git pull` command.

## 10. Fork workflow

1. Fork the original repository on GitHub.
2. Clone your fork and enter it:
   ```bash
   git clone https://github.com/your-username/awesome-project.git
   cd awesome-project
   ```
3. Make changes and upload them:
   ```bash
   git add .
   git commit -m "Describe your changes"
   git push origin main
   ```
4. Open a Pull Request on GitHub from your fork to the original repository.

## 11. Patch files

A patch file contains changes that can be sent to another developer.

| Command | Description |
|---|---|
| `git log` | Finds the commit you want to package as a patch. |
| `git format-patch -1 <commit-hash>` | Creates a patch file for one commit. |
| `git format-patch -3` | Creates patch files for the last three commits. |
| `git format-patch <base_commit>..HEAD` | Creates patches for commits after the base commit up to `HEAD`. |
| `git apply my-changes.patch` | Applies patch changes to the working tree; does not create a commit automatically. |
| `git am 0001-Your-commit-message.patch` | Applies a `format-patch` file and creates a commit, preserving commit information. |

Manual flow: make changes → stage and commit → run `git log` → create a patch using `git format-patch` → send the `.patch` file → apply it with `git am` (for a `format-patch` file) or `git apply`.

## 12. Sensitive file/API key scenario

If an API key or password is exposed, revoke or rotate it immediately. Deleting the file in a later commit does not remove it from earlier history. The manual asks this scenario but does not give a full history-cleaning command. Rewriting history requires coordination with collaborators; do not force-push rewritten history without the repository owner's agreement.

## 13. Scenario quick-revision table

| Situation | Command |
|---|---|
| Discard unstaged edits | `git restore file1.txt` |
| Unstage but keep edits | `git restore --staged file1.txt` |
| Correct latest unpushed commit message | `git commit --amend -m "Correct message"` |
| Readable commit history | `git log --oneline` |
| View unstaged changes | `git diff` |
| Switch branch | `git checkout feature/login` |
| Create and switch branch | `git checkout -b search-filter` |
| Push local commits | `git push origin main` |
| Fetch without merging | `git fetch origin` |
| List local and remote branches | `git branch -a` |
| Merge feature branch into main | `git checkout main` then `git merge feature/signup` |
| Ignore logs and node_modules | Put `*.log` and `node_modules/` in `.gitignore` |
| Identify who changed a line | `git blame -L 25,25 script.py` |
| Save unfinished work | `git stash` |
| Restore stashed work | `git stash pop` |
| Delete merged local branch | `git branch -d feature-ui` |
| Force-delete unmerged branch | `git branch -D feature-experiment` |
| Delete remote branch | `git push origin --delete branch-name` |
| Update local main | `git checkout main` then `git pull origin main` |
| Update feature branch from main | `git checkout feature/your-feature` then `git merge main` |
| Apply a teammate's format-patch as a commit | `git am file.patch` |

## 14. First-time push of an existing project to GitHub

```bash
cd path/to/your-project
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/username/repository-name.git
git push -u origin main
```

- `cd` enters the project folder (shell command, not Git).
- `git init` starts version control.
- `git add .` stages project files.
- `git commit` saves the first snapshot.
- `git branch -M main` renames the current branch to `main`.
- `git remote add origin ...` connects the GitHub repository.
- `git push -u origin main` uploads the branch and sets its upstream.

**Exam focus:** Know the differences between `git add`, `git commit`, `git push`, `git fetch`, `git pull`, `git merge`, `git rebase`, `git restore`, `git revert`, and `git reset`.
