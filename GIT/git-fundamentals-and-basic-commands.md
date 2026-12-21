# Git Fundamentals and Basic Commands

## 1. What is Git?

**Git** is a version control system (VCS) used to track changes in files and manage different versions of a project.

Git helps developers maintain the history of their code.

### Real-Time Example 1: Instagram Application

Imagine Instagram has three developers:

- Developer 1 works on Reels.
- Developer 2 works on Instagram Live.
- Developer 3 works on Instant Messaging.

All three developers work on different features of the same application.

Now imagine the Instant Messaging feature has a problem after a new code update.

If we don't maintain previous versions of the code, fixing the issue may become difficult. It can also cause business losses and application downtime.

If we use Git:

- We can track every code change.
- We can identify which developer made the changes.
- We can check when the changes were made.
- We can understand why the changes were made through commit messages.
- We can restore an earlier version when necessary.

This helps developers troubleshoot problems and reduce downtime.

### Real-Time Example 2: Swiggy Application

Imagine we have an `app.py` file and two developers:

1. Ravi
2. Harika

Both developers work on the same application.

- Harika develops the food delivery feature.
- Ravi develops the Instamart feature.

Now imagine Ravi's Instamart code causes an issue.

Using Git, we can:

- Identify Ravi's changes.
- Check the previous versions.
- Find when the issue was introduced.
- Restore a previous working version if necessary.

Git maintains the history of files and helps developers understand:

- Who made the changes?
- What changes were made?
- When were the changes made?
- Why were the changes made?

**Conclusion:** Git helps developers track code changes, maintain different versions and troubleshoot problems efficiently.

---

## 2. What is Git?

Git is a Distributed Version Control System (DVCS).

### Important Points About Git

1. Git is used to track changes in files.
2. It maintains multiple versions of the same project.
3. It is free and open-source.
4. It is platform-independent.
5. It works on different operating systems, including Windows, Linux and macOS.
6. It helps developers manage large projects efficiently.
7. Git is a third-generation version control system.
8. Git was created by Linus Torvalds in 2005.
9. Git is primarily written in the C programming language.

**Important correction:**

Git does not officially stand for "Global Information Tracker." It is simply called Git.

---

## 3. Three Main Stages in Git

Git has three important stages:

1. Working Directory
2. Staging Area
3. Repository

### 3.1 Working Directory

The working directory is where we create and modify project files.

For example:

```bash
mkdir ravi
cd ravi
touch biketax
```

Here, `biketax` is a newly created file.

When we create a file, Git does not automatically track it.

The file is initially in an untracked state.

### 3.2 Staging Area

The staging area is where we prepare changes before committing them.

To add a file to the staging area:

```bash
git add biketax
```

Now Git knows that we want to include this file in the next commit.

### 3.3 Repository

The repository stores committed versions of the project.

To save the staged changes:

```bash
git commit -m "Initial commit"
```

Now Git saves a snapshot of the staged changes in the repository.

### Git Workflow

```text
       WORKING DIRECTORY
       (Create or modify files)
                |
                |
             git add
                |
                v
         STAGING AREA
       (Prepare changes)
                |
                |
            git commit
                |
                v
          LOCAL REPOSITORY
        (Save version history)
```

### Quick Comparison

| Stage | Description |
|---|---|
| Working Directory | Create and modify files |
| Staging Area | Prepare changes for commit |
| Repository | Store committed versions |

**Important:** `git add` does not physically move a file from one folder to another. It stages a snapshot of the changes.

---

## 4. Installing Git on an AWS EC2 Instance

Before using Git, we need to install it.

For Amazon Linux 2, use:

```bash
sudo yum install git -y
```

Explanation:

- `yum` – Package manager.
- `install` – Installs a package.
- `git` – Package name.
- `-y` – Automatically answers yes to installation prompts.

Think of `yum` like the Play Store or App Store on a mobile phone. We use it to install software packages.

**Note:** Installation commands depend on the Linux distribution. Newer Amazon Linux versions may use `dnf`.

### Check Git Version

After installation, execute:

```bash
git -v
```

My practical output:

```text
[root@EC2-HOST ~]# git -v
git version 2.50.1
```

This confirms that Git is installed.

---

## 5. Creating a Git Project Using git init

Before starting a Git project, we should create a project directory.

### Step 1: Create a Folder

```bash
mkdir ravi
```

### Step 2: Enter the Folder

```bash
cd ravi
```

### Step 3: Initialize Git

```bash
git init
```

The `git init` command initializes a new Git repository in the current directory.

### My Practical Output

```text
[root@EC2-HOST ravi]# git init

hint: Using 'master' as the name for the initial branch.
This default branch name is subject to change.

Initialized empty Git repository in /root/ravi/.git/
```

Git may display a message about the default branch name.

It is not an error.

The default branch can be named `master` or `main`.

### Step 4: Check Hidden Files

```bash
ll -a
```

My practical output:

```text
total 0
drwxr-xr-x. 3 root root  18 Dec 21 17:54 .
dr-xr-x---. 4 root root 115 Dec 21 17:50 ..
drwxr-xr-x. 6 root root 103 Dec 21 17:54 .git
```

Here, `.git` is a hidden directory.

It stores Git repository information, including configuration and version history.

**Important:** Do not manually delete or modify the `.git` directory unless you understand the consequences. Deleting it removes the repository's local Git history and configuration.

---

## 6. Checking File Status Using git status

The `git status` command shows the current status of files in a Git repository.

It helps us identify:

- Untracked files.
- Modified files.
- Staged changes.
- Changes waiting to be committed.

### Step 1: Create a File

```bash
touch biketax
```

### Step 2: Check Git Status

```bash
git status
```

### My Practical Output

```text
[root@EC2-HOST ravi]# touch biketax

[root@EC2-HOST ravi]# git status

On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        biketax

nothing added to commit but untracked files present
```

### Explanation

Git displays `biketax` as an untracked file.

Why?

Because we created the file, but we have not added it to Git tracking.

---

## 7. Tracking Files Using git add

To start tracking a file, we use the `git add` command.

### Syntax

```bash
git add filename
```

### Example

```bash
git add biketax
```

Now check the status:

```bash
git status
```

### My Practical Output

```text
[root@EC2-HOST ravi]# git add biketax

[root@EC2-HOST ravi]# git status

On branch master

No commits yet

Changes to be committed:

        new file:   biketax
```

### Explanation

Previously, `biketax` was an untracked file.

After executing `git add biketax`, it moved into the staging area.

Now it is ready to be committed.

**Remember:**

```bash
git add filename
```

This command stages the changes.

---

## 8. Saving Changes Using git commit

The `git commit` command saves staged changes into the local Git repository.

### Recommended Workflow

First, add the file:

```bash
git add biketax
```

Then commit:

```bash
git commit -m "Initial biketax application"
```

Here:

- `git commit` – Save changes.
- `-m` – Add a commit message.
- `"Initial biketax application"` – Description of the changes.

### My Practical Example

I edited the file using Vim:

```bash
vim biketax
```

Then I accidentally executed:

```bash
gitstatus
```

Output:

```text
-bash: gitstatus: command not found
```

**Mistake:** I forgot the space between `git` and `status`.

Correct command:

```bash
git status
```

### My Commit Command

```bash
git commit -m "uber app for commercial taxi" biketax
```

My practical output:

```text
[master (root-commit) 7f53360] uber app for commercial taxi

1 file changed, 4 insertions(+)
create mode 100644 biketax
```

**Important correction:**

For beginners, the recommended method is:

```bash
git add biketax
git commit -m "uber app for commercial taxi"
```

The command with `biketax` at the end is also a valid path-specific commit form for tracked files, but it does not follow the normal staging workflow.

---

## 9. Understanding What Happens After Modifying a File

After committing a file, we can modify it again.

For example:

```bash
vim biketax
```

Now check the status:

```bash
git status biketax
```

### My Practical Output

```text
[root@EC2-HOST ravi]# git status biketax

On branch master

Changes not staged for commit:

        modified:   biketax

no changes added to commit
```

### Explanation

The file was already committed once.

After modifying it, Git detected new changes.

The file is now in the modified state in the working directory.

To include the new changes in another commit, we need to stage them again.

### Correct Workflow

```bash
git add biketax
git commit -m "Updated biketax application"
```

**Important concept:**

Modifying a file does not automatically move it into the staging area.

We must execute `git add` again to stage the latest changes.

---

## 10. Checking File Content Using cat

After modifying and committing the file, we can check its content using the `cat` command.

```bash
cat biketax
```

My practice file content:

```text
hi this app for bix, auto, cab tax
book your ride within 10 mins
safe jouneries happy journies
successfull ride history

if you book 2 or 3 rides continosly falling days
we will provide 1 free ride
```

This was the sample content I used while practising Git commits.

---

## 11. Checking Commit History Using git log

The `git log` command displays the commit history of a repository.

It shows:

- Commit ID.
- Author.
- Date.
- Commit message.

### 11.1 Display All Commit History

```bash
git log
```

My practical output:

```text
commit 77bcc7a1afcb531f130ecd1a81de2188499cb333 (HEAD -> master)
Author: root <root@EC2-HOST>
Date:   Mon Dec 21 18:07:52 2026 +0000

    after modification of file

commit 7f533602ea0c8834142e8ffe453bf704cfa42d8b
Author: root <root@EC2-HOST>
Date:   Mon Dec 21 18:00:14 2026 +0000

    uber app for commercial taxi
```

### 11.2 Display the Latest Commit

```bash
git log -1
```

This displays only the latest commit.

### 11.3 Display the Last Two Commits

```bash
git log -2
```

This displays the last two commits.

### 11.4 Display Commit History in One Line

The correct command is:

```bash
git log --oneline
```

Example output:

```text
142c2e6 bike offers commit
77bcc7a after modification of file
7f53360 uber app for commercial taxi
```

This format is easier to read when a project has many commits.

---

## 12. Checking Changes Using git show

The `git show` command displays information about a particular commit.

It helps us understand what changes were made in that commit.

### Syntax

```bash
git show commit_id
```

### Example

```bash
git show 7f533602ea0c8834142e8ffe453bf704cfa42d8b
```

My practical output:

```text
commit 7f533602ea0c8834142e8ffe453bf704cfa42d8b

Author: root <root@EC2-HOST>

Date: Mon Dec 21 18:00:14 2026 +0000

    uber app for commercial taxi

diff --git a/biketax b/biketax
new file mode 100644
index 0000000..54290d9
--- /dev/null
+++ b/biketax
@@ -0,0 +1,4 @@
+hi this app for bix, auto, cab tax
+book your ride within 10 mins
+safe jouneries happy journies
+successfull ride history
```

### Explanation

- `commit` – Commit ID.
- `Author` – Person who created the commit.
- `Date` – Date and time of the commit.
- `diff` – Changes made in the file.
- `+` – Added lines.
- `-` – Removed lines.

Using `git show`, we can inspect the changes made in a particular commit.

---

## 13. Changing Git Username and Email

Git stores the author name and email address with commits.

We can configure them using `git config`.

### Set Username

```bash
git config user.name "Ravi"
```

### Set Email Address

```bash
git config user.email "your-email@example.com"
```

These commands configure the identity for the current repository.

If we want the same identity for all repositories belonging to the current Linux user, use:

```bash
git config --global user.name "Ravi"
git config --global user.email "your-email@example.com"
```

### My Practical Mistake

I attempted:

```bash
`git config user.name teja
```

I accidentally added a backtick at the beginning and interrupted the command.

The correct command is:

```bash
git config user.name "teja"
```

Then I executed:

```bash
git config user.email "your-email@example.com"
```

### My Practical Commit

After modifying the file:

```bash
vim biketax
```

I committed the changes:

```bash
git commit -m "bike offers commit" biketax
```

My practical output:

```text
[master 142c2e6] bike offers commit

1 file changed, 3 insertions(+), 1 deletion(-)
```

Then I checked:

```bash
git log
```

My output showed:

```text
commit 142c2e61760954be6a844dc21501ba7254a68a91 (HEAD -> master)
Author: root <your-email@example.com>
Date: Mon Dec 21 18:17:07 2026 +0000

    bike offers commit

commit 77bcc7a1afcb531f130ecd1a81de2188499cb333
Author: root <root@EC2-HOST>
Date: Mon Dec 21 18:07:52 2026 +0000

    after modification of file

commit 7f533602ea0c8834142e8ffe453bf704cfa42d8b
Author: root <root@EC2-HOST>
Date: Mon Dec 21 18:00:14 2026 +0000

    uber app for commercial taxi
```

**Important observation:**

The email changed, but the author name remained `root`.

This happened because the username configuration command was not successfully executed.

To check the configured values:

```bash
git config user.name
git config user.email
```

---

## 14. Adding Multiple Files at Once

If we have multiple files, we do not need to execute `git add` separately for every file.

We can use:

```bash
git add *
```

The `*` wildcard matches non-hidden files and directories in the current location.

### Example

Create three files:

```bash
touch ravi teja dasari
```

Check the files:

```bash
ll
```

Add multiple files:

```bash
git add *
```

Now check the status:

```bash
git status
```

The files should appear in the staging area.

---

## 15. Committing Multiple Files at Once

We can commit multiple staged files using one commit command.

### Command

```bash
git commit -m "Added all practice files"
```

If we have already staged all the required files, this command commits them together.

### My Practical Example

```bash
[root@EC2-HOST ravi]# touch ravi teja dasari

[root@EC2-HOST ravi]# git add *

[root@EC2-HOST ravi]# git commit -m "all files" .
```

My practical output:

```text
[master de78655] all files

3 files changed, 0 insertions(+), 0 deletions(-)

create mode 100644 dasari
create mode 100644 ravi
create mode 100644 teja
```

### Important Correction

A simpler and recommended workflow is:

```bash
git add .
git commit -m "Added all practice files"
```

Difference:

- `git add *` – Adds matching non-hidden files and directories in the current directory.
- `git add .` – Stages changes under the current directory, including additions, modifications and deletions.

Always check the staged files before committing:

```bash
git status
```

---

# 16. Important Git Commands – Quick Revision

| Command | Purpose |
|---|---|
| `yum install git -y` | Install Git on supported Amazon Linux versions |
| `git -v` | Check Git version |
| `mkdir ravi` | Create project directory |
| `cd ravi` | Enter project directory |
| `git init` | Initialize Git repository |
| `ll -a` | Display hidden files |
| `git status` | Check repository status |
| `git add filename` | Stage a particular file |
| `git add .` | Stage changes in the current directory |
| `git add *` | Stage matching files and directories |
| `git commit -m "message"` | Save staged changes |
| `git log` | Display commit history |
| `git log -1` | Display latest commit |
| `git log -2` | Display last two commits |
| `git log --oneline` | Display compact commit history |
| `git show commit_id` | Display a particular commit |
| `git config user.name "Ravi"` | Configure repository username |
| `git config user.email "email"` | Configure repository email |
| `git config --global user.name "Ravi"` | Configure global username |
| `git config --global user.email "email"` | Configure global email |
| `cat filename` | Display file content |

---

# 17. Common Mistakes and Corrections

| Mistake | Correct Command | Explanation |
|---|---|---|
| `gitstatus` | `git status` | Space is missing |
| `git log -- online` | `git log --oneline` | Incorrect option syntax |
| `git log -- pretty = online` | `git log --pretty=oneline` | Incorrect spacing |
| `` `git config user.name teja `` | `git config user.name "teja"` | Unnecessary backtick |
| `git commit` without staging changes | `git add filename` followed by `git commit` | Stage changes before committing |
| `yum install git` without confirmation | `yum install git -y` | Automatically confirms installation prompts |

---

# 18. What I Learned Today

**Topic: Git Fundamentals and Basic Commands**

Today I learned:

1. What Git is and why developers use it.
2. Real-time examples of Git in application development.
3. The difference between Git and a normal file system.
4. Three main stages of Git:
   - Working Directory
   - Staging Area
   - Repository
5. How to install Git on an AWS EC2 instance.
6. How to check the Git version.
7. How to create a project directory.
8. How to initialize a Git repository using `git init`.
9. How to check file status using `git status`.
10. How to track files using `git add`.
11. How to save changes using `git commit`.
12. How to modify an already committed file.
13. How to check commit history using `git log`.
14. How to display recent commits using `git log -1` and `git log -2`.
15. How to inspect changes using `git show`.
16. How to configure Git username and email.
17. How to add multiple files at once.
18. How to commit multiple files together.
19. How to identify and correct Git command mistakes.

**Practice Environment:** AWS EC2 – Amazon Linux

**Learning Category:** DevOps / Version Control

**Practice Level:** Beginner

**Goal:** Understand Git fundamentals and become comfortable with basic Git commands through hands-on practice.
