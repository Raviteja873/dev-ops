# Git Practice: `.gitignore`, Tracking, Reset, Revert, and Restore

**Practice date:** 26 December 2026  
**Topic:** Git repository initialization, `.gitignore`, staging and untracking files, commits, `git reset`, `git revert`, and `git restore`

---

## 1. Install Git

On Amazon Linux 2, install Git using:

```bash
sudo yum install git -y
```

- `yum` is the package manager used by Amazon Linux 2.
- `install git` installs Git.
- `-y` automatically answers yes to confirmation prompts.

> Note: Newer Amazon Linux versions may use `dnf` instead of `yum`.

Check the installed version:

```bash
git --version
```

Example output:

```text
git version 2.50.1
```

---

## 2. Create a directory and initialize a Git repository

First, create a directory and move into it:

```bash
mkdir ravi
cd ravi
pwd
ll -a
```

Use `ll -a` to show all files, including hidden files. Before initializing Git, you will not see a `.git` directory.

If the directory is not already a Git repository, run:

```bash
git init
```

Check again:

```bash
ll -a
```

Now you can see the hidden `.git` directory. It stores the repository's Git metadata and history.

### Practice output

```text
[root@EC2-HOST ~]# mkdir ravi
[root@EC2-HOST ~]# cd ravi
[root@EC2-HOST ravi]# ll -a
total 0
drwxr-xr-x. 2 root root   6 Dec 23 17:59 .
dr-xr-x---. 4 root root 115 Dec 23 17:59 ..
[root@EC2-HOST ravi]# git init
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint:
hint:   git config --global init.defaultBranch <name>
hint:
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint:   git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /root/ravi/.git/
[root@EC2-HOST ravi]# ll -a
total 0
drwxr-xr-x. 3 root root  18 Dec 23 18:00 .
dr-xr-x---. 4 root root 115 Dec 23 17:59 ..
drwxr-xr-x. 6 root root 103 Dec 23 18:00 .git
```

Git may initialize the first branch as `master`. You can choose `main` as the default for future repositories:

```bash
git config --global init.defaultBranch main
```

To rename the current branch:

```bash
git branch -m main
```

---

## 3. Create practice files

Use `touch` to create multiple empty files:

```bash
touch aws azure gcp app.py index.html req.txt
```

List the files:

```bash
ll
```

Example output:

```text
-rw-r--r--. 1 root root 0 Dec 23 18:02 app.py
-rw-r--r--. 1 root root 0 Dec 23 18:02 aws
-rw-r--r--. 1 root root 0 Dec 23 18:02 azure
-rw-r--r--. 1 root root 0 Dec 23 18:02 gcp
-rw-r--r--. 1 root root 0 Dec 23 18:02 index.html
-rw-r--r--. 1 root root 0 Dec 23 18:02 req.txt
```

Check Git status:

```bash
git status
```

Git reports these new files as **untracked**. This means Git can see the files in the working directory, but they have not yet been added to the staging area.

---

## 4. Use `.gitignore` to ignore files

Sometimes a project contains files that should not be added to Git, such as:

- Environment files containing secrets (`.env`)
- Local configuration files
- Log files
- Dependency folders
- Files containing passwords or tokens

Create or open `.gitignore`:

```bash
vim .gitignore
```

Add the filename you want Git to ignore. In this practice, add:

```gitignore
req.txt
```

Save and exit Vim with:

```vim
:wq
```

Now check:

```bash
git status
```

If `req.txt` is ignored correctly, it will not appear under **Untracked files**.

### Important points

- `.gitignore` tells Git which untracked files or patterns to ignore.
- The `.gitignore` file itself is normally tracked and committed so the whole team can use the same ignore rules.
- `.gitignore` does not automatically stop tracking a file that Git is already tracking.
- Do not put real passwords, access keys, tokens, or private credentials in a repository. Ignoring a file is not a replacement for secure secret management.

---

## 5. Understand `git add *` and `git add .`

To stage files, you can use:

```bash
git add *
```

This stages matching non-hidden files and directories in the current directory. It does not stage files ignored by `.gitignore`. It may also leave out hidden files such as `.gitignore`.

Check the result:

```bash
git status
```

Example output:

```text
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   app.py
        new file:   aws
        new file:   azure
        new file:   gcp
        new file:   index.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
```

Notice that `.gitignore` is still untracked in this example because `git add *` does not normally match hidden names.

A common alternative is:

```bash
git add .
```

This stages additions, modifications, and deletions under the current directory, subject to ignore rules. It includes `.gitignore`.

Check:

```bash
git status
```

**Remember:** `git add` does not physically move files from one folder to another. It places a snapshot of the selected changes into Git's staging area (also called the index).

---

## 6. Stop tracking a specific file with `git rm --cached`

Suppose you want Git to stop tracking `app.py`, but you want to keep the file on your computer.

Use:

```bash
git rm --cached app.py
```

Then check:

```bash
git status
```

Example output:

```text
[root@EC2-HOST ravi]# git rm --cached app.py
rm 'app.py'
[root@EC2-HOST ravi]# git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   aws
        new file:   azure
        new file:   gcp
        new file:   index.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
        app.py
        req.txt
```

`app.py` is still on your computer. It has been removed from the staging area, so Git now shows it as untracked.

### Difference between `git rm` and `git rm --cached`

```bash
git rm filename
```

Removes the file from the working directory and stages its deletion.

```bash
git rm --cached filename
```

Removes the file from Git's index but keeps the local file in the working directory.

> If a file was already committed, adding it to `.gitignore` alone will not untrack it. Use `git rm --cached filename`, then commit the change. If the file contained a secret, removing it from the latest commit is not enough to erase it from earlier Git history; rotate the exposed secret.

---

## 7. Configure your Git username and email

Git uses a name and email address to identify the author of commits.

Configure them globally for the current Linux user:

```bash
git config --global user.name "Ravi Teja"
git config --global user.email "your-email@example.com"
```

Check the configuration:

```bash
git config --list
```

Example output:

```text
user.name=Ravi Teja
user.email=your-email@example.com
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
```

Replace the example email with the email address you want associated with your commits.

Useful commands:

```bash
git config user.name
git config user.email
```

- `--global` applies the setting to repositories for the current Linux user.
- Without `--global`, the setting applies only to the current repository.
- If you use `sudo` or switch to another Linux user, that account may have a different Git configuration.

---

## 8. Stage and commit files

First, stage the file:

```bash
git add index.html
```

If you type a filename incorrectly, Git reports an error.

Example mistake:

```text
[root@EC2-HOST ravi]# git add inde.html
fatal: pathspec 'inde.html' did not match any files
```

Correct command:

```bash
git add index.html
```

Open the file and add your content:

```bash
vim index.html
```

Stage the latest changes:

```bash
git add index.html
```

Create a commit:

```bash
git commit -m "Initial commit for index.html"
```

Example output:

```text
[master (root-commit) f408430] Initial commit for index.html
 5 files changed, 20 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 aws
 create mode 100644 azure
 create mode 100644 gcp
 create mode 100644 index.html
```

This example shows that five files were included in the first commit because they were already staged. The commit message mentions `index.html`, but the commit contains every staged change.

### Important: stage again after editing

If you modify a tracked file after a commit, stage the new changes before making the next normal commit:

```bash
vim index.html
git add index.html
git commit -m "Added second modification"
```

Example output:

```text
[master 6bdd38b] Added second modification
 1 file changed, 3 insertions(+), 1 deletion(-)
```

View commit history:

```bash
git log
```

For a shorter history:

```bash
git log --oneline
```

Example:

```text
6bdd38b (HEAD -> master) Added second modification
f408430 Initial commit for index.html
```

---

## 9. `git reset`

### What is `git reset`?

`git reset` moves the current branch pointer to another commit. Depending on the option used, it can also change the staging area and working directory.

Example scenario:

A developer changes a website's design from blue to pink. The team does not like the change and wants to go back to an earlier version. Git reset can move the branch back to an earlier commit.

### Understand `HEAD~`

- `HEAD` means the current commit.
- `HEAD~1` means the parent of the current commit (one commit back).
- `HEAD~2` means two first-parent commits back.
- `HEAD~3` means three first-parent commits back.

### A. `git reset --hard`

Command:

```bash
git reset --hard HEAD~1
```

This moves the current branch back by one commit and resets both the staging area and working directory to match that commit.

Example output from the practice:

```text
[root@EC2-HOST ravi]# git log --oneline
6bdd38b (HEAD -> master) Added second modification
f408430 Initial commit for index.html
[root@EC2-HOST ravi]# git reset --hard HEAD~1
HEAD is now at f408430 Initial commit for index.html
[root@EC2-HOST ravi]# git log
commit f4084300e93de2805dd65cf4c5b058ec32548f88 (HEAD -> master)
Author: Ravi Teja <your-email@example.com>
Date:   Sat Dec 26 05:34:44 2026 +0000

    Initial commit for index.html
```

Check the file:

```bash
cat index.html
```

The file now contains the version saved in the earlier commit.

**Warning:** `git reset --hard` discards uncommitted changes in tracked files in the working directory and staging area. It can also make commits harder to find. Use it carefully.

### B. `git reset --soft`

Command:

```bash
git reset --soft HEAD~1
```

This moves the branch pointer back by one commit but keeps the changes from the removed commit staged.

- The commit is removed from the current branch history.
- The changes remain in the staging area.
- You can create a new commit from those staged changes.

### C. `git reset` (default mixed mode)

Command:

```bash
git reset HEAD~1
```

This is the default mixed mode.

- Moves the branch pointer back by one commit.
- Resets the staging area.
- Keeps the changes in the working directory as unstaged changes.

### Quick comparison

| Command | Commit/branch pointer | Staging area | Working directory |
|---|---|---|---|
| `git reset --soft HEAD~1` | Moves back | Keeps changes staged | Keeps changes |
| `git reset HEAD~1` | Moves back | Resets staging | Keeps changes |
| `git reset --hard HEAD~1` | Moves back | Resets staging | Resets tracked files to target commit |

### Practice note about the `HEAD~1` error

In the terminal practice, this command was run after the branch had already been reset to its first commit:

```bash
git reset --soft HEAD~1
```

Git returned:

```text
fatal: ambiguous argument 'HEAD~1': unknown revision or path not in the working tree.
Use '--' to separate paths from revisions, like this:
'git <command> [<revision>...] -- [<file>...]'
```

This happened because the repository no longer had a parent commit before its initial commit. There was no `HEAD~1` to reset to.

---

## 10. `git revert`

### What is `git revert`?

`git revert` undoes the changes introduced by a selected commit by creating a **new commit**. It does not remove the earlier commit from history.

This is useful when you want to undo a change while keeping the project history intact.

### Example: bank transactions

Think of a bank transaction history. You normally do not erase a completed transaction from the record. If a transaction needs correction, a new reversing transaction is recorded.

Git revert follows a similar idea: it creates a new commit that reverses the changes introduced by an earlier commit.

### Commit history example

```text
C1 -- C2 -- C3 -- C4 -- C5 -- C6
                 ^
                 |
        Commit to revert
```

If you revert `C4`, Git creates a new commit after `C6`:

```text
C1 -- C2 -- C3 -- C4 -- C5 -- C6 -- C7
                 (original)             (revert commit)
```

The original `C4` remains in history. The new commit `C7` applies the inverse of the changes from `C4`.

Command:

```bash
git revert <commit_id>
```

Example workflow:

```bash
git log --oneline
git revert <commit_id>
git log --oneline
```

Use the actual commit ID shown by your `git log` output.

> A revert can cause conflicts if later commits changed the same lines. Resolve the conflicts, stage the resolved files, and complete the revert as Git instructs.

---

## 11. `git restore`

### What is `git restore`?

`git restore` is used to restore file content. It is commonly used to discard local changes or restore a file from the staging area.

Example team scenario from practice:

```text
Developer 1 ------------> Frontend
Developer 2 ------------> Backend
Developer 3 ------------> Database
Developer 4 ------------> Payment (17th commit)
Developer 5 ------------> API
```

Suppose the project has 23 commits and a bug is found in the changes introduced by commit 17.

- `git revert <commit_id>` creates a new commit that reverses the selected commit's changes.
- `git restore` restores file content; it does not remove a commit from project history.
- `git reset` moves the branch pointer and may change staged or working files depending on the option.

### Restore a file from the latest commit

```bash
git restore filename
```

This discards unstaged changes to that file and restores it to the version in the index (normally the current `HEAD` version if there are no staged changes).

Example:

```bash
git restore ravi.txt
```

### Restore a staged file

To unstage a file but keep its changes in the working directory:

```bash
git restore --staged filename
```

### Important correction

`git restore filename` does **not** recover a file that was deleted by a commit or recover an old commit by itself. To restore a file from a particular commit, you can use:

```bash
git restore --source=<commit_id> -- filename
```

Then stage and commit the restored file if you want to save that recovery in the current branch.

---

## 12. Full terminal practice: repository, `.gitignore`, staging, commits, reset, and restore

This section keeps the practical command sequence and terminal outputs from the session. The EC2 host identifier and email address are replaced with generic placeholders.

### Step 1: Check Git and create a repository

```text
[root@EC2-HOST ~]# git --version
git version 2.50.1
[root@EC2-HOST ~]# mkdir ravi
[root@EC2-HOST ~]# cd ravi
[root@EC2-HOST ravi]# pwd
/root/ravi
[root@EC2-HOST ravi]# ll -a
total 0
drwxr-xr-x. 2 root root   6 Dec 26 05:26 .
dr-xr-x---. 4 root root 115 Dec 26 05:26 ..
[root@EC2-HOST ravi]# git init
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint:
hint:   git config --global init.defaultBranch <name>
hint:
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint:   git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /root/ravi/.git/
```

### Step 2: Correct a command typo and list files

The first command below contains a typing mistake:

```text
[root@EC2-HOST ravi]# ll- a
-bash: ll-: command not found
```

Correct command:

```text
[root@EC2-HOST ravi]# ll -a
total 0
drwxr-xr-x. 3 root root  18 Dec 26 05:27 .
dr-xr-x---. 4 root root 115 Dec 26 05:26 ..
drwxr-xr-x. 6 root root 103 Dec 26 05:27 .git
```

### Step 3: Create files and check Git status

```text
[root@EC2-HOST ravi]# touch aws azure gcp app.py index.html req.txt
[root@EC2-HOST ravi]# ls -l
total 0
-rw-r--r--. 1 root root 0 Dec 26 05:27 app.py
-rw-r--r--. 1 root root 0 Dec 26 05:27 aws
-rw-r--r--. 1 root root 0 Dec 26 05:27 azure
-rw-r--r--. 1 root root 0 Dec 26 05:27 gcp
-rw-r--r--. 1 root root 0 Dec 26 05:27 index.html
-rw-r--r--. 1 root root 0 Dec 26 05:27 req.txt
[root@EC2-HOST ravi]# git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        app.py
        aws
        azure
        gcp
        index.html
        req.txt

nothing added to commit but untracked files present (use "git add" to track)
```

### Step 4: Create `.gitignore`

```text
[root@EC2-HOST ravi]# vim .gitignore
[root@EC2-HOST ravi]# git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
        app.py
        aws
        azure
        gcp
        index.html
        req.txt

nothing added to commit but untracked files present (use "git add" to track)
```

At this point, the output still shows `req.txt`. That means the ignore rule had not yet been saved or entered correctly.

Edit `.gitignore` again and add:

```gitignore
req.txt
```

Then check the status:

```text
[root@EC2-HOST ravi]# vim .gitignore
[root@EC2-HOST ravi]# git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
        app.py
        aws
        azure
        gcp
        index.html

nothing added to commit but untracked files present (use "git add" to track)
```

Now `req.txt` is not listed because it is ignored.

### Step 5: Stage files and inspect status

```text
[root@EC2-HOST ravi]# git add .
[root@EC2-HOST ravi]# git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   .gitignore
        new file:   app.py
        new file:   aws
        new file:   azure
        new file:   gcp
        new file:   index.html
```

### Step 6: Edit `.gitignore` and observe the status

```text
[root@EC2-HOST ravi]# vim .gitignore
[root@EC2-HOST ravi]# git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   .gitignore
        new file:   app.py
        new file:   aws
        new file:   azure
        new file:   gcp
        new file:   index.html

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   .gitignore

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        req.txt
```

This output shows three different states:

1. Files under **Changes to be committed** are staged.
2. `.gitignore` under **Changes not staged for commit** has been modified after it was staged.
3. `req.txt` under **Untracked files** is no longer ignored because its ignore rule was removed or changed.

### Step 7: Stage and then unstage `app.py`

```text
[root@EC2-HOST ravi]# git add app.py
[root@EC2-HOST ravi]# git rm --cached app.py
rm 'app.py'
[root@EC2-HOST ravi]# git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   .gitignore
        new file:   aws
        new file:   azure
        new file:   gcp
        new file:   index.html

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   .gitignore

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        app.py
        req.txt
```

### Step 8: Configure Git identity

```text
[root@EC2-HOST ravi]# git config --global user.name "Ravi Teja"
[root@EC2-HOST ravi]# git config --global user.email "your-email@example.com"
[root@EC2-HOST ravi]# git config --list
user.name=Ravi Teja
user.email=your-email@example.com
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
```

### Step 9: Stage and commit the HTML file

```text
[root@EC2-HOST ravi]# git add inde.html
fatal: pathspec 'inde.html' did not match any files
[root@EC2-HOST ravi]# git add index.html
[root@EC2-HOST ravi]# vim index.html
[root@EC2-HOST ravi]# git add index.html
[root@EC2-HOST ravi]# git commit -m "Initial commit for index.html"
[master (root-commit) f408430] Initial commit for index.html
 5 files changed, 20 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 aws
 create mode 100644 azure
 create mode 100644 gcp
 create mode 100644 index.html
[root@EC2-HOST ravi]# git log
commit f4084300e93de2805dd65cf4c5b058ec32548f88 (HEAD -> master)
Author: Ravi Teja <your-email@example.com>
Date:   Sat Dec 26 05:34:44 2026 +0000

    Initial commit for index.html
```

**Observation:** The commit contains five staged files, not only `index.html`. Git commits all staged changes unless you use a path-specific commit workflow.

### Step 10: Modify the HTML file and make another commit

```text
[root@EC2-HOST ravi]# vim index.html
[root@EC2-HOST ravi]# git add index.html
[root@EC2-HOST ravi]# git commit -m "Added second modification"
[master 6bdd38b] Added second modification
 1 file changed, 3 insertions(+), 1 deletion(-)
[root@EC2-HOST ravi]# git log --oneline
6bdd38b (HEAD -> master) Added second modification
f408430 Initial commit for index.html
```

### Step 11: Reset the latest commit

```text
[root@EC2-HOST ravi]# git reset --hard HEAD~1
HEAD is now at f408430 Initial commit for index.html
[root@EC2-HOST ravi]# git log
commit f4084300e93de2805dd65cf4c5b058ec32548f88 (HEAD -> master)
Author: Ravi Teja <your-email@example.com>
Date:   Sat Dec 26 05:34:44 2026 +0000

    Initial commit for index.html
```

Check the restored HTML file:

```text
[root@EC2-HOST ravi]# cat index.html
<!DOCTYPE html>
<html>
<head>
  <title>Online Book Store</title>
<link rel="stylesheet" href="style.css">
</head>
<body >
<div class ="teja">
  <h1>Welcome to the Online Book Store</h1>
<nav>
    <a href="/register/register.html">Register</a> |
    <a href="/login/login.html">Login</a> |
    <a href="/catalog/catalog.html">Books Catalog</a> |
    <a href="/index/cart/cart.html">Shopping Cart</a>
  </nav>
  <p>Discover books from all genres and categories!</p>
</div>
</body>
</html>
```

### Step 12: Attempt a soft reset after returning to the first commit

```text
[root@EC2-HOST ravi]# git reset --soft HEAD~1
fatal: ambiguous argument 'HEAD~1': unknown revision or path not in the working tree.
Use '--' to separate paths from revisions, like this:
'git <command> [<revision>...] -- [<file>...]'
[root@EC2-HOST ravi]# git status
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        app.py

nothing added to commit but untracked files present (use "git add" to track)
[root@EC2-HOST ravi]# git commit -m "Updated index.html"
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        app.py

nothing added to commit but untracked files present (use "git add" to track)
```

The soft reset failed because the current commit was the initial commit and had no parent. The following commit command did not create a commit because there were no staged changes.

### Step 13: Practice `git restore`

Create a file and commit it:

```text
[root@EC2-HOST ravi]# echo "This is my original content" > ravi.txt
[root@EC2-HOST ravi]# git add ravi.txt
[root@EC2-HOST ravi]# git commit -m "orginal data" ravi.txt
[master 988f10b] orginal data
 1 file changed, 1 insertion(+)
 create mode 100644 ravi.txt
```

Modify the file:

```text
[root@EC2-HOST ravi]# vim ravi.txt
[root@EC2-HOST ravi]# git add ravi.txt
[root@EC2-HOST ravi]# cat ravi.txt
This is my original content
this is modified content
[root@EC2-HOST ravi]# git commit -m " modifed content" ravi.txt
[master 2312249]  modifed content
 1 file changed, 1 insertion(+)
```

Restore the file:

```text
[root@EC2-HOST ravi]# git restore ravi.txt
[root@EC2-HOST ravi]# cat ravi.txt
This is my original content
this is modified content
```

**Important observation:** In this practice, `ravi.txt` was staged and committed before `git restore` was run. Therefore, the latest committed version already contained both lines. `git restore ravi.txt` restored the file to that latest committed version, so the output still showed both lines.

To see `git restore` discard a change, make another edit **without staging or committing it**, then run:

```bash
git restore ravi.txt
```

The unstaged edit will be discarded and the file will return to the version in the index.

---

## 13. Important command summary

| Command | Purpose |
|---|---|
| `git --version` | Check installed Git version |
| `git init` | Initialize a Git repository |
| `ll -a` | List all files, including hidden files |
| `touch file1 file2` | Create empty files |
| `vim .gitignore` | Create or edit ignore rules |
| `git status` | Check working tree and staging status |
| `git add filename` | Stage a specific file |
| `git add .` | Stage changes under the current directory |
| `git add *` | Stage matching non-hidden files and directories |
| `git rm --cached filename` | Stop tracking a file but keep the local copy |
| `git config --global user.name "Name"` | Set global commit author name |
| `git config --global user.email "email"` | Set global commit author email |
| `git config --list` | Show Git configuration |
| `git commit -m "message"` | Create a commit from staged changes |
| `git log` | Show commit history |
| `git log --oneline` | Show compact commit history |
| `git reset --soft HEAD~1` | Move back one commit and keep changes staged |
| `git reset HEAD~1` | Move back one commit; keep changes unstaged |
| `git reset --hard HEAD~1` | Move back one commit and reset tracked files |
| `git revert commit_id` | Create a new commit that reverses another commit |
| `git restore filename` | Discard unstaged changes to a file |
| `git restore --staged filename` | Unstage a file but keep its working changes |
| `git restore --source=commit_id -- filename` | Restore a file from a selected commit |

---

## 14. Key differences to remember

### `reset` vs `revert` vs `restore`

| Command | Main use | Changes commit history? |
|---|---|---|
| `git reset` | Move the branch pointer to an earlier commit; effect depends on option | Yes, changes the current branch history |
| `git revert` | Undo a commit by adding a new commit | No removal of the old commit; adds a new commit |
| `git restore` | Restore file content in the working directory or staging area | No |

### Working directory vs staging area vs repository

1. **Working directory:** Where you create and edit project files.
2. **Staging area:** Where you prepare selected changes for the next commit.
3. **Repository:** Where Git stores commits and project history.

Typical workflow:

```bash
# Create or edit a file
vim index.html

# Stage the change
git add index.html

# Check what is staged
git status

# Save the staged change as a commit
git commit -m "Update index page"

# View commit history
git log --oneline
```

---

## 15. Suggested screenshots and diagrams for the GitHub repository

You can add these images to make the notes easier to understand:

1. **Git three-stage workflow** — Working Directory → Staging Area → Repository.  
   Suggested filename: `git-three-stage-workflow.png`

2. **`.gitignore` example** — Show a `.gitignore` file containing `req.txt` and the output of `git status` where `req.txt` is not listed.  
   Suggested filename: `gitignore-example.png`

3. **Git reset modes comparison** — A diagram comparing `--soft`, default/mixed, and `--hard`.  
   Suggested filename: `git-reset-modes.png`

4. **Reset vs revert** — Show reset moving the branch pointer and revert creating a new commit.  
   Suggested filename: `git-reset-vs-revert.png`

5. **Git restore example** — Show a file before and after discarding an unstaged change.  
   Suggested filename: `git-restore-example.png`

---

## 16. Practice tasks

Try these commands yourself in a test repository:

1. Create a directory named `git-lab` and initialize it with `git init`.
2. Create `index.html`, `app.py`, `config.txt`, and `notes.txt`.
3. Add `config.txt` to `.gitignore` and confirm it does not appear in `git status`.
4. Stage `index.html` and `app.py` separately.
5. Use `git status` to identify staged and untracked files.
6. Use `git rm --cached app.py` and confirm the local file still exists.
7. Configure your Git username and email.
8. Make two commits and inspect them with `git log --oneline`.
9. In a test repository, compare `git reset --soft HEAD~1`, `git reset HEAD~1`, and `git reset --hard HEAD~1`.
10. Make a test commit and use `git revert <commit_id>` to undo it with a new commit.
11. Modify a file without staging it, then use `git restore filename` to discard that unstaged edit.
12. Stage a file and use `git restore --staged filename` to unstage it without deleting your local changes.

> Perform reset experiments in a disposable practice repository. In particular, do not use `git reset --hard` on work you need to keep.
