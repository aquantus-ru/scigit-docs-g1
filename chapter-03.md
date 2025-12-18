# Chapter 3 — Branching & Merging

## The philosophy of branching

One of Git's strongest features is its lightweight branching capabilities. A branch in Git represents an independent line of development.

*   **Main (or Master) Branch:** The default branch where the "production-ready" code usually lives.
*   **Feature Branches:** Developers create these to work on new features or bug fixes isolated from the main codebase.

Branching allows teams to work on multiple features simultaneously without interfering with each other's work or the stable version of the project. Because Git branches are just pointers to specific commits, creating and switching between them is almost instantaneous.

## Creating and navigating branches (branch, switch, checkout)

### Creating a Branch
To create a new branch, you use the `git branch` command followed by the name of the branch.

```bash
git branch feature-login
```
This creates the branch but does not switch to it.

### Switching Branches
To switch to an existing branch, you can use `git checkout`:

```bash
git checkout feature-login
```
Or, in newer Git versions, the clearer command:
```bash
git switch feature-login
```

### Creating and Switching
You can do both in one step:
```bash
git checkout -b feature-login
```
Or:
```bash
git switch -c feature-login
```

## Merging strategies (merge, Fast-forward vs. Recursive)

Once you have finished working on a feature branch, you need to bring those changes back into the main branch. This process is called **merging**.

First, switch to the branch you want to merge *into* (e.g., `main`):
```bash
git checkout main
```
Then, run the merge command:
```bash
git merge feature-login
```

### Fast-forward Merge
If no other commits have been made to the `main` branch since you created `feature-login`, Git simply moves the `main` pointer forward to the tip of `feature-login`. This is a "fast-forward" merge. It's linear and clean.

### Recursive (Three-way) Merge
If the `main` branch has progressed (new commits were added) while you were working on `feature-login`, Git cannot just fast-forward. It must perform a three-way merge: using the two branch tips and their common ancestor. Git creates a new "merge commit" that ties the two histories together.

## Resolving Merge Conflicts

Sometimes, Git cannot automatically merge branches. This usually happens if the same part of the same file was modified differently in both branches. Git will pause the merge and report a "Merge Conflict".

1.  **Identify Conflicts:** Git will mark the conflicted files. You can see them with `git status`.
2.  **Open Files:** Open the conflicted files in your editor. You will see markers like:
    ```
    <<<<<<< HEAD
    code from main branch
    =======
    code from feature branch
    >>>>>>> feature-login
    ```
3.  **Resolve:** Manually edit the file to keep the code you want and remove the markers.
4.  **Stage and Commit:** After resolving all conflicts, stage the files (`git add`) and create a commit to finalize the merge.

```bash
git add conflicted-file.txt
git commit
```
Git will provide a default merge message, which you can accept.
