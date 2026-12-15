# Git Interview Preparation: 20 Questions with Diagrams: 

**Level:** Beginner to Intermediate\
**Purpose:** Understand Git concepts, explain them confidently in
interviews, and connect theory with real development workflows.

------------------------------------------------------------------------

## How to use these notes: 

For each question: 1. Understand the concept in your own words. 2. Study
the diagram and command example. 3. Practise the commands in a test
repository. 4. Try answering aloud in 30--60 seconds.

> Interview tip: Do not memorise commands without understanding what
> they change. Explain the purpose, the workflow, and one practical
> example.

------------------------------------------------------------------------

## 1. What is Git?:

**Answer:** Git is a distributed version control system (VCS). It
records changes to files over time so developers can track history,
compare versions, restore earlier work, and collaborate.

Each developer can have a complete local copy of the repository history.
Most Git operations work locally; a remote repository is used to share
work.

### Diagram

``` mermaid
flowchart LR
    A[Developer edits files] --> B[Git tracks changes]
    B --> C[Create commits]
    C --> D[View history or restore]
    C <--> E[Share through remote]
```

**Example commands**

``` bash
git init
git add .
git commit -m "Initial commit"
git log --oneline
```

**Interview point:** Git is the version-control tool; GitHub is one
hosting platform for Git repositories.

------------------------------------------------------------------------

## 2. What is the difference between Git and GitHub?

**Answer:** Git is the version control software that manages project
history. GitHub is a web-based platform that hosts Git repositories and
adds collaboration features such as pull requests, issues, code review,
and project automation.

  -----------------------------------------------------------------------
  Git                                 GitHub
  ----------------------------------- -----------------------------------
  Version control system              Repository hosting and
                                      collaboration platform

  Runs locally                        Primarily accessed online

  Tracks commits and branches         Hosts remote repositories

  Can work without GitHub             Uses Git to manage repository
                                      history
  -----------------------------------------------------------------------

### Diagram

``` mermaid
flowchart TB
    A[Your computer] --> B[Git]
    B --> C[Local repository]
    C <-->|push / pull / fetch| D[GitHub remote repository]
    D --> E[Pull requests, Issues, Reviews]
```

**Example:** You use Git commands in your terminal and push your local
commits to a GitHub repository.

------------------------------------------------------------------------

## 3. What is a repository?

**Answer:** A repository (repo) is a project directory whose history is
managed by Git. It contains project files and Git's internal metadata,
stored in the hidden `.git` directory.

A repository can be local or hosted remotely.

**Commands**

``` bash
git init
git status
```

**Remember:** A normal folder is not a Git repository until Git is
initialized or the folder is cloned from an existing repository.

------------------------------------------------------------------------

## 4. What is the difference between a local repository and a remote repository?

**Answer:** A local repository is the Git repository on your computer. A
remote repository is another copy hosted somewhere accessible to
collaborators, such as GitHub, GitLab, or Bitbucket.

### Diagram

``` mermaid
flowchart LR
    A[Local repository] -->|git push| B[Remote repository]
    B -->|git fetch / git pull| A
```

**Common commands**

``` bash
git remote -v
git push origin main
git fetch origin
git pull origin main
```

**Interview point:** `origin` is only the conventional default name for
a remote; it is not a special requirement.

------------------------------------------------------------------------

## 5. Explain the three main areas in Git.

**Answer:** The three main areas in the everyday Git workflow are:

1.  **Working directory:** Files you are currently editing.
2.  **Staging area (index):** Changes selected for the next commit.
3.  **Repository:** Committed snapshots stored in Git history.

### Diagram

``` mermaid
flowchart LR
    A[Working directory<br/>Edit files] -->|git add| B[Staging area<br/>Select changes]
    B -->|git commit| C[Local repository<br/>Save snapshot]
```

**Commands**

``` bash
git status
git add file.cpp
git commit -m "Add a loop example"
```

**Interview point:** `git add` stages changes; it does not create a
commit.

------------------------------------------------------------------------

## 6. What is a commit?

**Answer:** A commit is a saved snapshot of the staged project changes.
It has a unique identifier (hash), author information, a timestamp, a
message, and a reference to its parent commit or commits.

**Example**

``` bash
git add main.cpp
git commit -m "Fix input validation"
git log --oneline
```

**Good commit messages** describe the change clearly: -
`Add binary conversion example` - `Fix null input handling` -
`Update installation instructions`

Avoid vague messages such as `changes`, `final`, or `updated`.

### Diagram

``` mermaid
flowchart LR
    A[Edit files] --> B[Stage selected changes]
    B --> C[Commit]
    C --> D[Commit hash in history]
```

------------------------------------------------------------------------

## 7. What is a branch, and why do developers use branches?

**Answer:** A branch is a movable reference to a commit. Developers use
branches to work on features, bug fixes, or experiments separately from
the main development line.

**Commands**

``` bash
git branch
git switch -c feature/login
git switch main
```

### Diagram

``` mermaid
gitGraph
    commit id: "Initial"
    commit id: "Base"
    branch feature
    commit id: "Build feature"
    commit id: "Test feature"
    checkout main
    commit id: "Main update"
    merge feature
```

**Interview point:** Branches make parallel development easier and help
keep unfinished work separate.

------------------------------------------------------------------------

## 8. What is the difference between `git fetch` and `git pull`?

**Answer:** - `git fetch` downloads new remote commits and references
but does not merge them into your current branch. - `git pull` fetches
remote changes and then integrates them into the current branch (usually
by merge, unless configured to rebase).

**Commands**

``` bash
git fetch origin
git log --oneline --all --graph
git pull origin main
```

### Diagram

``` mermaid
flowchart TD
    A[Remote has new commits] --> B[git fetch]
    B --> C[Update remote-tracking references]
    C --> D{Choose integration}
    D -->|Merge| E[git merge origin/main]
    D -->|Rebase| F[git rebase origin/main]
    G[git pull] --> B
    G --> D
```

**Interview point:** Use `fetch` when you want to inspect remote changes
before integrating them.

------------------------------------------------------------------------

## 9. What is the difference between `git merge` and `git rebase`?

**Answer:** Both integrate changes from one line of development into
another, but they do so differently.

-   **Merge** combines histories and may create a merge commit. It
    preserves the original branch structure.
-   **Rebase** replays commits from one branch on top of another commit,
    creating new commit IDs for the replayed commits.

### Diagram

``` mermaid
flowchart TB
    A[Common base] --> B[Main commit]
    A --> C[Feature commit]
    B --> D[Merge commit]
    C --> D
    E[Common base] --> F[Main commit]
    F --> G[Replayed feature commit]
```

**Commands**

``` bash
git switch main
git merge feature
```

Or, to rebase a feature branch:

``` bash
git switch feature
git rebase main
```

**Important:** Avoid rebasing commits that other people are already
depending on unless the team has agreed on that workflow. Rebase
rewrites commit history.

------------------------------------------------------------------------

## 10. What is a merge conflict, and how do you resolve it?

**Answer:** A merge conflict happens when Git cannot automatically
combine changes. This commonly occurs when two branches change
overlapping parts of the same file.

**Resolution workflow** 1. Run `git status` to identify conflicted
files. 2. Open each conflicted file. 3. Decide which content should
remain; edit the file and remove conflict markers. 4. Test the result.
5. Stage the resolved file and complete the merge or rebase.

### Diagram

``` mermaid
flowchart TD
    A[Merge or rebase] --> B{Conflict?}
    B -->|No| C[Integration completes]
    B -->|Yes| D[Inspect conflicted files]
    D --> E[Edit and resolve]
    E --> F[Run tests]
    F --> G[Stage resolved files]
    G --> H[Complete merge or continue rebase]
```

**Conflict markers may look like this:**

``` text
<<<<<<< HEAD
Current branch content
=======
Incoming branch content
>>>>>>> feature
```

**Commands for a merge**

``` bash
git status
# Edit the conflicted files
git add path/to/file
git commit
```

If the merge should be cancelled before completion:

``` bash
git merge --abort
```

For a rebase conflict, after resolving and staging:

``` bash
git rebase --continue
```

------------------------------------------------------------------------

## 11. What is a pull request (PR)?

**Answer:** A pull request is a platform feature (for example, on
GitHub) used to propose changes from one branch into another. It allows
teammates to review code, discuss improvements, run checks, and approve
changes before merging.

### Diagram

``` mermaid
flowchart TD
    A[Create feature branch] --> B[Make commits]
    B --> C[Push branch to GitHub]
    C --> D[Open pull request]
    D --> E[Review and automated checks]
    E --> F{Approved?}
    F -->|No| G[Make requested changes]
    G --> C
    F -->|Yes| H[Merge pull request]
```

**Interview point:** A PR is a collaboration and review process; it is
not itself a Git command.

------------------------------------------------------------------------

## 12. What is `HEAD` in Git?

**Answer:** `HEAD` is a reference that indicates the current checkout
position---normally the current branch, or a specific commit when in
detached-HEAD state.

**Commands**

``` bash
git status
git log --oneline --decorate -5
git show HEAD
```

### Diagram

``` mermaid
flowchart TD
    A[HEAD] --> B[Current branch: main]
    B --> C[Latest commit]
    C --> D[Earlier commit]
```

**Detached HEAD:** This occurs when you check out a commit directly
instead of a branch. You can inspect code, but new commits may not
belong to a named branch unless you create one.

------------------------------------------------------------------------

## 13. What is `.gitignore`?

**Answer:** `.gitignore` is a text file containing patterns for files
and directories that Git should intentionally leave untracked. It is
commonly used for build output, temporary files, local configuration,
and generated files.

**Example `.gitignore`**

``` gitignore
# Build output
build/
*.o
*.exe

# Editor and operating system files
.vscode/
.DS_Store
Thumbs.db

# Local environment files
.env
```

**Important:** `.gitignore` does not automatically stop tracking a file
that has already been committed. To stop tracking it while keeping the
local file:

``` bash
git rm --cached path/to/file
git commit -m "Stop tracking local configuration"
```

### Diagram

``` mermaid
flowchart TD
    A[New or changed file] --> B{Matches .gitignore?}
    B -->|Yes| C[Normally remains untracked]
    B -->|No| D[Visible to Git status]
    D --> E[Can be staged with git add]
```

**Security point:** Never commit passwords, API keys, private tokens, or
credentials. If a secret was committed, removing it in a later commit
does not erase it from history; rotate the exposed secret.

------------------------------------------------------------------------

## 14. What is the difference between `git reset` and `git revert`?

**Answer:** - `git revert` creates a new commit that reverses the effect
of an earlier commit. It is generally safer for changes already shared
with others. - `git reset` moves the current branch reference to another
commit and can change the staging area and working directory depending
on the option used.

**Examples**

``` bash
# Create a new commit that reverses a commit
git revert <commit-hash>

# Move branch and keep changes staged
git reset --soft HEAD~1

# Move branch and unstage changes, keeping files edited
git reset --mixed HEAD~1

# Discard local changes to tracked files (destructive)
git reset --hard HEAD
```

### Diagram

``` mermaid
flowchart TD
    A[Problematic commit] --> B{How to undo?}
    B -->|Keep shared history| C[git revert]
    C --> D[New reversing commit]
    B -->|Move local branch pointer| E[git reset]
    E --> F[Earlier commit becomes branch tip]
```

**Warning:** `git reset --hard` can discard uncommitted work. Check
`git status` and make a backup before using destructive commands.

------------------------------------------------------------------------

## 15. What is `git stash`?

**Answer:** `git stash` temporarily saves supported local modifications
so you can switch tasks without making a commit. You can later reapply
the saved changes.

**Commands**

``` bash
git stash push -m "Work in progress"
git stash list
git stash apply
git stash pop
```

-   `apply` reapplies the stash and keeps it in the stash list.
-   `pop` reapplies it and removes it if the application succeeds.

### Diagram

``` mermaid
flowchart TD
    A[Uncommitted work] --> B[git stash]
    B --> C[Working tree becomes cleaner]
    C --> D[Switch branch or handle urgent task]
    D --> E[git stash apply / pop]
    E --> F[Continue previous work]
```

**Interview point:** Stash is temporary local storage, not a replacement
for meaningful commits or backups.

------------------------------------------------------------------------

## 16. What is the difference between `git clone` and `git init`?

**Answer:** - `git clone` creates a local copy of an existing
repository, including its history and remote-tracking configuration. -
`git init` creates a new, initially empty Git repository in the current
directory (or initializes the chosen directory).

**Commands**

``` bash
git clone https://github.com/username/project.git
```

``` bash
mkdir my-project
cd my-project
git init
```

### Diagram

``` mermaid
flowchart TD
    A{Starting point} -->|Existing remote project| B[git clone]
    A -->|New local project| C[git init]
    B --> D[Local repository with history]
    C --> E[New local repository]
```

------------------------------------------------------------------------

## 17. What is a remote in Git, and how do you add one?

**Answer:** A remote is a named reference to another repository. It lets
you fetch from and push to a shared repository.

**Commands**

``` bash
git remote -v
git remote add origin https://github.com/username/project.git
git remote set-url origin https://github.com/username/new-project.git
git push -u origin main
```

-   `origin` is a common remote name.
-   `-u` sets the upstream relationship for the branch, making future
    push/pull commands shorter.

**Interview point:** Before adding a remote, run `git remote -v` to
check whether one is already configured.

------------------------------------------------------------------------

## 18. What is a fast-forward merge?

**Answer:** A fast-forward merge happens when the target branch has not
moved forward since the feature branch split from it. Git can simply
move the target branch pointer forward; no merge commit is needed.

### Diagram

``` mermaid
flowchart LR
    A[Base] --> B[Commit 1]
    B --> C[Commit 2]
    C --> D[Commit 3]
    B -. "Before merge, main points here" .-> B
    D -. "After fast-forward, main points here" .-> D
```

**Command**

``` bash
git switch main
git merge feature
```

If the histories have diverged, a fast-forward is not possible without
first integrating the other commits.

------------------------------------------------------------------------

## 19. What is a cherry-pick?

**Answer:** `git cherry-pick` applies the change introduced by a
specific commit onto the current branch. It is useful when you need one
particular fix without merging an entire branch.

**Example**

``` bash
git switch release
git cherry-pick <commit-hash>
```

### Diagram

``` mermaid
flowchart TD
    A[Feature branch] --> B[Commit A]
    B --> C[Commit B: bug fix]
    C --> D[Commit C]
    E[Release branch] --> F[Cherry-pick commit B]
```

**Important:** Cherry-pick creates a new commit with a different commit
ID. If the change depends on earlier commits, those dependencies may
also be needed.

------------------------------------------------------------------------

## 20. How do you recover a commit or inspect previous Git history?

**Answer:** Start by inspecting the history and current state.
`git reflog` records recent movements of local references such as
`HEAD`, which can help locate commits after a reset or branch movement.

**Commands**

``` bash
git status
git log --oneline --graph --decorate --all
git reflog
```

If you find the required commit, create a recovery branch before
changing anything:

``` bash
git switch -c recovery-branch <commit-hash>
```

### Diagram

``` mermaid
flowchart TD
    A[Lost or misplaced commit] --> B[Inspect git log]
    B --> C{Commit visible?}
    C -->|Yes| D[Create recovery branch]
    C -->|No| E[Inspect git reflog]
    E --> F[Find previous commit reference]
    F --> D
```

**Important:** Reflog is local and entries can expire. It is not a
guaranteed permanent backup. Push important work to a remote and keep
independent backups for critical projects.

------------------------------------------------------------------------

# Practical workflow: from a new project to GitHub

This is a common workflow for a personal project.

``` mermaid
flowchart TD
    A[Create project folder] --> B[git init]
    B --> C[Create or edit files]
    C --> D[git status]
    D --> E[git add .]
    E --> F[git commit]
    F --> G[Create remote repository]
    G --> H[git remote add origin URL]
    H --> I[git push -u origin main]
    I --> J[Continue editing]
    J --> D
```

**Commands**

``` bash
git init
git status
git add .
git commit -m "Initial project setup"
git branch -M main
git remote add origin https://github.com/username/project.git
git push -u origin main
```

If the repository already has a remote, do not add it again. Check it
first:

``` bash
git remote -v
```

For later updates:

``` bash
git status
git add .
git commit -m "Describe the update"
git push
```

------------------------------------------------------------------------

# Common Git commands: quick revision

  Command                     Purpose
  --------------------------- ----------------------------------------------
  `git init`                  Initialize a repository
  `git clone URL`             Copy an existing repository
  `git status`                Show current changes and branch state
  `git add file`              Stage a file
  `git add .`                 Stage changes under the current directory
  `git commit -m "message"`   Create a commit
  `git log --oneline`         Show compact commit history
  `git diff`                  Show unstaged changes
  `git diff --staged`         Show staged changes
  `git branch`                List local branches
  `git switch branch`         Switch branches
  `git switch -c name`        Create and switch to a branch
  `git merge branch`          Merge a branch into the current branch
  `git fetch`                 Download remote updates without integrating
  `git pull`                  Fetch and integrate remote updates
  `git push`                  Send local commits to a remote
  `git remote -v`             List remote URLs
  `git stash`                 Temporarily save local modifications
  `git revert HASH`           Create a commit that reverses another commit
  `git reflog`                Show recent local reference movements

------------------------------------------------------------------------

# Five real-world interview scenarios

## Scenario 1: You edited a file but do not want to commit it yet.

**Answer:** Use `git stash` if you need to temporarily put the changes
aside, or leave the changes in the working directory if there is no need
to switch tasks.

## Scenario 2: Your teammate pushed changes and your push is rejected.

**Answer:** First inspect the repository state. Fetch the remote
changes, understand the difference, integrate them using the team's
merge or rebase workflow, resolve conflicts if any, test, and then push.

``` bash
git status
git fetch origin
git log --oneline --graph --decorate --all
git pull --rebase origin main
git push origin main
```

Use the exact branch name and team workflow. Do not use
`git push --force` as a quick fix.

## Scenario 3: You committed a bug and already pushed it.

**Answer:** For a shared branch, use `git revert <commit-hash>` to
create a new commit that reverses the faulty change, then push the
revert.

## Scenario 4: You accidentally committed a generated file.

**Answer:** Add the file pattern to `.gitignore`. If it is already
tracked, remove it from the index with `git rm --cached`, commit that
change, and check whether the file contains sensitive information.

## Scenario 5: Two developers changed the same lines.

**Answer:** Git may report a merge conflict. Inspect both versions,
discuss the intended behavior if needed, edit the file to the correct
result, remove conflict markers, run tests, stage the resolution, and
finish the merge or rebase.

------------------------------------------------------------------------

# Interview practice checklist

-   [ ] Explain Git without saying it is the same as GitHub.
-   [ ] Draw the working directory → staging area → repository flow.
-   [ ] Explain commit, branch, and remote.
-   [ ] Explain fetch versus pull.
-   [ ] Explain merge versus rebase.
-   [ ] Describe how to resolve a conflict.
-   [ ] Explain `.gitignore` and why it does not untrack existing files.
-   [ ] Compare reset and revert, including the risk of `--hard`.
-   [ ] Explain stash, cherry-pick, and reflog.
-   [ ] Describe a safe workflow for pushing code to GitHub.

------------------------------------------------------------------------

# Official references

Use official documentation to verify command behavior and learn more:

1.  **Git documentation:** https://git-scm.com/doc
2.  **Git Book:** https://git-scm.com/book/en/v2
3.  **Git reference:** https://git-scm.com/docs
4.  **GitHub Docs -- About Git:**
    https://docs.github.com/en/get-started/using-git/about-git
5.  **GitHub Docs -- Pull requests:**
    https://docs.github.com/en/pull-requests
6.  **GitHub Docs -- Resolving merge conflicts:**
    https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts

------------------------------------------------------------------------

## Final advice

A strong interview answer is not just a definition. Explain **what the
concept does**, **when you use it**, and **one example command or
situation**.

Practise these questions in a small test repository before using
unfamiliar commands in an important project. Be especially careful with
destructive commands such as `git reset --hard` and history-rewriting
commands such as `git rebase`.
