# Git & GitHub Fundamentals - Complete Guide

## Table of Contents
1. [What is Git?](#what-is-git)
2. [Git vs GitHub](#git-vs-github)
3. [Initial Setup](#initial-setup)
4. [Basic Git Workflow](#basic-git-workflow)
5. [Working with GitHub](#working-with-github)
6. [Branching Strategy](#branching-strategy)
7. [Common Commands Reference](#common-commands-reference)

---

## 1. What is Git?

**Git** is a distributed version control system that tracks changes in your code over time. 

### Why Use Git?

| Benefit | Description | Example |
|---------|-------------|---------|
| **Version History** | Save snapshots of your code at any point | Revert to yesterday's working code |
| **Collaboration** | Multiple developers work on same project | Team of 5 working on different features |
| **Backup** | Code is never lost | Computer crashes, code is safe on GitHub |
| **Experimentation** | Try new features safely | Create branch to test new design |

### Real-World Analogy
Think of Git like **"Track Changes"** in Microsoft Word, but much more powerful:
- Every save is documented
- You can go back to any previous version
- Multiple people can edit simultaneously
- Changes can be merged intelligently

---

## 2. Git vs GitHub

### Understanding the Difference

```
┌─────────────────────────────────────────────────────────┐
│                    YOUR COMPUTER                        │
│  ┌──────────────────────────────────────────┐          │
│  │           Git (Local)                    │          │
│  │  • Tracks changes                        │          │
│  │  • Creates commits                       │          │
│  │  • Manages branches                      │          │
│  └──────────────────────────────────────────┘          │
└─────────────────────────────────────────────────────────┘
                         ↕ (push/pull)
┌─────────────────────────────────────────────────────────┐
│                    CLOUD (Internet)                     │
│  ┌──────────────────────────────────────────┐          │
│  │         GitHub (Remote)                  │          │
│  │  • Stores repositories online            │          │
│  │  • Enables collaboration                 │          │
│  │  • Provides backup                       │          │
│  │  • Hosts project websites                │          │
│  └──────────────────────────────────────────┘          │
└─────────────────────────────────────────────────────────┘
```

### Comparison Table

| Feature | Git | GitHub |
|---------|-----|--------|
| **Type** | Software/Tool | Website/Service |
| **Location** | Your computer | Cloud (Internet) |
| **Works Offline? ** | ✅ Yes | ❌ No (needs internet) |
| **Purpose** | Version control | Code hosting & collaboration |
| **Created By** | Linus Torvalds (2005) | GitHub Inc.  (2008) |
| **Alternatives** | Mercurial, SVN | GitLab, Bitbucket |

---

## 3. Initial Setup

### Step 1: Install Git

**Check if Git is installed:**
```bash
git --version
```

**Expected output:**
```
git version 2.39.0
```

**If not installed:**
- **Windows:** Download from [git-scm. com](https://git-scm.com)
- **Mac:** `brew install git` or comes with Xcode
- **Linux:** `sudo apt install git`

---

### Step 2: Configure Git (One-Time Setup)

Set your identity (appears in every commit):

```bash
# Set your name
git config --global user.name "John Doe"

# Set your email (use same email as GitHub account)
git config --global user. email "john.doe@example. com"

# Set default branch name to 'main'
git config --global init.defaultBranch main

# Enable colored output
git config --global color. ui auto
```

**Verify your configuration:**
```bash
git config --list
```

**Expected output:**
```
user.name=John Doe
user.email=john.doe@example.com
init.defaultbranch=main
color.ui=auto
```

---

### Step 3: Initialize Your First Repository

Navigate to your project folder: 

```bash
# Create project directory
mkdir my-first-project
cd my-first-project

# Initialize Git repository
git init
```

**What happens? **
- Creates hidden `.git` folder (stores all version history)
- Your folder is now a Git repository

**Check status:**
```bash
git status
```

**Output:**
```
On branch main
No commits yet
nothing to commit (create/copy files and use "git add" to track)
```

---

### Step 4: Create . gitignore File

**Purpose:** Tell Git which files/folders to ignore

Create `.gitignore` file:

```bash
# For Python projects
__pycache__/
*.pyc
*.pyo
. venv/
venv/
env/
.env

# IDE files
.vscode/
. idea/
*. swp

# OS files
.DS_Store
Thumbs.db

# Dependencies
node_modules/
package-lock.json

# Build outputs
dist/
build/
*. log
```

**Why ignore files?**
- **Large files:** `node_modules/` can have thousands of files
- **Sensitive data:** `.env` files contain passwords
- **Generated files:** `__pycache__/` can be recreated
- **Personal settings:** `.vscode/` varies per developer

---

## 4. Basic Git Workflow

### The Three States of Git

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│   Working    │      │   Staging    │      │  Repository  │
│  Directory   │─────▶│     Area     │─────▶│   (Commit)   │
│              │ add  │  (Index)     │commit│              │
└──────────────┘      └──────────────┘      └──────────────┘
 Files you edit      Files ready to        Permanent
                     be committed          snapshot
```

---

### Step-by-Step Workflow

#### 1️⃣ Create/Modify Files

```bash
# Create a new file
echo "# My First Project" > README.md
echo "print('Hello, Git!')" > main.py
```

#### 2️⃣ Check Status

```bash
git status
```

**Output:**
```
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
        main.py

nothing added to commit but untracked files present
```

**Understanding the output:**
- **Untracked files:** Git sees them but isn't tracking changes
- **Red color:** Files not staged

---

#### 3️⃣ Stage Changes

**Stage specific files:**
```bash
git add README.md
git add main.py
```

**Stage all files:**
```bash
git add .
# or
git add -A
```

**Check status again:**
```bash
git status
```

**Output:**
```
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   README.md
        new file:   main. py
```

**Green color:** Files are staged and ready to commit

---

#### 4️⃣ Commit Changes

**Create a commit (permanent snapshot):**
```bash
git commit -m "Initial commit: Add README and main.py"
```

**Output:**
```
[main (root-commit) a1b2c3d] Initial commit: Add README and main.py
 2 files changed, 2 insertions(+)
 create mode 100644 README.md
 create mode 100644 main.py
```

**Commit message best practices:**
- ✅ **Good:** "Add user authentication feature"
- ✅ **Good:** "Fix bug in login validation"
- ✅ **Good:** "Update README with installation steps"
- ❌ **Bad:** "Update"
- ❌ **Bad:** "Fixed stuff"
- ❌ **Bad:** "asdfasdf"

---

#### 5️⃣ View Commit History

```bash
git log
```

**Output:**
```
commit a1b2c3d4e5f6g7h8i9j0 (HEAD -> main)
Author: John Doe <john.doe@example.com>
Date:   Wed Jan 8 10:30:00 2026 +0530

    Initial commit: Add README and main.py
```

**Shorter version:**
```bash
git log --oneline
```

**Output:**
```
a1b2c3d Initial commit: Add README and main.py
```

---

## 5. Working with GitHub

### Step 1: Create GitHub Account

1. Go to [github.com](https://github.com)
2. Sign up with email
3. Verify email address

---

### Step 2: SSH Setup (Recommended Method)

**Why SSH?**
- ✅ More secure than passwords
- ✅ No need to enter password every time
- ✅ Industry standard

#### 2. 1 Generate SSH Key

```bash
# Generate new SSH key (use your GitHub email)
ssh-keygen -t ed25519 -C "your_email@example.com"
```

**Prompts:**
```
Enter file in which to save the key (/home/user/.ssh/id_ed25519): 
[Press Enter]

Enter passphrase (empty for no passphrase): 
[Press Enter or type password]
```

---

#### 2.2 Start SSH Agent

```bash
# Start the SSH agent
eval "$(ssh-agent -s)"
```

**Output:**
```
Agent pid 12345
```

```bash
# Add your SSH key to the agent
ssh-add ~/.ssh/id_ed25519
```

---

#### 2.3 Copy SSH Public Key

**Linux/Mac:**
```bash
cat ~/.ssh/id_ed25519.pub
```

**Windows (Git Bash):**
```bash
clip < ~/.ssh/id_ed25519.pub
```

**Output (copy this):**
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAbCdEfGhIjKlMnOpQrStUvWxYz your_email@example.com
```

---

#### 2.4 Add SSH Key to GitHub

1. Go to GitHub → **Settings** (click your profile picture)
2. Click **SSH and GPG keys** (left sidebar)
3. Click **New SSH key** (green button)
4. Fill in:
   - **Title:** "My Laptop" or "Work Computer"
   - **Key:** Paste the public key
5. Click **Add SSH key**

---

#### 2.5 Test SSH Connection

```bash
ssh -T git@github.com
```

**First time prompt:**
```
Are you sure you want to continue connecting (yes/no)? 
```
Type **yes**

**Success message:**
```
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

---

### Step 3: Create Repository on GitHub

1. Click **+** icon (top right) → **New repository**
2. Fill in:
   - **Repository name:** `backend-course`
   - **Description:** "Learning backend development"
   - **Public** or **Private**
   - ❌ **Don't** check "Initialize with README" (we already have local code)
3. Click **Create repository**

---

### Step 4: Connect Local Repository to GitHub

**Copy the SSH URL from GitHub:**
```
git@github.com:your-username/backend-course.git
```

**Add remote connection:**
```bash
git remote add origin git@github.com:your-username/backend-course.git
```

**Verify connection:**
```bash
git remote -v
```

**Output:**
```
origin  git@github.com:your-username/backend-course.git (fetch)
origin  git@github.com:your-username/backend-course.git (push)
```

---

### Step 5: Push Code to GitHub

**Push your code:**
```bash
# Rename branch to 'main' (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

**Output:**
```
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Writing objects: 100% (3/3), 245 bytes | 245.00 KiB/s, done. 
Total 3 (delta 0), reused 0 (delta 0)
To github.com:your-username/backend-course.git
 * [new branch]      main -> main
Branch 'main' set up to track remote branch 'main' from 'origin'.
```

**What does `-u` do?**
- Links your local `main` branch to remote `main`
- Next time, just use `git push`

---

### Step 6: Future Updates

**Workflow for daily updates:**

```bash
# 1. Make changes to your files
echo "New feature" >> main.py

# 2. Check what changed
git status

# 3. Stage changes
git add -A

# 4. Commit changes
git commit -m "Add new feature to main.py"

# 5. Push to GitHub
git push
```

---

## 6. Branching Strategy

### What are Branches?

**Analogy:** Think of branches like parallel universes: 
- `main` branch = Production (live website)
- `feature/login` branch = Testing new login system
- `bugfix/navbar` branch = Fixing broken navigation

```
main:         A---B---C---F---G
                  \       /
feature/login:      D-----E
```

- **A, B, C:** Commits on main branch
- **D, E:** Commits on feature branch
- **F:** Merge feature into main

---

### Working with Branches

#### Create New Branch

```bash
# Create and switch to new branch
git checkout -b feature/week1
```

**Equivalent to:**
```bash
git branch feature/week1      # Create branch
git checkout feature/week1    # Switch to branch
```

#### List All Branches

```bash
git branch
```

**Output:**
```
* feature/week1
  main
```
(**`*`** shows current branch)

---

#### Make Changes on Branch

```bash
# Create new file
echo "Week 1 content" > week1.py

# Stage and commit
git add week1.py
git commit -m "Add Week 1 exercises"

# Push branch to GitHub
git push -u origin feature/week1
```

---

#### Switch Between Branches

```bash
# Switch to main
git checkout main

# Switch back to feature
git checkout feature/week1
```

---

#### Merge Branch into Main

```bash
# Switch to main branch
git checkout main

# Merge feature branch
git merge feature/week1
```

**Output:**
```
Updating a1b2c3d..e4f5g6h
Fast-forward
 week1.py | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 week1.py
```

#### Push Merged Code

```bash
git push
```

---

#### Delete Branch (After Merging)

```bash
# Delete local branch
git branch -d feature/week1

# Delete remote branch
git push origin --delete feature/week1
```

---

### Branch Naming Conventions

| Type | Example | Purpose |
|------|---------|---------|
| **feature/** | `feature/user-login` | New features |
| **bugfix/** | `bugfix/broken-link` | Bug fixes |
| **hotfix/** | `hotfix/security-patch` | Urgent fixes |
| **docs/** | `docs/update-readme` | Documentation |
| **test/** | `test/add-unit-tests` | Testing |

---

## 7. Common Commands Reference

### Repository Setup

```bash
# Initialize new repository
git init

# Clone existing repository
git clone git@github.com:username/repo.git

# Clone to specific folder
git clone git@github.com:username/repo.git my-folder
```

---

### Basic Workflow

```bash
# Check status
git status

# Stage files
git add filename. txt          # Single file
git add .                      # All files in current directory
git add -A                    # All files in repository

# Commit changes
git commit -m "Your message"

# Stage and commit in one command
git commit -am "Your message"  # Only for modified files (not new files)
```

---

### Viewing History

```bash
# View commit history
git log

# Compact view
git log --oneline

# Show last 5 commits
git log -5

# Show commits with file changes
git log --stat

# Visual graph of branches
git log --oneline --graph --all
```

---

### Branching

```bash
# List branches
git branch

# Create branch
git branch branch-name

# Create and switch to branch
git checkout -b branch-name

# Switch branch
git checkout branch-name

# Merge branch
git merge branch-name

# Delete branch
git branch -d branch-name
```

---

### Remote Operations

```bash
# Add remote
git remote add origin git@github.com:username/repo.git

# View remotes
git remote -v

# Push to remote
git push origin main

# Push and set upstream
git push -u origin main

# Pull changes from remote
git pull

# Fetch changes (doesn't merge)
git fetch
```

---

### Undoing Changes

```bash
# Discard changes in working directory
git restore filename.txt

# Unstage file (keep changes)
git restore --staged filename.txt

# Amend last commit
git commit --amend -m "New message"

# Reset to previous commit (keep changes)
git reset --soft HEAD~1

# Reset to previous commit (discard changes)
git reset --hard HEAD~1
```

---

### Advanced Commands

```bash
# Show changes before staging
git diff

# Show staged changes
git diff --staged

# Show remote repository info
git remote show origin

# Update local list of remote branches
git fetch --prune

# Stash changes temporarily
git stash
git stash pop               # Apply stashed changes

# View stash list
git stash list
```

---

## 8. Common Scenarios & Solutions

### Scenario 1: Made Changes to Wrong Branch

**Problem:** You made commits on `main` instead of a feature branch

**Solution:**
```bash
# Create new branch (keeps commits)
git branch feature/fix

# Switch to new branch
git checkout feature/fix

# Go back to main
git checkout main

# Reset main to origin
git reset --hard origin/main
```

---

### Scenario 2: Need to Update Branch with Main

**Problem:** Your feature branch is behind `main`

**Solution:**
```bash
# Switch to your feature branch
git checkout feature/my-feature

# Update from main
git merge main

# Or use rebase (cleaner history)
git rebase main
```

---

### Scenario 3: Merge Conflict

**Problem:** Git can't automatically merge changes

**What it looks like:**
```python
<<<<<<< HEAD
print("Hello from main")
=======
print("Hello from feature")
>>>>>>> feature/my-feature
```

**Solution:**
1. Open file in editor
2. Choose which version to keep (or combine them)
3. Remove conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`)
4. Stage and commit: 
```bash
git add filename.py
git commit -m "Resolve merge conflict"
```

---

### Scenario 4: Accidentally Committed Sensitive Data

**Problem:** Committed `.env` file with passwords

**Immediate action:**
```bash
# Remove from Git (keep local file)
git rm --cached .env

# Add to .gitignore
echo ". env" >> .gitignore

# Commit
git add .gitignore
git commit -m "Remove .env from tracking"
git push
```

**⚠️ Important:** If already pushed, the data is in history.  You need to:
1. Rotate/change all passwords immediately
2. Use tools like `git filter-repo` to remove from history

---

## 9. Best Practices

### ✅ Do's

1. **Commit often:** Small, logical commits are better than large ones
2. **Write clear messages:** Future you will thank you
3. **Use branches:** Never work directly on `main`
4. **Pull before push:** Avoid conflicts
5. **Review before commit:** Use `git status` and `git diff`
6. **Use . gitignore:** Don't commit generated or sensitive files

### ❌ Don'ts

1. **Don't commit large files:** Use Git LFS for files > 50MB
2. **Don't commit secrets:** No passwords, API keys, tokens
3. **Don't force push:** `git push --force` can destroy team's work
4. **Don't ignore conflicts:** Resolve them properly
5. **Don't commit commented code:** Delete it (Git keeps history)

---

## 10. Troubleshooting

### Git commands not working?

```bash
# Check Git installation
git --version

# Reinstall or update Git if needed
```

### SSH authentication failing?

```bash
# Test SSH connection
ssh -T git@github.com

# If fails, regenerate SSH key (see Step 2)
```

### "Permission denied" error?

```bash
# Check SSH key is added
ssh-add -l

# If empty, add key
ssh-add ~/.ssh/id_ed25519
```

### Can't push to GitHub?

```bash
# Check remote URL
git remote -v

# If HTTPS instead of SSH, change it: 
git remote set-url origin git@github.com:username/repo.git
```

### Merge conflicts?

1. Don't panic! 
2. Open conflicted files
3. Look for `<<<<<<<` markers
4. Edit file to keep what you want
5. Remove all markers
6. `git add` and `git commit`

---

## 11. Next Steps

### Beginner → Intermediate

- Learn about **Git rebase**
- Understand **Git stash**
- Practice **resolving conflicts**
- Learn **GitHub Pull Requests**
- Explore **Git hooks**

### Resources

- **Official Git Documentation:** [git-scm.com/doc](https://git-scm.com/doc)
- **GitHub Guides:** [guides.github.com](https://guides.github.com)
- **Interactive Learning:** [learngitbranching.js.org](https://learngitbranching.js. org)
- **Git Cheatsheet:** [education.github.com/git-cheat-sheet](https://education.github.com/git-cheat-sheet-education.pdf)

---

## 12. Quick Reference Cheatsheet

```bash
# SETUP
git config --global user.name "Your Name"
git config --global user. email "your@email.com"

# CREATE
git init                              # Initialize repository
git clone <url>                       # Clone repository

# BASIC WORKFLOW
git status                            # Check status
git add <file>                        # Stage file
git add .                             # Stage all files
git commit -m "message"               # Commit changes
git push                              # Push to remote
git pull                              # Pull from remote

# BRANCHING
git branch                            # List branches
git branch <name>                     # Create branch
git checkout <name>                   # Switch branch
git checkout -b <name>                # Create and switch
git merge <branch>                    # Merge branch
git branch -d <name>                  # Delete branch

# HISTORY
git log                               # View history
git log --oneline                     # Compact history
git diff                              # View changes

# UNDO
git restore <file>                    # Discard changes
git restore --staged <file>           # Unstage file
git reset --soft HEAD~1               # Undo last commit

# REMOTE
git remote add origin <url>           # Add remote
git remote -v                         # View remotes
git push -u origin main               # Push and set upstream
```

---

## Summary

**Git Workflow in 5 Steps:**

1. **Make changes** to your files
2. **Stage** with `git add`
3. **Commit** with `git commit -m "message"`
4. **Push** to GitHub with `git push`
5. **Repeat**

**Remember:**
- Git = Local version control
- GitHub = Remote hosting
- Branches = Parallel development
- Commits = Snapshots in time

---

## Practice Exercise

**Try this workflow:**

1. Create a new folder called `git-practice`
2. Initialize Git:  `git init`
3. Create a file: `echo "Hello Git" > hello.txt`
4. Stage:  `git add hello.txt`
5. Commit: `git commit -m "Add hello.txt"`
6. Create a GitHub repository
7. Connect:  `git remote add origin <your-repo-url>`
8. Push: `git push -u origin main`

**Congratulations! You've completed your first Git workflow!  🎉**

---

**Questions?  Issues?**
- Check [GitHub Docs](https://docs.github.com)
- Ask on [Stack Overflow](https://stackoverflow.com/questions/tagged/git)
- Practice makes perfect! 

---

*Last Updated: January 2026*
*Author: Your Name*
*Course: Backend Development Fundamentals*