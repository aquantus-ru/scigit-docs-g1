# Chapter 4 — Remote Repositories & GitHub

## Remotes and Cloning (remote, clone)

So far, we have discussed working locally. To collaborate with others, you need to use remote repositories. A remote is a version of your project that is hosted on the internet or another network.

### Cloning a Repository
To get a copy of an existing remote repository (e.g., from GitHub), you use `git clone`. This downloads the entire history of the project to your local machine.

```bash
git clone https://github.com/username/repository.git
```

### Managing Remotes
If you initialized a local repository with `git init`, you need to connect it to a remote server manually.

```bash
git remote add origin https://github.com/username/repository.git
```
*   `origin` is the conventional shorthand name for the primary remote repository.

To verify your remotes:
```bash
git remote -v
```

## Synchronization (push, pull, fetch)

Once you have a remote set up, you need to sync changes between your local machine and the server.

### Pushing Changes
To send your committed changes to the remote repository:

```bash
git push origin main
```
This uploads your `main` branch to the `origin` remote.

### Fetching Changes
To see what others have worked on without merging it into your work yet, use `git fetch`. This downloads the data from the remote but does not modify your working files.

```bash
git fetch origin
```

### Pulling Changes
To fetch and merge changes in one go, use `git pull`. This updates your current branch with the latest changes from the remote.

```bash
git pull origin main
```
Essentially, `git pull` = `git fetch` + `git merge`.

## The Pull Request (PR) workflow

In professional environments, you rarely push directly to the `main` branch. Instead, you use the Pull Request workflow:

1.  **Branch:** Create a feature branch locally (`git checkout -b new-feature`).
2.  **Commit:** Make changes and commit them.
3.  **Push:** Push your feature branch to GitHub (`git push origin new-feature`).
4.  **Open PR:** On GitHub, open a "Pull Request". This asks the maintainers to review your code and merge it into `main`.
5.  **Review:** Team members review the code, leave comments, and request changes.
6.  **Merge:** Once approved, the PR is merged into the main branch on GitHub.

## Forking and Upstream repositories

### Forking
A "fork" is a personal copy of someone else's repository that lives on your GitHub account. This allows you to freely experiment with changes without affecting the original project. This is common in Open Source development.

### Upstream
When you fork a repo, the original repository is often referred to as "upstream". You want to keep your fork in sync with the original.

1.  Add the upstream remote:
    ```bash
    git remote add upstream https://github.com/original-owner/repo.git
    ```
2.  Fetch changes from upstream:
    ```bash
    git fetch upstream
    ```
3.  Merge upstream changes into your local main:
    ```bash
    git checkout main
    git merge upstream/main
    ```
