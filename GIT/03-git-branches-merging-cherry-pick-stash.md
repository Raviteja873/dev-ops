# Git Practice: Branches, Merging, Cherry-Pick, and Stash

**Practice date:** 26 December 2026  
**Environment:** Amazon Linux 2023 EC2 instance  
**Practice directory:** `insta`  
**Topics:** Git branches, branch switching, merging, cherry-pick, branch deletion, and introduction to Git stash

> **Privacy cleanup:** The EC2 private IP address in terminal prompts has been replaced with `EC2-HOST`. The email address has been replaced with `your-email@example.com`. Other practice content, commands, branch names, commit IDs, and terminal outputs are retained in the original-practice section.

---

## 1. What is a Git branch?

A **branch** is a separate line of development in Git. It allows developers to work on a feature or fix without directly changing the main project branch.

### Instagram dark-mode example

Imagine Instagram is already working correctly.

1. The existing application is represented by the `master` branch.
2. The team wants to add a new feature, such as dark mode.
3. A developer creates a separate feature branch.
4. The developer builds and tests dark mode in that branch.
5. After testing and approval, the feature branch is merged into `master`.

| Git term | Instagram example |
|---|---|
| `master` branch | Existing Instagram application |
| Feature branch | New dark-mode development |
| Commit | A saved set of code changes |
| Merge | Combining the feature changes with the main branch |

**In simple terms:** Work separately, test safely, and merge the changes when they are ready.

### Why do developers use branches?

- To develop features without disturbing the stable code.
- To fix bugs separately.
- To allow multiple developers to work in parallel.
- To review and test changes before merging them into the main branch.

---

## 2. Install Git and create the practice directory

Your EC2 instance already had Git installed. You used:

```bash
sudo -i
mkdir insta
cd insta
yum install git -y
```

- `sudo -i` opens a root login shell.
- `mkdir insta` creates the project directory.
- `cd insta` moves into the directory.
- `yum install git -y` installs Git (or confirms that it is already installed).

Example package output from your practice:

```text
Package git-2.50.1-1.amzn2023.0.2.x86_64 is already installed.
Dependencies resolved.
Nothing to do.
Complete!
```

---

## 3. Initialize the Git repository

Create the first file and try to stage it:

```bash
touch index.html
vim index.html
git add index.html
```

You received this error:

```text
fatal: not a git repository (or any of the parent directories): .git
```

**Why did this happen?**

The `insta` directory was not yet initialized as a Git repository. Git could not find a `.git` directory in the current directory or its parent directories.

Initialize Git in the current directory:

```bash
git init
```

Check hidden files:

```bash
ll -a
```

You should now see the `.git` directory. Git stores repository metadata and commit history there.

### Important mistake: creating a nested repository

During practice, you first ran:

```bash
git init insta
```

while already inside the `insta` directory. This created another repository at:

```text
/root/insta/insta/.git/
```

You then ran `git init` in the correct outer directory as well. This left a nested `insta` directory inside the main repository.

You saw:

```text
error: 'insta/' does not have a commit checked out
fatal: adding files failed
```

This happened because the outer repository encountered another Git repository inside its working directory.

**Correct approach:** If you are already inside the project directory, initialize the current directory:

```bash
pwd
git init
```

Do not run `git init insta` unless you intend to create a new child directory named `insta` and initialize a repository inside it.

> The nested repository was part of your original practice and is preserved in the terminal record below. In a real project, inspect an accidental nested repository carefully before removing it. Do not delete a `.git` directory unless you are certain it is the unwanted nested repository.

---

## 4. Configure Git username and email

Git records an author name and email address in commits.

You configured:

```bash
git config --global user.name "raviteja"
git config --global user.email "your-email@example.com"
```

Check configuration:

```bash
git config --list
```

`--global` applies the configuration to repositories used by the current Linux account. If you switch Linux users or use `sudo`, that account may have a different Git configuration.

---

## 5. Create the first commit

After initializing the correct repository, stage the HTML file:

```bash
git add index.html
```

Create the first commit:

```bash
git commit -m "first commit" index.html
```

Your output showed the initial commit on `master`:

```text
[master (root-commit) 6fba8f3] first commit
1 file changed, 1 insertion(+)
create mode 100644 index.html
```

View commit details:

```bash
git log
```

`git log` displays commit history, including the commit ID, author, date, and commit message.

---

## 6. Create and list a branch

You created a new branch named `raviteja`:

```bash
git checkout -b raviteja
```

This command creates the branch and switches to it.

List branches:

```bash
git branch
```

Your output:

```text
  master
* raviteja
```

The `*` indicates the branch you are currently using.

### Add changes in the feature branch

You edited `index.html` in the `raviteja` branch:

```html
<h1>welcome to my doomscrolling app</h1>
<h2>new update in your application</h2>
```

You then committed the changes:

```bash
git commit -m "new branch commit" index.html
```

Your output:

```text
[raviteja 0ea5ed5] new branch commit
1 file changed, 1 insertion(+)
```

Check the branch and commit history:

```bash
git branch
git log
```

At this point, `raviteja` contains the new commit, while `master` still points to the earlier commit.

---

## 7. Switch between branches

You used:

```bash
git checkout master
```

Output:

```text
Switched to branch 'master'
```

This switches the working directory to the `master` branch.

You can also use the newer command:

```bash
git switch master
```

**Remember:** `git checkout branch_name` and `git switch branch_name` can both switch to an existing branch. `git checkout -b branch_name` and `git switch -c branch_name` create a new branch and switch to it.

---

## 8. Merge a feature branch into the main branch

A merge brings the changes from another branch into the branch you are currently on.

Your practice sequence:

```bash
git checkout master
git merge raviteja
```

Output:

```text
Updating 6fba8f3..0ea5ed5
Fast-forward
 index.html | 1 +
 1 file changed, 1 insertion(+)
```

### What does fast-forward mean?

`master` had not received any new commits since the feature branch was created. The `raviteja` branch was ahead of `master`, so Git could move the `master` pointer forward to the feature branch commit.

After this merge, `master` includes the changes that were committed on `raviteja`.

**Important:** Run `git merge branch_name` while you are checked out on the branch that should receive the changes. In this example, you checked out `master` first, so `master` received the changes from `raviteja`.

---

## 9. Create separate commits and understand cherry-pick

You later created three files while working in `raviteja`:

```bash
touch aws azure gcp
```

You tried to stage them all:

```bash
git add *
```

You received:

```text
error: 'insta/' does not have a commit checked out
fatal: adding files failed
```

This was caused by the accidental nested repository created earlier. You then staged the files individually:

```bash
git add aws
git add azure
git add gcp
git status
```

You created separate commits:

```bash
git commit -m "aws" aws
git commit -m "azure" azure
git commit -m "gcp" gcp
```

The resulting commit IDs in your practice were:

| File | Commit ID |
|---|---|
| `aws` | `7f8c5bb` |
| `azure` | `45b7038` |
| `gcp` | `48f42cd` |

### What is cherry-pick?

`git cherry-pick` applies the changes introduced by a specific commit to the branch you are currently on.

It applies a **commit**, not a file directly. In your example, each commit contained one file, so cherry-picking the `aws` commit brought the `aws` file change into `master`.

### Check commit history

You tried two incorrect options:

```bash
git log --online
git log -online
```

Both returned an error:

```text
fatal: unrecognized argument
```

The correct command is:

```bash
git log --oneline
```

Your output:

```text
48f42cd (HEAD -> raviteja) gcp
45b7038 azure
7f8c5bb aws
0ea5ed5 (master) new branch commit
6fba8f3 first commit
```

### Cherry-pick only the `aws` commit

Switch to `master` and cherry-pick the `aws` commit:

```bash
git checkout master
git cherry-pick 7f8c5bb
```

Your output:

```text
[master 8c7bd6c] aws
Date: Sat Dec 26 15:14:20 2026 +0000
1 file changed, 0 insertions(+), 0 deletions(-)
create mode 100644 aws
```

Git created a new commit on `master`. The new commit ID is different from the original `7f8c5bb`, even though it applies the same change.

**Result:** The `aws` commit's change was applied to `master`. The `azure` and `gcp` commits were not cherry-picked.

---

## 10. Delete a branch

You tried to delete `raviteja` safely:

```bash
git branch -d raviteja
```

Git refused:

```text
error: the branch 'raviteja' is not fully merged
hint: If you are sure you want to delete it, run 'git branch -D raviteja'
```

### Why did Git show this error?

You had cherry-picked only the `aws` commit into `master`. The `azure` and `gcp` commits were still not merged into `master`.

Git therefore considered the `raviteja` branch not fully merged.

### Difference between `-d` and `-D`

| Command | Meaning |
|---|---|
| `git branch -d branch_name` | Safely deletes a branch if Git considers it merged |
| `git branch -D branch_name` | Force-deletes the branch even if it has unmerged commits |

You then ran:

```bash
git branch -D raviteja
```

Output:

```text
Deleted branch raviteja (was 48f42cd).
```

**Important:** Force-deleting a branch does not merge its unmerged commits. It removes the branch reference, so commits that are not reachable elsewhere may eventually become difficult to recover.

You also correctly noted that you cannot delete the branch you are currently using. Switch to another branch first.

---

## 11. Introduction to Git stash

### What is Git stash?

Git stash temporarily saves unfinished changes so you can switch to another task or branch without creating a commit.

Think about typing a long WhatsApp message:

1. You are typing a long message to a friend.
2. Your manager calls and asks you to attend an urgent meeting.
3. You save your unfinished message as a draft.
4. You attend the meeting.
5. After the meeting, you return and continue the previous message.

Git stash works in a similar way: it temporarily stores your unfinished working changes so you can return to them later.

### Important stash commands

| Command | Purpose |
|---|---|
| `git stash push -m "message"` | Save tracked working changes with a description |
| `git stash list` | List saved stashes |
| `git stash pop` | Apply the latest stash and remove it from the stash list if successful |
| `git stash apply` | Apply a stash but keep it in the stash list |
| `git stash drop` | Remove a stash entry |

> By default, Git stash saves changes to tracked files. To include untracked files, use `git stash push -u -m "message"`.

### Stash practice status

Your uploaded practice introduces the stash concept and starts preparing a branch, but it does **not** show a successful `git stash push`, `git stash list`, `git stash pop`, `git stash apply`, or `git stash drop` execution.

Therefore, Git stash is **introduced but not yet completed hands-on**. The next practice should verify each command with `git status` and `git stash list`.

---

## 12. Mistakes encountered and corrections

This section collects the command mistakes from your practice.

### Mistake 1: Running `git add` before initializing Git

Incorrect sequence:

```bash
git add index.html
```

Error:

```text
fatal: not a git repository (or any of the parent directories): .git
```

Correct sequence:

```bash
git init
git add index.html
```

**Reason:** Git must be initialized in the current project directory before you can stage files.

### Mistake 2: Creating a nested repository

Command used while already inside `insta`:

```bash
git init insta
```

This created `insta/insta/.git/` and later caused `git add *` to fail.

Correct command when already inside the intended project directory:

```bash
git init
```

### Mistake 3: Incorrect `git log` option

Incorrect:

```bash
git log --online
git log -online
```

Correct:

```bash
git log --oneline
```

### Mistake 4: Incorrect branch spelling

You tried:

```bash
git checkout ravietja
git checkout ravteja
```

Git reported:

```text
error: pathspec 'ravietja' did not match any file(s) known to git
error: pathspec 'ravteja' did not match any file(s) known to git
```

The actual branch name was `raviteja`.

Check exact names before switching:

```bash
git branch
git checkout raviteja
```

### Mistake 5: Switching to a branch before creating it

You tried:

```bash
git checkout teja
```

Git returned a pathspec error because the branch did not exist.

Create and switch in one command:

```bash
git checkout -b teja
```

Or use:

```bash
git switch -c teja
```

### Mistake 6: Incorrect commit syntax

You tried:

```bash
git commit "aws" aws
```

Correct general workflow:

```bash
git add aws
git commit -m "aws"
```

The `-m` option is required to provide a commit message. In your actual attempt, Git also reported that there was nothing new to commit because the file had already been committed.

### Mistake 7: Safe branch deletion failed

You tried:

```bash
git branch -d raviteja
```

Git refused because not all commits from that branch were merged. You then used:

```bash
git branch -D raviteja
```

This force-deleted the branch reference. Use `-D` only when you are sure you no longer need the unmerged work.

### Mistake 8: `git merge` returned `Already up to date`

You created `teja` from the current commit, switched to `master`, and merged `teja` without first creating a new commit on `teja`.

Git returned:

```text
Already up to date.
```

This is not an error. Both branches pointed to the same commit, so there were no new changes to merge.

To practise a real merge, make and commit a change on `teja` first:

```bash
git switch teja
# Edit a tracked file
git add index.html
git commit -m "Add update on teja branch"

git switch master
git merge teja
```

---

## 13. Full original terminal practice

The following section preserves the chronological practice commands, notes, and terminal outputs from your source document. The EC2 private IP has been replaced with `EC2-HOST`, and the email address has been replaced with `your-email@example.com`.

```text
Git branches:
A branch is a separate line of development in git. It allows developer to work on different features or changes without disturbing the main project.
For example, consider Instagram app.
  

1. Imagine Instagram is already working perfectly. (main branch)
2. Now developer want to add a new feature like dark mode. This is Feature branch
3. They created a separate bank and developed Dark Mode without disturbing the existing Instagram app.
4. After completing development, they test whether dark mode is working correctly.
5. If everything is good, they merge in it into the main branch and the new future becomes. Part of Instagram.
Remember:-
Main brand existing Instagram app.
FEATURE branch. New Dark Mode development.
Commit seal code changes.
Matt combine you feature with existing code.
In simple term, working separately, test safely merge together.

example
		verson 1: code
By default We push our files local machine to git. We have master our main branch. Default.

Create a folder. Example practice

[ec2-user@EC2-HOST ~]$ sudo -i
[root@EC2-HOST ~]# mkdir insta
[root@EC2-HOST ~]# cd insta
[root@EC2-HOST insta]# yum install git -y
Last metadata expiration check: 9:30:23 ago on Sat Dec 26 05:25:31 2026.
Package git-2.50.1-1.amzn2023.0.2.x86_64 is already installed.
Dependencies resolved.
Nothing to do.
Complete!
[root@EC2-HOST insta]# touch index.html
[root@EC2-HOST insta]# vim index.html
[root@EC2-HOST insta]# git add index.html
fatal: not a git repository (or any of the parent directories): .git
[root@EC2-HOST insta]# git init insta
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
Initialized empty Git repository in /root/insta/insta/.git/
[root@EC2-HOST insta]# ll -a
total 4
drwxr-xr-x. 3 root root  37 Dec 26 14:57 .
dr-xr-x---. 5 root root 199 Dec 26 14:56 ..
-rw-r--r--. 1 root root  41 Dec 26 14:56 index.html
drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta
[root@EC2-HOST insta]# git init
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
Initialized empty Git repository in /root/insta/.git/
[root@EC2-HOST insta]# ll -a
total 4
drwxr-xr-x. 4 root root  49 Dec 26 14:57 .
dr-xr-x---. 5 root root 199 Dec 26 14:56 ..
drwxr-xr-x. 6 root root 103 Dec 26 14:57 .git
-rw-r--r--. 1 root root  41 Dec 26 14:56 index.html
drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta
[root@EC2-HOST insta]# git add insta
error: 'insta/' does not have a commit checked out
fatal: adding files failed
[root@EC2-HOST insta]# git add index.html
[root@EC2-HOST insta]# git config --global user.name raviteja
[root@EC2-HOST insta]# git config --global user.email your-email@example.com
[root@EC2-HOST insta]# git commit -m"first commit" index.html
[master (root-commit) 6fba8f3] first commit
 1 file changed, 1 insertion(+)
 create mode 100644 index.html
[root@EC2-HOST insta]# git log
commit 6fba8f3879cc9ab12ee52c9e215dc59744b77d4e (HEAD -> master)
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 14:58:59 2026 +0000
    first commit
[root@EC2-HOST insta]#

git log here we used for see the branch  commit details


Now if we want to change the code. We never do in the master branch.
Instead of we create a new branch using these commands.


[root@EC2-HOST insta]# git checkout -b branch_name
[root@EC2-HOST insta]# git checkout -b raviteja

If you want to see the list of branches, run this command.

git branch

example :
[root@EC2-HOST insta]# git branch
  master
* raviteja
[root@EC2-HOST insta]# ll -a
total 4
drwxr-xr-x. 4 root root  49 Dec 26 14:57 .
dr-xr-x---. 5 root root 199 Dec 26 15:02 ..
drwxr-xr-x. 7 root root 150 Dec 26 15:01 .git
-rw-r--r--. 1 root root  41 Dec 26 14:56 index.html
drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta
add some content index.html in raviteja branch
[root@EC2-HOST insta]# vim index.html
[root@EC2-HOST insta]# cat -n index.html
     1  <h1>welcome to my doomscrolling app</h1>
     2  <h2>new update in your application</h2>
[root@EC2-HOST insta]#

After added data do git commit.
[root@EC2-HOST insta]# vim index.html
[root@EC2-HOST insta]# cat -n index.html
     1  <h1>welcome to my doomscrolling app</h1>
     2  <h2>new update in your application</h2>
[root@EC2-HOST insta]# git commit -m "new branch commit" index.html
[raviteja 0ea5ed5] new branch commit
 1 file changed, 1 insertion(+)
[root@EC2-HOST insta]#


1 file changed, 1 insertion(+)
[root@EC2-HOST insta]# git branch
  master
* raviteja
[root@EC2-HOST insta]# git log
commit 0ea5ed54790213d2b270f5e8e8f2f7a4993cd660 (HEAD -> raviteja)
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 15:05:13 2026 +0000
    new branch commit
commit 6fba8f3879cc9ab12ee52c9e215dc59744b77d4e (master)
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 14:58:59 2026 +0000
    first commit
[root@EC2-HOST insta]#

For changing the branch run this command.
git checkout branch_name
Git checkout master


example: [root@EC2-HOST insta]# git checkout master
Switched to branch 'master'

For example for above work we create a index.Html.
code v1------------- commit ---------------- master branch
Testing QA team


Commit along with code merge with master after we get confirmation from QA team.


Now we want to merge develop branch to master. Run this command.
git merge branch_name
git merge raviteja

example: [root@EC2-HOST insta]# git merge raviteja
Updating 6fba8f3..0ea5ed5
Fast-forward
 index.html | 1 +
 1 file changed, 1 insertion(+)
[root@EC2-HOST insta]#


We are able to match in master branch only. Not in develop branch. We are able to match. Ravi Teja Brand. Our current branch in master only, not in raviteja. 

After I go the raviteja branch and create a new files and commit that file.

[root@EC2-HOST insta]# touch aws azure gcp
[root@EC2-HOST insta]# git add *
error: 'insta/' does not have a commit checked out
fatal: adding files failed
[root@EC2-HOST insta]# git add aws
[root@EC2-HOST insta]# git add azure
[root@EC2-HOST insta]# git add gcp
[root@EC2-HOST insta]# git status
On branch raviteja
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   aws
        new file:   azure
        new file:   gcp
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        insta/
[root@EC2-HOST insta]# git commit -m "aws" aws
[raviteja 7f8c5bb] aws
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 aws
[root@EC2-HOST insta]# git commit -m "azure" azure
[raviteja 45b7038] azure
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 azure
[root@EC2-HOST insta]# git commit -m "gcp" gcp
[raviteja 48f42cd] gcp
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 gcp


Then go to master branch.
[root@EC2-HOST insta]# git checkout master
Switched to branch 'master'

Now I want merge only specific file that specific file have commit ID. With that I’d only. We can match specific commit. Into our master branch. From Raviteja branch to we are merging specific file to. Master branch.
git cherry-pick commit_id



    new branch commit
commit 6fba8f3879cc9ab12ee52c9e215dc59744b77d4e
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 14:58:59 2026 +0000
    first commit
[root@EC2-HOST insta]# git checkout ravietja
error: pathspec 'ravietja' did not match any file(s) known to git
[root@EC2-HOST insta]# git checkout ravteja
error: pathspec 'ravteja' did not match any file(s) known to git
[root@EC2-HOST insta]# git log
commit 0ea5ed54790213d2b270f5e8e8f2f7a4993cd660 (HEAD -> master)
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 15:05:13 2026 +0000
    new branch commit
commit 6fba8f3879cc9ab12ee52c9e215dc59744b77d4e
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 14:58:59 2026 +0000
    first commit
[root@EC2-HOST insta]# git checkout raviteja
Switched to branch 'raviteja'
[root@EC2-HOST insta]# git log
commit 48f42cd6f547a2003193423054c0a6a5d949e324 (HEAD -> raviteja)
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 15:14:45 2026 +0000
    gcp
commit 45b7038840f1c5fb66c10fa4c8ea5a233685746b
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 15:14:32 2026 +0000
    azure
commit 7f8c5bbb688fc70d4178ef87e83a70ddcfab14e0
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 15:14:20 2026 +0000
    aws
commit 0ea5ed54790213d2b270f5e8e8f2f7a4993cd660 (master)
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 15:05:13 2026 +0000
    new branch commit
commit 6fba8f3879cc9ab12ee52c9e215dc59744b77d4e
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 14:58:59 2026 +0000


now I want merge the aws file into master branch

git cherry-pick 

example :
[root@EC2-HOST insta]# git log --online
fatal: unrecognized argument: --online
[root@EC2-HOST insta]# git log -online
fatal: unrecognized argument: -online
[root@EC2-HOST insta]# git log --oneline
48f42cd (HEAD -> raviteja) gcp
45b7038 azure
7f8c5bb aws
0ea5ed5 (master) new branch commit
6fba8f3 first commit
[root@EC2-HOST insta]# git commit "aws" aws
On branch raviteja
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        insta/
nothing added to commit but untracked files present (use "git add" to track)
[root@EC2-HOST insta]# git checkout master
Switched to branch 'master'
[root@EC2-HOST insta]# git cherry-pick 7f8c5bb
[master 8c7bd6c] aws
 Date: Sat Dec 26 15:14:20 2026 +0000
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 aws
[root@EC2-HOST insta]# git log
commit 8c7bd6c14fa0adfd695d17bc2ec1ebe5df80fc51 (HEAD -> master)
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 15:14:20 2026 +0000
    aws
commit 0ea5ed54790213d2b270f5e8e8f2f7a4993cd660
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 15:05:13 2026 +0000
    new branch commit
commit 6fba8f3879cc9ab12ee52c9e215dc59744b77d4e
Author: raviteja <your-email@example.com>
Date:   Sat Dec 26 14:58:59 2026 +0000
    first commit
[root@EC2-HOST insta]# git status
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        insta/
nothing added to commit but untracked files present (use "git add" to track)
[root@EC2-HOST insta]# ll -a
total 4
drwxr-xr-x. 4 root root  60 Dec 26 15:23 .
dr-xr-x---. 5 root root 199 Dec 26 15:23 ..
drwxr-xr-x. 7 root root 185 Dec 26 15:24 .git
-rw-r--r--. 1 root root   0 Dec 26 15:23 aws
-rw-r--r--. 1 root root  81 Dec 26 15:11 index.html
drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta


Now I want to delete the branch run this command.

git branch -d branch name


drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta
[root@EC2-HOST insta]# git branch -d raviteja
error: the branch 'raviteja' is not fully merged
hint: If you are sure you want to delete it, run 'git branch -D raviteja'
hint: Disable this message with "git config set advice.forceDeleteBranch false"


Here we got error. Reason is we not fully committed. All brands file into master file. We only commit one file only match 1 file from ravi teja branch to master branch. The file name is AWS remaining other GCP are. Not matching to the. Master branch that’s why it’s showing error for deleting the raviteja branch. If we want to delete the ravi teja branch means we run this command git branch-D ravite Here capital D means forcefully delete.

[root@EC2-HOST insta]# git branch -D raviteja
Deleted branch raviteja (was 48f42cd).
And also we cannot delete the current branch, we need to change other branch then delete the. Branch specific branch.


stash (git stash):
Git stash is a. Feature. That temporary save. Our unfinished changes without committing them. It allows you to switch another task and return. Our previous work.
git stash = tempory save unfisnised work
For example.:
Imagine we are typing a long Whatsapp message to our friend. And suddenly our manager calls you and ask you attend an urgent meeting.
What will you do?
1. You are typing a long message.
2. Suddenly an urgent call came from manager.
3. You save your unfinished message as a draft.
4. You attend the manager meeting.
5. After the meeting you return and continue type your. Previous message.


Now go to master branch and create a new branch using git checkout -b branch name
[root@EC2-HOST insta]# git checkout teja
error: pathspec 'teja' did not match any file(s) known to git
[root@EC2-HOST insta]# git checkout -b teja
Switched to a new branch 'teja'
[root@EC2-HOST insta]#
Now create a new data index HTML.

error: pathspec 'teja' did not match any file(s) known to git
[root@EC2-HOST insta]# git checkout -b teja
Switched to a new branch 'teja'
[root@EC2-HOST insta]# git checkout master
Switched to branch 'master'
[root@EC2-HOST insta]# git merge teja
Already up to date.
[root@EC2-HOST insta]# git checkout teja
Switched to branch 'teja'
[root@EC2-HOST insta]# ll -a
total 4
drwxr-xr-x. 4 root root  60 Dec 26 15:23 .
dr-xr-x---. 5 root root 199 Dec 26 15:31 ..
drwxr-xr-x. 7 root root 167 Dec 26 15:33 .git
-rw-r--r--. 1 root root   0 Dec 26 15:23 aws
-rw-r--r--. 1 root root  81 Dec 26 15:11 index.html
drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta
[root@EC2-HOST insta]# [root@EC2-HOST insta]# git checkout teja
error: pathspec 'teja' did not match any file(s) known to git
[root@EC2-HOST insta]# git checkout -b teja
Switched to a new branch 'teja'
[root@EC2-HOST insta]# git checkout master
Switched to branch 'master'
[root@EC2-HOST insta]# git merge teja
Already up to date.
[root@EC2-HOST insta]# git checkout teja
Switched to branch 'teja'
[root@EC2-HOST insta]# ll -a
total 4
drwxr-xr-x. 4 root root  60 Dec 26 15:23 .
dr-xr-x---. 5 root root 199 Dec 26 15:31 ..
drwxr-xr-x. 7 root root 167 Dec 26 15:33 .git
-rw-r--r--. 1 root root   0 Dec 26 15:23 aws
-rw-r--r--. 1 root root  81 Dec 26 15:11 index.html
drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta
[root@EC2-HOST insta]#
qq^C


Now create a new data in. alreadyexistingindex.Html file using. Vim command.

[root@EC2-HOST insta]# ll -a
total 4
drwxr-xr-x. 4 root root  60 Dec 26 15:23 .
dr-xr-x---. 5 root root 199 Dec 26 15:33 ..
drwxr-xr-x. 7 root root 167 Dec 26 15:33 .git
-rw-r--r--. 1 root root   0 Dec 26 15:23 aws
-rw-r--r--. 1 root root  81 Dec 26 15:11 index.html
drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta
[root@EC2-HOST insta]# vim index.html
[root@EC2-HOST insta]# cat -n index.html
     1  <h1>welcome to my doomscrolling app</h1>
     2  <h2>new update in your application</h2>
     3  <h3>welocme new update here</h3>

Now try to change the. Brand go to master branch.

Here we got error Y means without committing new data we are not able to. Change the brand. Here we use the. Git stash Comment for temporary saving data and change branch teja to master.
```

---

## 14. Quick command reference

| Command | Purpose |
|---|---|
| `sudo -i` | Open a root login shell |
| `mkdir insta` | Create the project directory |
| `cd insta` | Move into the project directory |
| `yum install git -y` | Install Git on Amazon Linux |
| `git init` | Initialize Git in the current directory |
| `ll -a` | List all files, including hidden files |
| `touch index.html` | Create an empty file |
| `vim index.html` | Open a file in Vim |
| `git config --global user.name "Name"` | Set global Git author name |
| `git config --global user.email "email"` | Set global Git author email |
| `git add filename` | Stage a file |
| `git commit -m "message"` | Create a commit from staged changes |
| `git log` | Display commit history |
| `git log --oneline` | Display compact commit history |
| `git branch` | List local branches |
| `git checkout -b name` | Create and switch to a branch |
| `git checkout name` | Switch to an existing branch |
| `git switch name` | Switch to an existing branch |
| `git switch -c name` | Create and switch to a branch |
| `git merge branch_name` | Merge another branch into the current branch |
| `git cherry-pick commit_id` | Apply one commit to the current branch |
| `git branch -d name` | Safely delete a merged branch |
| `git branch -D name` | Force-delete a branch |
| `git stash push -m "message"` | Stash tracked working changes |
| `git stash list` | List saved stashes |
| `git stash pop` | Apply and remove the latest stash |
| `git stash apply` | Apply a stash and keep it |
| `git stash drop` | Remove a stash entry |

---

## 15. Suggested screenshots and diagrams for GitHub

You can add these pictures to make the repository notes easier to understand.

1. **Git branching workflow** — Show `master` splitting into a feature branch, commits being added, and the feature branch merging back.
   - Suggested filename: `git-branching-workflow.png`

2. **Git merge vs cherry-pick** — Show a full branch merge compared with selecting one commit from another branch.
   - Suggested filename: `git-merge-vs-cherry-pick.png`

3. **Git branch deletion** — Show the difference between safe deletion (`-d`) and force deletion (`-D`).
   - Suggested filename: `git-branch-delete.png`

4. **Git stash workflow** — Show working changes being stashed, switching to another task, returning, and restoring the changes.
   - Suggested filename: `git-stash-workflow.png`

5. **Terminal screenshots** — Capture your own successful outputs for `git branch`, `git log --oneline`, `git merge`, `git cherry-pick`, and the completed stash commands.

---

## 16. Practice tasks

Complete these tasks in a separate test repository:

1. Create a directory named `git-branch-lab` and initialize Git.
2. Create `index.html`, add content, and make the first commit.
3. Create a branch named `feature-login`.
4. Edit `index.html` in `feature-login` and make a commit.
5. Switch to `master` and merge `feature-login`.
6. Create another branch and make three separate commits.
7. Cherry-pick only the second commit into `master`.
8. Try `git branch -d` on a branch that still has unmerged commits. Observe Git's warning.
9. Use `git branch -D` only after confirming that you do not need the unmerged work.
10. Create an uncommitted modification and practise `git stash push -m "my unfinished work"`.
11. Verify it with `git stash list`.
12. Practise both `git stash pop` and `git stash apply` in separate attempts.
13. Practise `git stash drop` after confirming which stash entry you want to remove.

> Use a disposable repository for experiments. Do not force-delete branches or discard changes if they contain work you need.

---

## 17. Learning status

- [x] Understand why Git branches are used.
- [x] Initialize a repository and create the first commit.
- [x] Create and list branches.
- [x] Switch between branches.
- [x] Commit changes on a feature branch.
- [x] Merge a feature branch into `master`.
- [x] Understand fast-forward merge output.
- [x] Create separate commits for files.
- [x] Cherry-pick a specific commit.
- [x] Understand safe and force branch deletion.
- [x] Understand the purpose of Git stash.
- [ ] Complete the Git stash hands-on commands and verify their outputs.

**Next topic to continue:** Complete Git stash practical (`push`, `list`, `pop`, `apply`, and `drop`).
