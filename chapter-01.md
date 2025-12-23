# Chapter 1 — Core Concepts & Architecture

## Version Control Systems (VCS) fundamentals

Version Control Systems (VCS) are software tools that help software teams manage changes to source code over time. They keep track of every modification to the code in a special kind of database. If a mistake is made, developers can turn back the clock and compare earlier versions of the code to help fix the mistake while minimizing disruption to all team members.

There are two main types of VCS:
1.  **Centralized Version Control Systems (CVCS):** A single server contains all the versioned files, and a number of clients check out files from that central place. Examples include Subversion (SVN) and Perforce.
2.  **Distributed Version Control Systems (DVCS):** Clients don't just check out the latest snapshot of the files; they fully mirror the repository, including its full history. Thus, if any server dies, and these systems were collaborating via that server, any of the client repositories can be copied back up to the server to restore it. Git is a prime example of a DVCS.

## Git vs. GitHub: The distinction

It is common for beginners to confuse Git and GitHub, but they are distinct tools:

*   **Git** is the actual version control system. It is a command-line tool that you install on your local machine to track changes in your code. It works offline and doesn't inherently rely on a central server.
*   **GitHub** is a cloud-based hosting service that lets you manage Git repositories. It adds a web-based graphical interface and collaboration features like pull requests, issue tracking, and project management tools.

Think of Git as the engine of a car, and GitHub as the garage where you park it and show it off to others. Other alternatives to GitHub include GitLab and Bitbucket.

## The Three States: Working Directory, Staging Area, and Repository

Git has three main states that your files can reside in:

1.  **Working Directory:** This is the area where you are currently working. It holds the actual files on your disk. You can modify, delete, or create new files here. These changes are not yet tracked by Git until you tell it to do so.
2.  **Staging Area (Index):** This is an intermediate area where you organize and prepare changes before committing them. You "stage" specific files that you want to include in your next snapshot. This allows you to selectively choose which changes will go into the next commit.
3.  **Repository (HEAD):** This is where Git permanently stores the metadata and object database for your project. When you commit changes from the staging area, they are safely stored here as a new snapshot in history.

The workflow typically looks like this:
*   You modify files in your working directory.
*   You stage the files, adding snapshots of them to your staging area.
*   You do a commit, which takes the files as they are in the staging area and stores that snapshot permanently to your Git directory.

## Installation and Configuration

### Installation

*   **macOS:** You can install Git via Xcode Command Line Tools (`xcode-select --install`) or using Homebrew (`brew install git`).
*   **Windows:** Download the official installer from [git-scm.com](https://git-scm.com) or use a package manager like Winget or Chocolatey.
*   **Linux:** Use your distribution's package manager (e.g., `sudo apt install git` on Ubuntu/Debian or `sudo dnf install git` on Fedora).

### Configuration

After installing Git, you should set your user name and email address. This is important because every Git commit uses this information.

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

You can verify your configuration settings by running:

```bash
git list --global --list
```

You can also set your default editor (e.g., VS Code, Nano, Vim):

```bash
git config --global core.editor "code --wait"
```
