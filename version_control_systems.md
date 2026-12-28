# Version Control Systems (VCS)

## What a VCS does

- **Keeps versions** – saves snapshots of the code over time, so you can go back to any earlier version
- **Tracks changes** – records *who* changed *what*, *where* (which files and lines) and *when*
- **Supports teamwork** – lets several people work on the same code and combine their changes safely

## Two kinds of VCS

### 1. Centralised (e.g. SVN)

- One **central server** holds the repository and its full history
- Each developer has a **working copy** of the files on their own PC
- **Commits go straight to the server**; checkouts come from the server
- Problems:
  - Needs a **network connection** to commit, check out or see history
  - **Single point of failure** – if the server is down, nobody can commit; if it's lost, the history may be lost
  - Harder to manage as projects and teams grow

### 2. Distributed (e.g. Git)

- Every developer has a **full copy of the repository**, including all history, on their own machine
- Work happens locally: **commits, branches and history need no network**
- A **remote repository** (e.g. on GitHub) is the shared copy the team agrees on
- **Push** sends your local commits to the remote; **pull** brings others' commits down to you
- **Branches** are separate lines of work (e.g. a new feature) that can later be merged back
- Advantages:
  - Work offline; only push and pull need a network
  - **No single point of failure** – every clone is a full backup
  - Fast, because most operations are local

## How changes move in Git

```mermaid
flowchart LR
  A["Working Directory<br/>(Uncommitted File)"] -->|add| B["Staging / Index<br/>(Staged File)"]
  B -->|commit| C["Git Local Repo<br/>(Committed File)"]
  C -->|push| D["GitHub Repo<br/>(Remote File)"]
  D -->|clone / pull| C
```
## Glossary

- **Repository (repo)** – the project folder plus its complete history of changes, stored in a hidden `.git` folder
- **Working directory / workspace** – the actual files you see and edit on your computer
- **Staging area** – where you collect the changes you want in your next commit (`git add`)
- **Commit** – a saved snapshot of staged changes, with a message, author and time (`git commit -m "message"`)
- **Branch** – an independent line of work; `main` is usually the main one
- **Checkout / switch** – move to another branch or version (`git switch <branch>`; the older command is `git checkout`)
- **Merge** – combine the changes from one branch into another
- **Clone** – copy a remote repository to your machine for the first time (`git clone <url>`)
- **Push** – upload your local commits to the remote repo (`git push`)
- **Pull** – download and merge new commits from the remote repo (`git pull`)
- **Remote** – a copy of the repo hosted elsewhere, usually named `origin`
- **VCS server / hosting service** – where remote repos live, e.g. GitHub, GitLab, Bitbucket
  - Note: **Git** is the tool; **GitHub** is a website that hosts Git repositories

## Everyday commands

| Command | What it does |
| --- | --- |
| `git init` | Start a new repo in the current folder |
| `git clone <url>` | Copy a remote repo to your machine |
| `git status` | Show what has changed and what is staged |
| `git add <file>` / `git add .` | Stage one file / all changes |
| `git commit -m "message"` | Save staged changes as a commit |
| `git log --oneline` | List past commits |
| `git switch -c <name>` | Create a new branch and move to it |
| `git push` / `git pull` | Send / fetch commits to / from the remote |
