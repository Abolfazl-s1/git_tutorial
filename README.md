# Git Commands Reference

A structured quick-reference guide to essential and commonly used Git commands.

## Setup & Configuration

* `git init` — Initialize a new local Git repository in the current directory.
* `git clone <url>` — Copy an existing remote repository to your local machine.
* `git config --global user.name "Name"` — Set your commit author name globally.
* `git config --global user.email "you@example.com"` — Set your commit author email globally.
* `git help <command>` — Open documentation and options for a specific Git command.

## Staging & Committing

* `git status` — Show modified, staged, and untracked files in the working directory.
* `git add <file>` — Stage changes in a specific file for the next commit.
* `git add .` — Stage all new, modified, and deleted files in the current directory tree.
* `git commit -m "<message>"` — Record staged changes to local repository history with a message.
* `git commit -am "<message>"` — Stage tracked file modifications and commit them in one step.
* `git commit --amend` — Replace the most recent commit (update its message or include newly staged changes).

## Branching & Merging

* `git branch` — List local branches (`*` marks the current branch).
* `git branch -d <branch>` — Delete a local branch that has already been merged.
* `git branch -M <name>` — Rename the current branch (force-renaming if needed).
* `git switch <branch>` — Switch to an existing branch (`git checkout <branch>` in older workflows).
* `git switch -c <branch>` — Create a new branch and switch to it immediately.
* `git merge <branch>` — Merge another branch's history into the current branch.
* `git merge --squash <branch>` — Combine a branch's changes into a single set of changes ready to commit.
* `git rebase <branch>` — Reapply current branch commits on top of another base branch.

## Remotes & Syncing

* `git remote -v` — List configured remote names and their URLs.
* `git remote add <name> <url>` — Link a local repository to a remote repository (commonly named `origin`).
* `git fetch <remote>` — Download remote commits, branches, and tags without modifying local branches.
* `git pull` — Fetch changes from the remote tracking branch and merge them into the current branch.
* `git pull --rebase` — Fetch remote changes and rebase local commits on top of them.
* `git push` — Upload local commits to the configured remote tracking branch.
* `git push -u origin <branch>` — Push a branch and set upstream tracking for future `git push` / `git pull` calls.
* `git push --force-with-lease` — Safely overwrite remote branch history only if the remote branch matches what you last fetched.

## Inspecting History & Diffs

* `git log` — Show commit history in reverse chronological order.
* `git log --oneline --graph --all` — Display a compact commit graph across all branches and tags.
* `git show <commit>` — Inspect metadata and changes introduced by a specific commit or object.
* `git diff` — Show unstaged changes in the working tree compared to the staging area.
* `git diff --staged` — Show staged changes compared to the latest commit (`HEAD`).
* `git blame <file>` — Show which commit and author last modified each line of a file.
* `git bisect start` — Begin a binary search across commits to find the commit that introduced a bug.

## Undoing, Stashing & Cleanup

* `git restore <file>` — Discard unstaged changes in a working-tree file.
* `git restore --staged <file>` — Unstage a file while keeping your local edits in the working tree.
* `git reset <commit>` — Move the current branch pointer to `<commit>` (defaults to `--mixed`, unstaging later changes).
* `git reset --hard <commit>` — Move the current branch to `<commit>` and discard working-tree and index changes.
* `git revert <commit>` — Create a new commit that cleanly undoes the changes of an earlier commit.
* `git reflog` — View a log of where `HEAD` and branch tips have pointed locally (useful for recovery).
* `git stash` — Temporarily save uncommitted changes away from a clean working directory (`git stash pop` restores them).
* `git clean -fd` — Remove untracked files and untracked directories from the working tree.

## Tags & Files

* `git tag <tag-name>` — Create a lightweight tag pointing to the current commit (`-a` creates an annotated tag).
* `git push --tags` — Push local tags to the remote repository.
* `git rm <file>` — Remove a tracked file from both Git tracking and the working directory (`--cached` keeps the local file).
* `git mv <old> <new>` — Rename or move a tracked file and stage the change.
