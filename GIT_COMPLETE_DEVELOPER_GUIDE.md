# Git Complete Developer Guide
## Version Control, Real-World Engineering, Failure Scenarios & Professional Workflows

**Document Type:** Technical Learning & Engineering Reference  
**Topic:** Git and GitHub  
**Level:** Beginner to Professional  
**Purpose:** Understand how Git works, why developers depend on it, and how to use it safely throughout the Software Development Lifecycle.

---

# Table of Contents

1. Introduction to Version Control
2. What Is Git?
3. Git vs GitHub
4. How Git Works Internally
5. Git Architecture and Workflow
6. Git's Role in the Software Development Lifecycle
7. Branching and Merging Strategies
8. Best-Case Real-World Scenarios
9. Worst-Case Real-World Scenarios
10. Git Commands: Practical Reference
11. Merge Conflicts and Resolution
12. Recovery and Disaster Management
13. Git in Team Collaboration
14. Git and CI/CD
15. Git Security and Best Practices
16. Professional Git Workflow
17. Practical Case Studies
18. Interview Preparation
19. Hands-On Exercises
20. Glossary
21. References

---

# 1. Introduction to Version Control

Software development is not just about writing code. Developers continuously modify existing code, introduce new features, fix bugs, test functionality, and release updates.

Consider a project developed over six months.

During this period:

- Hundreds of files may be created.
- Thousands of lines of code may change.
- Multiple developers may work simultaneously.
- New features may break existing functionality.
- Earlier versions may need to be recovered.

Without a proper version control system, managing these changes becomes difficult.

This is why Version Control Systems (VCS) are important.

## What is Version Control?

Version control is a system that records changes made to files over time.

It allows developers to:

- Track modifications.
- Compare different versions.
- Restore earlier versions.
- Collaborate with other developers.
- Maintain project history.
- Manage multiple development branches.

## Types of Version Control Systems

| Type | Description | Example |
|---|---|---|
| Local VCS | Tracks changes on one computer | RCS |
| Centralized VCS | Uses a central server | SVN |
| Distributed VCS | Every clone contains repository history | Git |

Git is a Distributed Version Control System (DVCS).

---

# 2. What Is Git?

Git is a free, open-source, distributed version control system designed to track changes in source code and other files.

It was originally created by Linus Torvalds in 2005.

Git helps developers manage project history without depending on a central server for everyday version control operations.

## Why Do Developers Use Git?

| Problem | How Git Helps |
|---|---|
| Accidental code changes | Recover earlier committed versions |
| Multiple developers | Integrate work through branches and merges |
| New features | Develop independently |
| Bugs | Identify changes through history |
| Project tracking | Maintain commit records |
| Collaboration | Share changes with remote repositories |
| Releases | Create version tags |

**Important:** Git tracks committed history. Uncommitted changes are not automatically protected by Git history.

---

# 3. Git vs GitHub

Git and GitHub are related, but they are not the same thing.

| Git | GitHub |
|---|---|
| Version control software | Online repository hosting platform |
| Works locally | Provides remote hosting |
| Tracks file history | Stores hosted Git repositories |
| Manages commits | Supports Pull Requests |
| Supports branches | Supports code reviews |
| Handles merging | Supports team collaboration |

Other Git hosting platforms include GitLab and Bitbucket.

## Simple Architecture

```mermaid
flowchart TD
    A[Developer] --> B[Git on Local Computer]
    B --> C[Local Repository]
    C --> D[GitHub Remote Repository]
    D --> E[Other Developers]
    E --> F[Their Local Repositories]
```

**Remember:**

Git is the version control system. GitHub is a platform that hosts Git repositories and provides collaboration features.

---

# 4. How Git Works Internally

Understanding Git's internal workflow is important for professional development.

Git maintains four important areas:

1. Working Directory
2. Staging Area
3. Local Repository
4. Remote Repository

## Git Internal Workflow

```mermaid
flowchart TD
    A[Working Directory] -->|git add| B[Staging Area]
    B -->|git commit| C[Local Repository]
    C -->|git push| D[Remote Repository]
    D -->|git fetch / pull| C
    C -->|git checkout / switch / restore| A
```

## 4.1 Working Directory

This is where developers create and modify project files.

Example:

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello Git";
    return 0;
}
```

## 4.2 Staging Area

The staging area contains changes selected for the next commit.

Command:

```bash
git add .
```

You can also stage one file:

```bash
git add main.cpp
```

## 4.3 Local Repository

The local repository stores committed project history.

Command:

```bash
git commit -m "Add initial C++ program"
```

A commit records a snapshot of the staged changes.

## 4.4 Remote Repository

A remote repository is a version of your repository hosted elsewhere, commonly on GitHub.

Command:

```bash
git push origin main
```

This sends your local commits to the remote branch.

**Important:** A commit and a push are different operations. A successful local commit does not automatically upload anything to GitHub.

---

# 5. Git's Role in the Software Development Lifecycle

Git plays an important role throughout the Software Development Lifecycle (SDLC).

```mermaid
flowchart TD
    A[Requirement Analysis] --> B[Project Planning]
    B --> C[Repository Initialization]
    C --> D[Development]
    D --> E[Version Control]
    E --> F[Code Review]
    F --> G[Testing]
    G --> H{Tests Passed?}
    H -->|No| I[Bug Fixing]
    I --> D
    H -->|Yes| J[Merge to Main]
    J --> K[Deployment]
    K --> L[Maintenance]
    L --> D
```

## Git Responsibilities at Each Phase

| SDLC Phase | Git Contribution |
|---|---|
| Planning | Repository initialization |
| Development | Change tracking |
| Feature Development | Branch management |
| Collaboration | Sharing changes |
| Code Review | Pull Requests |
| Testing | Integrating tested code |
| Deployment | Version tags and release history |
| Maintenance | Bug fixes and recovery |

## Example

Imagine developing a College Management System.

Features:

- Student Registration
- Attendance Management
- Fee Management
- Authentication
- Report Generation

Each feature can be developed in an independent branch and integrated after review.

This reduces unnecessary interference between developers.

---

# 6. Branching and Merging Strategies

A branch is an independent line of development.

The main purpose of branching is to allow developers to work on different features without directly disturbing the stable development branch.

## Example Branch Structure

```mermaid
gitGraph
    commit id: "Initial Project"
    branch feature-login
    checkout feature-login
    commit id: "Login UI"
    commit id: "Authentication"
    checkout main
    branch feature-payment
    checkout feature-payment
    commit id: "Payment Integration"
    checkout main
    merge feature-login
    merge feature-payment
    commit id: "Release v1.0"
```

## Common Branch Types

| Branch | Purpose |
|---|---|
| main | Stable project history |
| develop | Shared integration branch, when used |
| feature/* | New functionality |
| bugfix/* | Bug corrections |
| hotfix/* | Urgent production fixes |
| release/* | Release preparation |

Not every project needs all these branches. A small project may use only main and feature branches.

## Create a Branch

```bash
git branch feature-login
```

## Switch Branch

```bash
git switch feature-login
```

## Create and Switch Together

```bash
git switch -c feature-login
```

## Merge a Branch

First switch to the target branch:

```bash
git switch main
```

Then merge:

```bash
git merge feature-login
```

## Push a Feature Branch

```bash
git push -u origin feature-login
```

---

# 7. Best-Case Real-World Scenarios

Best-case scenarios demonstrate how Git improves software development when used correctly.

## Case Study 1: Multiple Developers Working Together

**Scenario:** Three developers are building a College Management System.

| Developer | Responsibility |
|---|---|
| Developer A | Student Registration |
| Developer B | Attendance |
| Developer C | Fee Management |

Each developer creates an independent branch.

```mermaid
flowchart TD
    A[Main Branch] --> B[Developer A: Registration]
    A --> C[Developer B: Attendance]
    A --> D[Developer C: Fee Management]
    B --> E[Pull Request]
    C --> F[Pull Request]
    D --> G[Pull Request]
    E --> H[Code Review]
    F --> H
    G --> H
    H --> I[Testing]
    I --> J[Merge into Main]
```

**Benefits:**

- Independent development.
- Better collaboration.
- Reduced interference.
- Easier code review.
- Clear project history.

## Case Study 2: Successful Bug Recovery

**Scenario:** A developer introduces a bug in the latest release.

Earlier committed code was working correctly.

The developer examines the history:

```bash
git log --oneline
```

After identifying the problematic commit:

```bash
git revert COMMIT_ID
```

Git creates a new commit that reverses the changes.

**Benefits:**

- Previous changes remain in history.
- Shared history is not rewritten.
- Recovery is traceable.

## Case Study 3: Safe Feature Development

A developer wants to introduce a new payment system.

Instead of changing the stable branch:

```bash
git switch -c feature/payment
```

The developer implements the feature, tests it, pushes the branch, and opens a Pull Request.

The feature is merged only after review and testing.

**Result:** The stable branch remains unaffected during feature development.

---

# 8. Worst-Case Real-World Scenarios

Git is powerful, but incorrect commands and poor practices can create serious problems.

## Case Study 1: Accidental Force Push

**Scenario:**

Developer A pushes important commits to GitHub.

Developer B has an outdated local branch and executes:

```bash
git push --force origin main
```

This can overwrite remote branch history and make commits unreachable from the branch.

**Safer approach:**

```bash
git fetch origin
git pull --rebase origin main
```

Resolve conflicts if required, test the result, and push normally.

If rewriting history is intentionally required, coordinate with the team and understand the consequences before using:

```bash
git push --force-with-lease origin branch-name
```

Even force-with-lease is not a substitute for coordination and backups.

## Case Study 2: Merge Conflicts

Two developers modify the same section of a file.

Developer A:

```cpp
int total = 100;
```

Developer B:

```cpp
int total = 200;
```

Git may produce:

```cpp
<<<<<<< HEAD
int total = 100;
=======
int total = 200;
>>>>>>> feature-branch
```

Git cannot determine which business logic is correct.

The developer must review the changes and select the appropriate implementation.

## Case Study 3: Accidentally Committing Secrets

A developer commits:

```python
API_KEY = "example-secret"
DATABASE_PASSWORD = "example-password"
```

The repository is public.

Deleting the file in a later commit does not guarantee that the secret has disappeared from repository history.

**Correct response:**

1. Revoke the exposed credential.
2. Generate a replacement.
3. Move secrets into environment variables or a secret manager.
4. Remove the secret from repository history if necessary.
5. Review repository access and exposure.

## Case Study 4: Losing Uncommitted Work

A developer modifies multiple files but never commits them.

Then the developer runs a destructive reset or removes the working directory.

Git cannot guarantee recovery of uncommitted work.

**Prevention:**

- Commit meaningful changes regularly.
- Push important commits.
- Use backups.
- Use `git stash` for temporary work.

## Case Study 5: Pushing to the Wrong Branch

A developer intends to update a feature branch but pushes to main.

Potential consequences:

- Unreviewed code enters the stable branch.
- Bugs may reach production.
- Other developers may receive incomplete functionality.

**Prevention:**

Check the active branch before committing or pushing:

```bash
git branch --show-current
git status
```

## Case Study 6: Forgetting to Push

A developer commits changes locally and assumes they are available to the team.

However, the changes are not on GitHub until pushed.

Check commits that exist locally but not on the remote branch:

```bash
git log origin/main..main --oneline
```

If the commits are ready:

```bash
git push origin main
```

## Worst-Case Summary

| Mistake | Possible Impact | Prevention |
|---|---|---|
| Force push | Remote history overwritten | Avoid unnecessary history rewriting |
| No commits | Difficult recovery | Commit regularly |
| Exposed secrets | Security breach | Use secret management |
| Wrong branch | Incorrect integration | Check active branch |
| Poor merging | Introduced bugs | Review and test |
| No remote backup | Limited recovery | Push important work |
| No code review | Defects reach production | Use Pull Requests |

---

# 9. Git Commands: Practical Reference

## 9.1 Initial Setup

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"

git init
git clone REPOSITORY_URL
```

## 9.2 Check Repository Status

```bash
git status
git branch
git remote -v
git log --oneline
```

## 9.3 Add and Commit

```bash
git add .
git commit -m "Add new feature"
```

Stage a particular file:

```bash
git add main.cpp
```

## 9.4 Push and Pull

```bash
git fetch origin
git pull origin main
git push origin main
```

Difference:

| Command | Meaning |
|---|---|
| fetch | Downloads remote updates without integrating them |
| pull | Fetches and integrates remote updates |
| push | Uploads local commits to the remote repository |

## 9.5 Branch Management

```bash
git branch
git switch main
git switch -c feature-name
git branch -d feature-name
```

## 9.6 View History

```bash
git log
git log --oneline
git log --graph --oneline --all
git show COMMIT_ID
```

## 9.7 Compare Changes

```bash
git diff
git diff --staged
```

## 9.8 Temporarily Save Changes

```bash
git stash
git stash list
git stash pop
```

## 9.9 Undo Changes

```bash
git restore filename.cpp
git restore --staged filename.cpp
git revert COMMIT_ID
```

**Warning:** `git restore filename.cpp` discards unstaged modifications to that file. Use it carefully.

## 9.10 Tags and Releases

```bash
git tag v1.0.0
git push origin v1.0.0
```

Tags identify important project versions.

---

# 10. Merge Conflicts and Resolution

A merge conflict happens when Git cannot automatically combine changes from different development histories.

## Merge Conflict Workflow

```mermaid
flowchart TD
    A[Start Merge] --> B{Conflict Detected?}
    B -->|No| C[Merge Completed]
    B -->|Yes| D[Inspect Conflicted Files]
    D --> E[Understand Both Changes]
    E --> F[Edit and Resolve]
    F --> G[Run Tests]
    G --> H[Git Add Resolved Files]
    H --> I[Complete Merge Commit]
    I --> J[Push Changes]
```

## Step-by-Step Resolution

### Step 1: Identify conflicts

```bash
git status
```

### Step 2: Open the conflicted file

Look for:

```text
<<<<<<< HEAD
Your current branch changes
=======
Incoming branch changes
>>>>>>> feature-branch
```

### Step 3: Resolve the code

Select the correct implementation or combine both changes.

Remove the conflict markers.

### Step 4: Stage the resolved files

```bash
git add .
```

### Step 5: Complete the merge

```bash
git commit
```

### Step 6: Push

```bash
git push origin main
```

**Important:** Never resolve conflicts blindly. Understand the functionality before selecting either version.

---

# 11. Recovery and Disaster Management

Git offers several recovery mechanisms.

| Situation | Recommended Tool |
|---|---|
| Undo a shared commit | `git revert` |
| Recover an earlier commit reference | `git reflog` |
| Temporarily save changes | `git stash` |
| Restore a file from a commit | `git restore --source=ID -- file` |
| Inspect earlier history | `git log` |
| Recover a branch reference | `git reflog` and `git branch` |

## Understanding Git Reflog

Reflog records local updates to references such as HEAD and branches.

Command:

```bash
git reflog
```

It can help locate commits after accidental resets or branch movements.

Example:

```bash
git branch recovery-branch HEAD@{2}
```

This creates a new branch at the selected reflog position.

**Note:** Reflog is local, and old entries can expire or become unavailable after garbage collection. It is not a replacement for remote backups.

---

# 12. Git in Team Collaboration

Professional software projects often involve multiple developers, reviewers, testers, and release managers.

Git provides the foundation for coordinating their changes.

## Pull Request Workflow

```mermaid
flowchart TD
    A[Developer] --> B[Create Feature Branch]
    B --> C[Write Code]
    C --> D[Commit Changes]
    D --> E[Push Branch]
    E --> F[Create Pull Request]
    F --> G[Code Review]
    G --> H{Approved?}
    H -->|No| I[Request Changes]
    I --> C
    H -->|Yes| J[Run CI Tests]
    J --> K[Merge Pull Request]
```

## What Is a Pull Request?

A Pull Request (PR) is a request to integrate changes from one branch into another.

It allows team members to:

- Review code.
- Discuss implementation.
- Request corrections.
- Run automated checks.
- Approve integration.

A Pull Request is a hosting-platform collaboration feature, not a basic Git command.

---

# 13. Git and CI/CD

Git is commonly integrated with Continuous Integration and Continuous Delivery or Deployment systems.

Examples include:

- GitHub Actions
- GitLab CI/CD
- Jenkins
- Azure Pipelines

## CI/CD Workflow

```mermaid
flowchart TD
    A[Developer Writes Code] --> B[Git Commit]
    B --> C[Push to GitHub]
    C --> D[CI Pipeline Starts]
    D --> E[Build Application]
    E --> F[Run Automated Tests]
    F --> G{Tests Passed?}
    G -->|No| H[Report Failure]
    G -->|Yes| I[Deployment Approval or Release]
    I --> J[Deploy Application]
    J --> K[Monitor Application]
```

## Why This Matters

Suppose a developer pushes code that breaks an existing feature.

An automated CI pipeline can detect the failure before the change is released.

Git provides the versioned source code. CI/CD systems automate the build, testing, and deployment processes.

**Important:** Git itself does not automatically test or deploy applications. Additional automation tools are required.

---

# 14. Git Security and Best Practices

Security is an important responsibility in professional development.

## Security Checklist

- [ ] Never commit passwords.
- [ ] Never commit API keys or access tokens.
- [ ] Use environment variables.
- [ ] Maintain a proper `.gitignore`.
- [ ] Review changes before committing.
- [ ] Protect important branches.
- [ ] Use code reviews.
- [ ] Revoke exposed credentials immediately.
- [ ] Review third-party dependencies.
- [ ] Follow least-privilege access practices.

## Example .gitignore

```gitignore
# Environment variables
.env
.env.*

# Build output
build/
dist/

# Temporary files
*.tmp
*.log

# IDE settings
.vscode/
.idea/

# Operating system files
.DS_Store
Thumbs.db

# Compiled C/C++ files
*.exe
*.o
*.obj
```

Adjust the file according to your project's requirements.

## Golden Rules

1. Make meaningful commits.
2. Write clear commit messages.
3. Work in feature branches for substantial changes.
4. Review code before merging.
5. Never force-push shared branches casually.
6. Keep sensitive information outside Git.
7. Test before merging into stable branches.
8. Maintain remote backups.
9. Understand commands before running destructive operations.
10. Keep the main branch stable.

---

# 15. Professional Git Workflow

The following is a practical workflow suitable for many team-based projects.

```mermaid
flowchart TD
    A[Clone Repository] --> B[Fetch Latest Updates]
    B --> C[Create Feature Branch]
    C --> D[Develop Functionality]
    D --> E[Run Local Tests]
    E --> F[Stage Changes]
    F --> G[Commit Changes]
    G --> H[Push Feature Branch]
    H --> I[Create Pull Request]
    I --> J[Code Review and CI]
    J --> K{Approved?}
    K -->|No| D
    K -->|Yes| L[Merge to Main]
    L --> M[Release]
    M --> N[Monitor and Maintain]
```

## Practical Commands

```bash
# Clone repository
git clone REPOSITORY_URL

# Enter project directory
cd project-name

# Fetch latest changes
git fetch origin

# Create feature branch
git switch -c feature/new-feature

# Make changes and stage them
git add .

# Commit
git commit -m "Implement new feature"

# Push branch
git push -u origin feature/new-feature
```

Then create a Pull Request on the hosting platform.

After review and approval, merge the changes.

---

# 16. Practical Case Study: Your C++ Learning Repository

Repository: https://github.com/Devputta/Cpp

This repository contains C++ practice programs and learning exercises.

## Current Individual Development Workflow

```mermaid
flowchart TD
    A[Create C++ Program] --> B[Write and Test Code]
    B --> C[git status]
    C --> D[git add .]
    D --> E[git commit]
    E --> F[git push origin main]
    F --> G[GitHub Repository]
```

## Example Commands

```bash
git status

git add .

git commit -m "Add new C++ practice programs"

git push origin main
```

This is a reasonable workflow for an individual learning repository.

## Suggested Future Branch Structure

```text
Cpp/
|
|-- main
|
|-- feature/loops
|
|-- feature/functions
|
|-- feature/arrays
|
|-- feature/patterns
|
|-- feature/pointers
|
|-- feature/recursion
|
|-- feature/oops
```

You can develop each topic separately and merge it into main after testing.

**Human Rule:** Git records your development history; it does not prove that the code is correct. Understand, test, and review every program before committing it.

---

# 17. Interview Preparation

## Beginner Questions

**1. What is Git?**

Git is a distributed version control system used to track changes in files and coordinate software development.

**2. What is a repository?**

A repository is a location containing project files and their version history.

**3. What is a commit?**

A commit records a snapshot of staged changes in the local repository.

**4. What is a branch?**

A branch is an independent line of development.

**5. What is GitHub?**

GitHub is a platform for hosting Git repositories and collaborating on software projects.

## Intermediate Questions

**6. What is the difference between Git pull and Git fetch?**

Fetch downloads remote changes without integrating them. Pull fetches and integrates remote changes.

**7. What is a merge conflict?**

A merge conflict occurs when Git cannot automatically reconcile changes from different histories.

**8. What is a Pull Request?**

A Pull Request requests integration of changes from one branch into another and supports review.

**9. What is Git stash?**

Git stash temporarily saves local modifications so the working directory can be cleaned.

**10. What is Git revert?**

Git revert creates a new commit that reverses the changes introduced by an earlier commit.

## Advanced Questions

**11. What is the difference between merge and rebase?**

Merge combines histories, generally preserving the branch structure. Rebase reapplies commits onto a different base, creating new commit identities.

**12. What is Git reflog?**

Reflog records local reference movements and can help recover lost commit references.

**13. What is cherry-pick?**

Cherry-pick applies the changes from a specific existing commit onto the current branch.

**14. What is a detached HEAD?**

A detached HEAD means HEAD points directly to a commit rather than a branch reference.

**15. What is CI/CD integration with Git?**

It connects version control events to automated build, testing, and deployment pipelines.

---

# 18. Hands-On Exercises

Complete these exercises in a test repository.

## Exercise 1: Repository Initialization

- [ ] Create a folder.
- [ ] Initialize Git.
- [ ] Create a README file.
- [ ] Stage and commit the file.
- [ ] Inspect the commit history.

Commands:

```bash
git init
git add .
git commit -m "Initial commit"
git log --oneline
```

## Exercise 2: Branching

- [ ] Create a feature branch.
- [ ] Add a new file.
- [ ] Commit the changes.
- [ ] Switch to main.
- [ ] Merge the feature branch.

## Exercise 3: Merge Conflict

- [ ] Create two branches.
- [ ] Modify the same line differently.
- [ ] Commit both changes.
- [ ] Merge the branches.
- [ ] Resolve the conflict.
- [ ] Complete the merge.

## Exercise 4: Recovery

- [ ] Create a commit.
- [ ] Make another commit.
- [ ] Revert the second commit.
- [ ] Inspect the history.

## Exercise 5: Remote Collaboration

- [ ] Create a GitHub repository.
- [ ] Push your local repository.
- [ ] Create a feature branch.
- [ ] Push the feature branch.
- [ ] Open a Pull Request.
- [ ] Merge the Pull Request.

## Exercise 6: Git Security

- [ ] Create a `.gitignore`.
- [ ] Add a test `.env` file.
- [ ] Verify that Git ignores it.
- [ ] Inspect staged files before committing.

---

# 19. Glossary

| Term | Meaning |
|---|---|
| Repository | Project files and Git history |
| Commit | Recorded snapshot |
| Branch | Independent development line |
| Merge | Integration of development histories |
| Rebase | Reapplication of commits onto another base |
| Clone | Copy of a remote repository |
| Remote | Reference to another repository |
| Origin | Conventional name of the default remote |
| HEAD | Reference to the current checkout |
| Staging Area | Changes prepared for a commit |
| Pull Request | Request to integrate changes |
| Conflict | Changes Git cannot automatically reconcile |
| Tag | Named reference commonly used for releases |
| Stash | Temporary storage of local changes |
| Reflog | Local reference movement history |
| CI/CD | Automated integration and delivery/deployment |
| .gitignore | Rules for excluding untracked files |

---

# 20. Final Understanding

Git is not simply a command-line tool for uploading source code.

It is a fundamental part of software engineering.

A good developer should understand:

- How code changes are tracked.
- How project history is maintained.
- How branches support independent development.
- How multiple developers collaborate.
- How merge conflicts are resolved.
- How earlier versions can be recovered.
- How sensitive information is protected.
- How Git integrates with automated testing and deployment.

**Final Engineering Principle:**

Write code carefully. Track changes consistently. Review before merging. Test before releasing. Maintain a recoverable history.

Git helps developers manage change; engineering judgment determines whether those changes are correct.

---

# 21. Official References and Further Learning

Use official documentation as the primary technical reference.

| Resource | Purpose | Link |
|---|---|---|
| Git Official Website | Git overview and downloads | https://git-scm.com/ |
| Pro Git Book | Comprehensive Git learning | https://git-scm.com/book/en/v2 |
| Git Reference | Command documentation | https://git-scm.com/docs |
| GitHub Docs | GitHub collaboration and repositories | https://docs.github.com/ |
| GitHub Skills | Practical interactive exercises | https://skills.github.com/ |
| GitHub Actions | CI/CD automation | https://docs.github.com/en/actions |
| GitLab Documentation | Alternative Git hosting and CI/CD | https://docs.gitlab.com/ |
| Atlassian Git Tutorials | Branching and workflow concepts | https://www.atlassian.com/git/tutorials |

## Recommended Learning Order

1. Learn Git fundamentals.
2. Practise add, commit, push, and pull.
3. Understand branches and merging.
4. Practise merge conflict resolution.
5. Learn revert, reset, stash, and reflog.
6. Understand Pull Requests and code reviews.
7. Explore GitHub Actions and CI/CD.
8. Practise collaborative workflows with a test repository.

---

**Document Status:** Learning Reference  
**Scope:** Git, GitHub, Version Control, Collaboration, SDLC, Recovery, Security, and CI/CD  
**Last Reviewed:** December 2026
