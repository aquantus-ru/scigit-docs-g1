# Chapter 2 — The Local Workflow

## Initializing repositories (init)

To start using Git for a project, you first need a repository. You can create a new one in an existing directory on your computer using the `git init` command.

1.  Open your terminal or command prompt.
2.  Navigate to your project folder using `cd`.
3.  Run:
    ```bash
    git init
    ```

This creates a hidden subfolder named `.git` that contains all of your necessary repository files — a Git repository skeleton. At this point, nothing in your project is tracked yet.

## Tracking changes (add, status)

### Checking Status
The `git status` command is your best friend. It shows you the state of your working directory and the staging area. It lets you see which changes have been staged, which haven't, and which files aren't being tracked by Git.

```bash
git status
```

### Staging Files
To start tracking a file or to prepare a modified file for a commit, you use the `git add` command. This adds files to the Staging Area.

*   To add a specific file:
    ```bash
    git add filename.txt
    ```
*   To add all changes in the current directory (and subdirectories):
    ```bash
    git add .
    ```

After running `git add`, if you run `git status` again, you will see the files listed under "Changes to be committed".

## Committing history (commit, log)

### Committing
A commit is like a save point or a snapshot of your project. It records the changes you have staged in the repository's history. Each commit has a unique ID (SHA-1 hash), an author, a timestamp, and a commit message.

To commit your staged changes:
```bash
git commit -m "Your descriptive commit message"
```

A good commit message explains *what* changed and *why*.

### Viewing History
To see the history of commits in your repository, use the `git log` command:

```bash
git log
```

This lists the commits in reverse chronological order. You can use flags for more concise output:
```bash
git log --oneline
```

## Undoing changes (reset, checkout, revert)

Everyone makes mistakes. Git provides several ways to undo changes, depending on the state of the change.

### Discarding Local Changes (Before Staging)
If you modified a file but haven't staged it yet, and you want to discard your changes (revert to the last commit):

```bash
git checkout -- filename.txt
```
*Note: In newer Git versions, `git restore filename.txt` is often preferred.*

### Unstaging Files (After Staging)
If you accidentally staged a file that you didn't mean to, you can unstage it:

```bash
git reset HEAD filename.txt
```
*Note: In newer Git versions, `git restore --staged filename.txt` is preferred.*

### Reverting Committed Changes
If you have already committed a change and want to undo it *without* rewriting history (important for public repositories), use `git revert`. This creates a *new* commit that is the exact opposite of the specified commit.

```bash
git revert <commit-hash>
```

### Resetting History
To go back to a previous commit and potentially discard subsequent commits (be careful, this rewrites history):

```bash
git reset --hard <commit-hash>
```
*   `--hard`: Resets the index and working tree. Any changes to tracked files in the working tree since `<commit-hash>` are discarded.
*   `--soft`: Does not touch the index file or the working tree at all (but resets the head to `<commit-hash>`, just like all modes do). This leaves all your changed files "Changes to be committed".
