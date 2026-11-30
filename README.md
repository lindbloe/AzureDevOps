# Git Version Control & Exercise 1 (`FiresTest`)

This repository contains coursework and exercises focused on local Git version control workflows, file tracking, commit history navigation, and `.gitignore` configuration.

## Overview

In this task, we set up a local Git environment and practiced core version control operations using Node.js (`app.js`) and Visual Studio Code before connecting the project to a remote repository.

### Key Concepts Covered
* **Git Installation & Configuration:** Setting up global user credentials (`user.name` and `user.email`) and configuring VS Code as the default editor.
* **Local Repository Lifecycle:** Initializing a repository (`git init`), staging changes (`git add`), and recording snapshots (`git commit`).
* **Inspecting Changes & History:** Comparing working directory vs. staged changes (`git diff`, `git diff --cached`), viewing commit logs (`git log`), and inspecting past commits (`git checkout` / `git switch`).
* **Ignoring Files:** Creating and tracking a `.gitignore` file to prevent unwanted files (such as `TODO.txt`) from being committed.
* **Remote Repositories:** Understanding distributed version control (`git push`, `git fetch`, `git pull`) and cloning repositories (`git clone`).

---

## Exercise 1 Workflow Summary

1. **Initialize & Configure**
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@novia.fi"
   git init
   ```

2. **Create, Stage & Commit Files**
   ```bash
   # Create app.js with initial code: console.log('hello');
   git status
   git add .
   git commit -m "initial commit"
   ```

3. **Modify, Inspect & Commit Updates**
   ```bash
   # Update app.js to: console.log('Hello world!');
   git diff
   git add .
   git diff --cached
   git commit -m "fixed some spectacular bug"
   ```

4. **Review & Navigate History**
   ```bash
   git log
   git checkout <commit-hash>
   git switch -
   ```

5. **Configure `.gitignore`**
   ```bash
   # Create TODO.txt and add "TODO.txt" inside .gitignore
   git add .gitignore
   git commit -m "Ignore TODO.txt"
   ```

---

## Project Structure

```text
AzureDevOps/
├── FiresTest/
│   ├── app.js          # Sample Node.js script used for commit exercises
│   ├── .gitignore      # Excludes local files like TODO.txt from tracking
│   └── TODO.txt        # Local untracked notes (ignored by Git)
└── README.md           # Project documentation
```

## References & Attribution

This exercise is based on material from:
* *Learning Node.js Development* by Andrew Mead (Chapter 9) — [Microsoft Azure Resources](https://azure.microsoft.com/en-us/resources/learning-node-js-development/)
* *Practical Node.js* by Azat Mardan (Chapter 10) — [GitHub Source](https://github.com/azat-co/practicalnode/blob/master/chapter10/chapter10.md)
* *Pro Git Book (2nd Edition)* by Scott Chacon and Ben Straub — [git-scm.com](https://git-scm.com/book/en/v2)
