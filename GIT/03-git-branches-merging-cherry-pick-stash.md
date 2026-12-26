# Git Branches, Merging, Cherry-Pick, and Git Stash

**Practice date:** 26 December 2026  
**Environment:** Amazon Linux 2023 EC2 instance  
**Repository/folder used:** `insta`

> **Privacy cleanup:** The EC2 private IP address from the terminal prompts has been replaced with the hostname `aws-linux-ec2`. The email address in Git output has been replaced with `your-email@example.com`. The remaining practice commands, examples, outputs, branch names, and commit IDs are retained from the original notes.

## 1. Today's topics

- What Git branches are and why developers use them.
- Creating and listing branches.
- Switching between branches.
- Committing changes in a feature branch.
- Merging a feature branch into the main branch.
- Cherry-picking a specific commit.
- Deleting branches safely and forcefully.
- Introduction to Git stash. **The stash hands-on exercise is not yet completed.**

## 2. Git branches – concept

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


## 3.1 Initialize the repository and make the first commit

```text
By default We push our files local machine to git. We have master our main branch. Default.

Create a folder. Example practice

[ec2-user@aws-linux-ec2 ~]$ sudo -i
```

```text
[root@aws-linux-ec2 ~]# mkdir insta
```

```text
[root@aws-linux-ec2 ~]# cd insta
```

```text
[root@aws-linux-ec2 insta]# yum install git -y
```

Last metadata expiration check: 9:30:23 ago on Sat Dec 26 05:25:31 2026.

Package git-2.50.1-1.amzn2023.0.2.x86_64 is already installed.

Dependencies resolved.

Nothing to do.

Complete!

```text
[root@aws-linux-ec2 insta]# touch index.html
```

```text
[root@aws-linux-ec2 insta]# vim index.html
```

```text
[root@aws-linux-ec2 insta]# git add index.html
```

```text
fatal: not a git repository (or any of the parent directories): .git
```

```text
[root@aws-linux-ec2 insta]# git init insta
```

```text
hint: Using 'master' as the name for the initial branch. This default branch name
```

```text
hint: is subject to change. To configure the initial branch name to use in all
```

```text
hint: of your new repositories, which will suppress this warning, call:
```

```text
hint:
```

```text
hint:   git config --global init.defaultBranch <name>
```

```text
hint:
```

```text
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
```

```text
hint: 'development'. The just-created branch can be renamed via this command:
```

```text
hint:
```

```text
hint:   git branch -m <name>
```

```text
hint:
```

```text
hint: Disable this message with "git config set advice.defaultBranchName false"
```

```text
Initialized empty Git repository in /root/insta/insta/.git/
```

```text
[root@aws-linux-ec2 insta]# ll -a
```

total 4

drwxr-xr-x. 3 root root  37 Dec 26 14:57 .

dr-xr-x---. 5 root root 199 Dec 26 14:56 ..

-rw-r--r--. 1 root root  41 Dec 26 14:56 index.html

drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta

```text
[root@aws-linux-ec2 insta]# git init
```

```text
hint: Using 'master' as the name for the initial branch. This default branch name
```

```text
hint: is subject to change. To configure the initial branch name to use in all
```

```text
hint: of your new repositories, which will suppress this warning, call:
```

```text
hint:
```

```text
hint:   git config --global init.defaultBranch <name>
```

```text
hint:
```

```text
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
```

```text
hint: 'development'. The just-created branch can be renamed via this command:
```

```text
hint:
```

```text
hint:   git branch -m <name>
```

```text
hint:
```

```text
hint: Disable this message with "git config set advice.defaultBranchName false"
```

```text
Initialized empty Git repository in /root/insta/.git/
```

```text
[root@aws-linux-ec2 insta]# ll -a
```

total 4

drwxr-xr-x. 4 root root  49 Dec 26 14:57 .

dr-xr-x---. 5 root root 199 Dec 26 14:56 ..

drwxr-xr-x. 6 root root 103 Dec 26 14:57 .git

-rw-r--r--. 1 root root  41 Dec 26 14:56 index.html

drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta

```text
[root@aws-linux-ec2 insta]# git add insta
```

```text
error: 'insta/' does not have a commit checked out
```

```text
fatal: adding files failed
```

```text
[root@aws-linux-ec2 insta]# git add index.html
```

```text
[root@aws-linux-ec2 insta]# git config --global user.name raviteja
```

```text
[root@aws-linux-ec2 insta]# git config --global user.email your-email@example.com
```

```text
[root@aws-linux-ec2 insta]# git commit -m"first commit" index.html
```

[master (root-commit) 6fba8f3] first commit

1 file changed, 1 insertion(+)

create mode 100644 index.html

```text
[root@aws-linux-ec2 insta]# git log
```

```text
commit 6fba8f3879cc9ab12ee52c9e215dc59744b77d4e (HEAD -> master)
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 14:58:59 2026 +0000

first commit

```text
[root@aws-linux-ec2 insta]#

git log here we used for see the branch  commit details


Now if we want to change the code. We never do in the master branch.
Instead of we create a new branch using these commands.


[root@aws-linux-ec2 insta]# git checkout -b branch_name
```

```text
[root@aws-linux-ec2 insta]# git checkout -b raviteja

If you want to see the list of branches, run this command.

git branch

example :
[root@aws-linux-ec2 insta]# git branch
```

master

* raviteja

```text
[root@aws-linux-ec2 insta]# ll -a
```

total 4

drwxr-xr-x. 4 root root  49 Dec 26 14:57 .

dr-xr-x---. 5 root root 199 Dec 26 15:02 ..

drwxr-xr-x. 7 root root 150 Dec 26 15:01 .git

-rw-r--r--. 1 root root  41 Dec 26 14:56 index.html

drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta
add some content index.html in raviteja branch

```text
[root@aws-linux-ec2 insta]# vim index.html
```

```text
[root@aws-linux-ec2 insta]# cat -n index.html
```

1  <h1>welcome to my doomscrolling app</h1>

2  <h2>new update in your application</h2>

```text
[root@aws-linux-ec2 insta]#

After added data do git commit.
[root@aws-linux-ec2 insta]# vim index.html
```

```text
[root@aws-linux-ec2 insta]# cat -n index.html
```

1  <h1>welcome to my doomscrolling app</h1>

2  <h2>new update in your application</h2>

```text
[root@aws-linux-ec2 insta]# git commit -m "new branch commit" index.html
```

[raviteja 0ea5ed5] new branch commit

1 file changed, 1 insertion(+)

```text
[root@aws-linux-ec2 insta]#


1 file changed, 1 insertion(+)
```

```text
[root@aws-linux-ec2 insta]# git branch
```

master

* raviteja

```text
[root@aws-linux-ec2 insta]# git log
```

```text
commit 0ea5ed54790213d2b270f5e8e8f2f7a4993cd660 (HEAD -> raviteja)
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 15:05:13 2026 +0000

new branch commit

```text
commit 6fba8f3879cc9ab12ee52c9e215dc59744b77d4e (master)
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 14:58:59 2026 +0000

first commit

```text
[root@aws-linux-ec2 insta]#
```


## 3.3 Switch branches and merge

For changing the branch run this command.
git checkout branch_name

```text
Git checkout master


example: [root@aws-linux-ec2 insta]# git checkout master
```

```text
Switched to branch 'master'

For example for above work we create a index.Html.
code v1------------- commit ---------------- master branch
```

Testing QA team

```text
Commit along with code merge with master after we get confirmation from QA team.


Now we want to merge develop branch to master. Run this command.
git merge branch_name
git merge raviteja

example: [root@aws-linux-ec2 insta]# git merge raviteja
```

Updating 6fba8f3..0ea5ed5

Fast-forward

index.html | 1 +

1 file changed, 1 insertion(+)

```text
[root@aws-linux-ec2 insta]#
```


## 3.4 Create separate files and commits

```text
We are able to match in master branch only. Not in develop branch. We are able to match. Ravi Teja Brand. Our current branch in master only, not in raviteja. 

After I go the raviteja branch and create a new files and commit that file.

[root@aws-linux-ec2 insta]# touch aws azure gcp
```

```text
[root@aws-linux-ec2 insta]# git add *
```

```text
error: 'insta/' does not have a commit checked out
```

```text
fatal: adding files failed
```

```text
[root@aws-linux-ec2 insta]# git add aws
```

```text
[root@aws-linux-ec2 insta]# git add azure
```

```text
[root@aws-linux-ec2 insta]# git add gcp
```

```text
[root@aws-linux-ec2 insta]# git status
```

```text
On branch raviteja
```

Changes to be committed:

(use "git restore --staged <file>..." to unstage)

new file:   aws

new file:   azure

new file:   gcp

Untracked files:

(use "git add <file>..." to include in what will be committed)

insta/

```text
[root@aws-linux-ec2 insta]# git commit -m "aws" aws
```

[raviteja 7f8c5bb] aws

1 file changed, 0 insertions(+), 0 deletions(-)

create mode 100644 aws

```text
[root@aws-linux-ec2 insta]# git commit -m "azure" azure
```

[raviteja 45b7038] azure

1 file changed, 0 insertions(+), 0 deletions(-)

create mode 100644 azure

```text
[root@aws-linux-ec2 insta]# git commit -m "gcp" gcp
```

[raviteja 48f42cd] gcp

1 file changed, 0 insertions(+), 0 deletions(-)

create mode 100644 gcp


## 3.5 Cherry-pick a specific commit

```text
Then go to master branch.
[root@aws-linux-ec2 insta]# git checkout master
```

```text
Switched to branch 'master'
```

Now I want merge only specific file that specific file have commit ID. With that I’d only. We can match specific commit. Into our master branch. From Raviteja branch to we are merging specific file to. Master branch.
git cherry-pick commit_id



    new branch commit

```text
commit 6fba8f3879cc9ab12ee52c9e215dc59744b77d4e
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 14:58:59 2026 +0000

first commit

```text
[root@aws-linux-ec2 insta]# git checkout ravietja
```

```text
error: pathspec 'ravietja' did not match any file(s) known to git
```

```text
[root@aws-linux-ec2 insta]# git checkout ravteja
```

```text
error: pathspec 'ravteja' did not match any file(s) known to git
```

```text
[root@aws-linux-ec2 insta]# git log
```

```text
commit 0ea5ed54790213d2b270f5e8e8f2f7a4993cd660 (HEAD -> master)
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 15:05:13 2026 +0000

new branch commit

```text
commit 6fba8f3879cc9ab12ee52c9e215dc59744b77d4e
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 14:58:59 2026 +0000

first commit

```text
[root@aws-linux-ec2 insta]# git checkout raviteja
```

```text
Switched to branch 'raviteja'
```

```text
[root@aws-linux-ec2 insta]# git log
```

```text
commit 48f42cd6f547a2003193423054c0a6a5d949e324 (HEAD -> raviteja)
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 15:14:45 2026 +0000

gcp

```text
commit 45b7038840f1c5fb66c10fa4c8ea5a233685746b
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 15:14:32 2026 +0000

azure

```text
commit 7f8c5bbb688fc70d4178ef87e83a70ddcfab14e0
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 15:14:20 2026 +0000

aws

```text
commit 0ea5ed54790213d2b270f5e8e8f2f7a4993cd660 (master)
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 15:05:13 2026 +0000

new branch commit

```text
commit 6fba8f3879cc9ab12ee52c9e215dc59744b77d4e
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 14:58:59 2026 +0000

now I want merge the aws file into master branch

git cherry-pick 

example :

```text
[root@aws-linux-ec2 insta]# git log --online
```

```text
fatal: unrecognized argument: --online
```

```text
[root@aws-linux-ec2 insta]# git log -online
```

```text
fatal: unrecognized argument: -online
```

```text
[root@aws-linux-ec2 insta]# git log --oneline
```

```text
48f42cd (HEAD -> raviteja) gcp
```

45b7038 azure

7f8c5bb aws

```text
0ea5ed5 (master) new branch commit
```

6fba8f3 first commit

```text
[root@aws-linux-ec2 insta]# git commit "aws" aws
```

```text
On branch raviteja
```

Untracked files:

(use "git add <file>..." to include in what will be committed)

insta/

nothing added to commit but untracked files present (use "git add" to track)

```text
[root@aws-linux-ec2 insta]# git checkout master
```

```text
Switched to branch 'master'
```

```text
[root@aws-linux-ec2 insta]# git cherry-pick 7f8c5bb
```

[master 8c7bd6c] aws

Date: Sat Dec 26 15:14:20 2026 +0000

1 file changed, 0 insertions(+), 0 deletions(-)

create mode 100644 aws

```text
[root@aws-linux-ec2 insta]# git log
```

```text
commit 8c7bd6c14fa0adfd695d17bc2ec1ebe5df80fc51 (HEAD -> master)
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 15:14:20 2026 +0000

aws

```text
commit 0ea5ed54790213d2b270f5e8e8f2f7a4993cd660
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 15:05:13 2026 +0000

new branch commit

```text
commit 6fba8f3879cc9ab12ee52c9e215dc59744b77d4e
```

Author: Your Name <your-email@example.com>

Date:   Sat Dec 26 14:58:59 2026 +0000

first commit

```text
[root@aws-linux-ec2 insta]# git status
```

```text
On branch master
```

Untracked files:

(use "git add <file>..." to include in what will be committed)

insta/

nothing added to commit but untracked files present (use "git add" to track)

```text
[root@aws-linux-ec2 insta]# ll -a
```

total 4

drwxr-xr-x. 4 root root  60 Dec 26 15:23 .

dr-xr-x---. 5 root root 199 Dec 26 15:23 ..

drwxr-xr-x. 7 root root 185 Dec 26 15:24 .git

-rw-r--r--. 1 root root   0 Dec 26 15:23 aws

-rw-r--r--. 1 root root  81 Dec 26 15:11 index.html

drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta


## 3.6 Delete a branch

Now I want to delete the branch run this command.

git branch -d branch name


drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta

```text
[root@aws-linux-ec2 insta]# git branch -d raviteja
```

```text
error: the branch 'raviteja' is not fully merged
```

```text
hint: If you are sure you want to delete it, run 'git branch -D raviteja'
```

```text
hint: Disable this message with "git config set advice.forceDeleteBranch false"
```

```text
Here we got error. Reason is we not fully committed. All brands file into master file. We only commit one file only match 1 file from ravi teja branch to master branch. The file name is AWS remaining other GCP are. Not matching to the. Master branch that’s why it’s showing error for deleting the raviteja branch. If we want to delete the ravi teja branch means we run this command git branch-D ravite Here capital D means forcefully delete.

[root@aws-linux-ec2 insta]# git branch -D raviteja
```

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

```text
[root@aws-linux-ec2 insta]# git checkout teja
```

```text
error: pathspec 'teja' did not match any file(s) known to git
```

```text
[root@aws-linux-ec2 insta]# git checkout -b teja
```

```text
Switched to a new branch 'teja'
```

```text
[root@aws-linux-ec2 insta]#
```


## 3.8 Continue the stash exercise

```text
Now create a new data index HTML.

error: pathspec 'teja' did not match any file(s) known to git
```

```text
[root@aws-linux-ec2 insta]# git checkout -b teja
```

```text
Switched to a new branch 'teja'
```

```text
[root@aws-linux-ec2 insta]# git checkout master
```

```text
Switched to branch 'master'
```

```text
[root@aws-linux-ec2 insta]# git merge teja
```

Already up to date.

```text
[root@aws-linux-ec2 insta]# git checkout teja
```

```text
Switched to branch 'teja'
```

```text
[root@aws-linux-ec2 insta]# ll -a
```

total 4

drwxr-xr-x. 4 root root  60 Dec 26 15:23 .

dr-xr-x---. 5 root root 199 Dec 26 15:31 ..

drwxr-xr-x. 7 root root 167 Dec 26 15:33 .git

-rw-r--r--. 1 root root   0 Dec 26 15:23 aws

-rw-r--r--. 1 root root  81 Dec 26 15:11 index.html

drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta

```text
[root@aws-linux-ec2 insta]# [root@aws-linux-ec2 insta]# git checkout teja
```

```text
error: pathspec 'teja' did not match any file(s) known to git
```

```text
[root@aws-linux-ec2 insta]# git checkout -b teja
```

```text
Switched to a new branch 'teja'
```

```text
[root@aws-linux-ec2 insta]# git checkout master
```

```text
Switched to branch 'master'
```

```text
[root@aws-linux-ec2 insta]# git merge teja
```

Already up to date.

```text
[root@aws-linux-ec2 insta]# git checkout teja
```

```text
Switched to branch 'teja'
```

```text
[root@aws-linux-ec2 insta]# ll -a
```

total 4

drwxr-xr-x. 4 root root  60 Dec 26 15:23 .

dr-xr-x---. 5 root root 199 Dec 26 15:31 ..

drwxr-xr-x. 7 root root 167 Dec 26 15:33 .git

-rw-r--r--. 1 root root   0 Dec 26 15:23 aws

-rw-r--r--. 1 root root  81 Dec 26 15:11 index.html

drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta

```text
[root@aws-linux-ec2 insta]#
```

qq^C


## 3.8 Continue the stash exercise

```text
Now create a new data in. alreadyexistingindex.Html file using. Vim command.

[root@aws-linux-ec2 insta]# ll -a
```

total 4

drwxr-xr-x. 4 root root  60 Dec 26 15:23 .

dr-xr-x---. 5 root root 199 Dec 26 15:33 ..

drwxr-xr-x. 7 root root 167 Dec 26 15:33 .git

-rw-r--r--. 1 root root   0 Dec 26 15:23 aws

-rw-r--r--. 1 root root  81 Dec 26 15:11 index.html

drwxr-xr-x. 3 root root  18 Dec 26 14:57 insta

```text
[root@aws-linux-ec2 insta]# vim index.html
```

```text
[root@aws-linux-ec2 insta]# cat -n index.html
```

1  <h1>welcome to my doomscrolling app</h1>

2  <h2>new update in your application</h2>

3  <h3>welocme new update here</h3>

Now try to change the. Brand go to master branch.

Here we got error Y means without committing new data we are not able to. Change the brand. Here we use the. Git stash Comment for temporary saving data and change branch teja to master.


## 4. Important corrections and lessons from this practice

### 4.1 `git add` before `git init`

**Practised command:**
```bash
git add index.html
```
**Observed error:** `fatal: not a git repository ...`

**Why:** Git had not been initialized in the current directory.

**Correct sequence:**
```bash
git init
git add index.html
git commit -m "first commit"
```

### 4.2 Accidental nested repository

You ran `git init insta` while already inside the `insta` directory. That created another repository at `insta/insta/.git/`. Later, `git add insta` and `git add *` reported:

```text
error: 'insta/' does not have a commit checked out
fatal: adding files failed
```

**Why:** The outer repository saw the inner `insta` directory as a nested Git repository.

**Lesson:** When you are already inside the intended project directory, run `git init`, not `git init insta`. Check the location with:
```bash
pwd
ls -la
```

If the nested repository is accidental and contains no work you need, inspect it carefully before removing its `.git` directory. Do not delete a repository's `.git` directory unless you are certain it is the unwanted nested repository.

### 4.3 `git log --oneline` spelling

Incorrect:
```bash
git log --online
git log -online
```
Correct:
```bash
git log --oneline
```
The option is `--oneline` (two hyphens and the word `oneline`).

### 4.4 Incorrect commit syntax

Incorrect:
```bash
git commit "aws" aws
```
Correct general workflow:
```bash
git add aws
git commit -m "aws"
```
In your practice, `aws` had already been committed earlier, so Git correctly reported that there was nothing new to commit. The `-m` option introduces the commit message.

### 4.5 Branch-name spelling

You tried `ravietja` and `ravteja`, but the branch was named `raviteja`.

Check exact branch names:
```bash
git branch
```
Then switch using the exact name:
```bash
git switch raviteja
```

### 4.6 Switching to a branch that does not exist

You tried:
```bash
git checkout teja
```
and received a pathspec error because the branch did not exist yet.

Create and switch in one command:
```bash
git switch -c teja
```
Equivalent older command:
```bash
git checkout -b teja
```

### 4.7 Why `git merge` said `Already up to date`

A branch created with `git checkout -b teja` starts from the current commit. If you switch to `master` and merge `teja` before making any new commit on `teja`, Git has no new commits to bring into `master`. Therefore, `Already up to date` is expected.

To practise a real merge:
```bash
git switch -c teja
# Make a change to a tracked file
git add index.html
git commit -m "Add update on teja branch"
git switch master
git merge teja
```

### 4.8 Why safe branch deletion failed

You ran:
```bash
git branch -d raviteja
```
Git refused because the branch still contained commits that were not merged into `master`. You cherry-picked only the `aws` commit; the `azure` and `gcp` commits were not merged.

- `git branch -d raviteja` – safe deletion; Git refuses if it considers the branch unmerged.
- `git branch -D raviteja` – force deletion; can discard the branch reference to unmerged work.

You used `-D` successfully. Remember that force deletion does not merge or preserve the unmerged work for you.

### 4.9 Cherry-pick applies a commit, not a selected file

Your practice used:
```bash
git switch master
git cherry-pick 7f8c5bb
```
This applied the changes from commit `7f8c5bb` (the `aws` commit) onto `master`, creating a new commit with a different commit ID. Cherry-pick works on a **commit**, not directly on a filename. In this example the commit happened to contain only the `aws` file.

## 5. Git stash – concept and next hands-on steps

Your notes introduce stash using the WhatsApp draft example: save unfinished work temporarily, handle an urgent task, then return to the unfinished message.

**Important:** The uploaded practice ends before a successful `git stash` command and its output. So stash is introduced, but the hands-on exercise is still pending.

Continue from a branch with a tracked file change:

```bash
git status
git stash push -m "unfinished index page update"
git stash list
git status
```

Bring the latest stash back and remove it from the stash list:
```bash
git stash pop
```

Or apply it while keeping the stash entry:
```bash
git stash apply
```

Remove a stash entry only when you are sure you no longer need it:
```bash
git stash drop
```

**Practice note:** `git stash` normally saves changes to tracked files. For new untracked files, use `git stash push -u -m "message"` if you also want to stash them.

## 6. Quick command reference

| Command | Purpose |
|---|---|
| `git init` | Initialize a repository in the current directory |
| `git status` | Show working-tree and staging status |
| `git add index.html` | Stage a file |
| `git commit -m "message"` | Create a commit |
| `git log` | Show commit history |
| `git log --oneline` | Show compact commit history |
| `git branch` | List local branches |
| `git branch name` | Create a branch |
| `git switch name` | Switch to an existing branch |
| `git switch -c name` | Create and switch to a branch |
| `git merge name` | Merge the named branch into the current branch |
| `git cherry-pick commit_id` | Apply a specific commit to the current branch |
| `git branch -d name` | Safely delete a merged branch |
| `git branch -D name` | Force-delete a branch |
| `git stash push -m "message"` | Stash tracked working changes with a description |
| `git stash list` | List saved stashes |
| `git stash pop` | Apply and remove the latest stash |
| `git stash apply` | Apply a stash but keep it in the list |
| `git stash drop` | Delete a stash entry |

## 7. Suggested pictures for the GitHub repository

You can create or add these diagrams/screenshots to make the notes easier to understand:

1. **Branching diagram:** `master` and `feature` branches splitting from a common commit, then merging.
2. **Merge vs cherry-pick diagram:** merge brings branch history together; cherry-pick applies one selected commit.
3. **Git stash workflow:** working changes → stash → switch branch / urgent task → return → pop stash.
4. **Terminal screenshots:** `git branch`, `git log --oneline`, successful `git merge`, and successful `git cherry-pick`.

Suggested image filenames:
- `git-branching-workflow.png`
- `git-merge-vs-cherry-pick.png`
- `git-stash-workflow.png`

## 8. Learning status

- [x] Create a repository and make commits.
- [x] Create and switch branches.
- [x] Merge a feature branch.
- [x] Cherry-pick a specific commit.
- [x] Understand safe and force branch deletion.
- [ ] Complete a successful Git stash exercise (`push`, `list`, `pop`, `apply`, and `drop`).

**Do not mark Git stash as completed until you run the commands and review their outputs.**
