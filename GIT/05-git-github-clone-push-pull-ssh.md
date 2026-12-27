# Git and GitHub – Remote Repositories, Clone, Push, Pull, Pull Requests and SSH

**Practice date:** 27 December 2026  
**Environment:** Amazon Linux EC2  
**Repository:** `devops-learning-repo`

## 1. Real-world developer collaboration

In production, developers often work with an existing repository. Each developer clones it to their local machine, makes changes, commits them and pushes them to GitHub. Other developers pull the latest changes.

```mermaid
flowchart TD
    R[GitHub remote repository]
    R -->|First time: git clone| A[Developer 1 local repository]
    R -->|First time: git clone| B[Developer 2 local repository]
    A -->|git push| R
    B -->|git push| R
    R -->|git pull| A
    R -->|git pull| B
```

- `git clone`: Download an existing repository for the first time.
- `git push`: Upload local commits to the remote repository.
- `git pull`: Fetch remote changes and integrate them into the current local branch.

**Reference picture 01: Developer collaboration architecture**

<!-- Insert your screenshot here. Suggested path: images/01.png -->


## 2. Create a GitHub repository

1. Sign in to GitHub and select New repository.
2. Name it `devops-learning-repo` and add a description.
3. Choose Public for this learning repository. Use Private for confidential projects.
4. Select Add a README file and create the repository.

**Note:** Git has historically used `master` as its initial branch name, while GitHub commonly uses `main`. Both defaults are configurable.

**Reference picture 02: Repository creation and README**

<!-- Insert your screenshot here. Suggested path: images/02.png -->


## 3. Clone using HTTPS

Open the repository, click Code and select HTTPS (the other options are SSH and GitHub CLI). Copy the URL.

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/devops-learning-repo.git
```

**Reference picture 03: GitHub Code menu and HTTPS URL**

<!-- Insert your screenshot here. Suggested path: images/03.png -->


### My actual terminal practice

```text
[ec2-user@ec2-host ~]$ sudo -i
[root@ec2-host ~]# git clone https://github.com/YOUR_GITHUB_USERNAME/devops-learning-repo.git
Cloning into 'devops-learning-repo'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (3/3), done.
[root@ec2-host ~]# ll -a
total 20
dr-xr-x---.  4 root root 131 Dec 27 11:55 .
dr-xr-xr-x. 18 root root 237 Dec 19 04:56 ..
-rw-r--r--.  1 root root  18 Feb  2  2023 .bash_logout
-rw-r--r--.  1 root root 141 Feb  2  2023 .bash_profile
-rw-r--r--.  1 root root 429 Feb  2  2023 .bashrc
-rw-r--r--.  1 root root 100 Feb  2  2023 .cshrc
drwx------.  2 root root  29 Dec 27 11:36 .ssh
-rw-r--r--.  1 root root 129 Feb  2  2023 .tcshrc
drwxr-xr-x.  3 root root  35 Dec 27 11:55 devops-learning-repo
[root@ec2-host ~]# cd devops-learning-repo
[root@ec2-host devops-learning-repo]# git branch
* main
[root@ec2-host devops-learning-repo]# git branch -a
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
[root@ec2-host devops-learning-repo]#
```

`sudo -i` switches to root (used in my lab, but not required for Git). `ll -a` lists files including hidden files. `git branch` lists local branches; `git branch -a` also shows remote-tracking branches. `origin` is the default remote name created by clone. Cloning creates the local `.git` directory, so there is no need to run `git init` again.

## 4. Create a local branch and files

```bash
git checkout -b raviteja
touch aws azure gcp
```

`checkout -b` creates and switches to a new branch. `touch` creates empty files if they do not exist.

```text
[root@ec2-host devops-learning-repo]# git checkout -b raviteja
Switched to a new branch 'raviteja'
[root@ec2-host devops-learning-repo]# touch aws azure gcp
[root@ec2-host devops-learning-repo]# ll -a
total 4
drwxr-xr-x. 3 root root  70 Dec 27 11:58 .
dr-xr-x---. 4 root root 147 Dec 27 11:56 ..
drwxr-xr-x. 7 root root 147 Dec 27 11:58 .git
-rw-r--r--. 1 root root  49 Dec 27 11:55 README.md
-rw-r--r--. 1 root root   0 Dec 27 11:58 aws
-rw-r--r--. 1 root root   0 Dec 27 11:58 azure
-rw-r--r--. 1 root root   0 Dec 27 11:58 gcp
[root@ec2-host devops-learning-repo]#
```

## 5. Stage and commit files

`git add *` stages matching files. `git status` shows staged changes. `git add .` is usually more convenient because shell `*` can omit hidden files.

```text
-rw-r--r--. 1 root root   0 Dec 27 11:58 gcp
[root@ec2-host devops-learning-repo]# git add *
[root@ec2-host devops-learning-repo]# git status
On branch raviteja
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   aws
        new file:   azure
        new file:   gcp
```

### Commit the files

```text
[root@ec2-host devops-learning-repo]# git commit -m " all files commiting at time " .
[raviteja 88c0085]  all files commiting at time
 Committer: root <root@ec2-host.ec2.internal>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly. Run the
following command and follow the instructions in your editor to edit
your configuration file:

    git config --global --edit

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 3 files changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 aws
 create mode 100644 azure
 create mode 100644 gcp
[root@ec2-host devops-learning-repo]#
```

The commit succeeded, but Git warned that the author identity was automatically configured. Set your own identity before future commits:

```bash
git config --global user.name "Your Name"
git config --global user.email "YOUR_EMAIL"
```

After staging, the simpler command is `git commit -m "Add AWS, Azure and GCP files"`. The original command with `.` also succeeded. All these changes were made on the `raviteja` branch.

## 6. Push the branch to GitHub using HTTPS

```text
[root@ec2-host devops-learning-repo]# git push origin raviteja
Username for 'https://github.com': YOUR_GITHUB_USERNAME
Password for 'https://YOUR_GITHUB_USERNAME@github.com':
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 2 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 299 bytes | 299.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'raviteja' on GitHub by visiting:
remote:      https://github.com/YOUR_GITHUB_USERNAME/devops-learning-repo/pull/new/raviteja
remote:
To https://github.com/YOUR_GITHUB_USERNAME/devops-learning-repo.git
 * [new branch]      raviteja -> raviteja
[root@ec2-host devops-learning-repo]#
```

`git push origin raviteja` uploads commits and creates the remote branch if it does not exist. GitHub does not accept your normal account password for Git HTTPS authentication. In this lab, enter your GitHub username and a Personal Access Token (PAT) at the password prompt. Give the token only the necessary repository permissions and never publish it.

Previously GitHub had only `main`; after the push it also has `raviteja`.

**Reference picture 04: PAT settings (hide token and personal details)**

<!-- Insert your screenshot here. Suggested path: images/04.png -->


**Reference picture 05: GitHub showing main and raviteja branches**

<!-- Insert your screenshot here. Suggested path: images/05.png -->


## 7. Modify an existing file, commit and push again

Open `aws` using Vim, enter the content, save and quit. The following is my actual practice:

```text
[root@ec2-host devops-learning-repo]# vim aws
[root@ec2-host devops-learning-repo]# git commit -m "aws" aws
[raviteja ef1a1ac] aws
 Committer: root <root@ec2-host.ec2.internal>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly. Run the
following command and follow the instructions in your editor to edit
your configuration file:

    git config --global --edit

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 1 insertion(+)
[root@ec2-host devops-learning-repo]# git push origin raviteja
Username for 'https://github.com': YOUR_GITHUB_USERNAME
Password for 'https://YOUR_GITHUB_USERNAME@github.com':
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 2 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 346 bytes | 346.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/YOUR_GITHUB_USERNAME/devops-learning-repo.git
   88c0085..ef1a1ac  raviteja -> raviteja
[root@ec2-host devops-learning-repo]# cat -n aws
     1  hiii hello welcome to my github practice
[root@ec2-host devops-learning-repo]#
```

`git commit -m "aws" aws` commits the named tracked file directly. `cat -n aws` displays its contents with line numbers. HTTPS may prompt again if no credential helper is configured. It does not necessarily prompt on every push.

My notes record one commit on main and three commits on raviteja at this stage (including inherited history).

**Reference picture 06: AWS file contents and commit history on GitHub**

<!-- Insert your screenshot here. Suggested path: images/06.png -->


## 8. Merge branches through a GitHub pull request

In local Git we can use `git merge`. On GitHub, a pull request allows changes to be reviewed before merging.

1. Open the repository and click Compare & pull request (or New pull request).
2. Set base to `main` and compare to `raviteja`.
3. Review changes, create the pull request and merge it if permitted.
4. Confirm the merge and check the main branch.

My notes describe merging raviteja into main through GitHub. No screenshot or merge output was included in the pasted transcript.

**Reference picture 07: Main branch before merging**

<!-- Insert your screenshot here. Suggested path: images/07.png -->


**Reference picture 08: Compare and pull request screen**

<!-- Insert your screenshot here. Suggested path: images/08.png -->


**Reference picture 09: Merged pull request and main branch after merging**

<!-- Insert your screenshot here. Suggested path: images/09.png -->


## 9. Create a branch directly in GitHub

Open the branch selector, type a new branch name and choose the create branch option. In my practice I created a Devops branch using GitHub.

**Reference picture 10: Devops branch created in GitHub**

<!-- Insert your screenshot here. Suggested path: images/10.png -->


If local files are lost, committed and pushed files can be recovered by cloning the repository again. Uncommitted or unpushed changes may not be recoverable from GitHub.

## 10. SSH authentication

SSH lets Git authenticate using a key pair rather than repeatedly entering a PAT. My first SSH clone failed:

```text
example : [root@ec2-host devops-learning-repo]# git clone git@github.com:YOUR_GITHUB_USERNAME/devops-learning-repo.git
Cloning into 'devops-learning-repo'...
The authenticity of host 'github.com (GITHUB_IP)' can't be established.
ED25519 key fingerprint is SHA256:[HOST_FINGERPRINT].
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'github.com' (ED25519) to the list of known hosts.
git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
[root@ec2-host devops-learning-repo]#
```

The host authenticity prompt concerns the server's identity. Verify the fingerprint against GitHub's official published fingerprints before accepting. `Permission denied (publickey)` means GitHub did not accept an available SSH key.

### Generate an SSH key

```bash
ssh-keygen
```

For a new setup, an explicit modern option is `ssh-keygen -t ed25519 -C "YOUR_EMAIL"`. My existing lab used RSA, as shown by the filenames below. Do not overwrite an existing key unless you intentionally want to replace it.

### My SSH practice mistakes and observations
I initially executed ssh -keygen instead of ssh-keygen.
2.	I successfully generated the SSH public and private keys.
3.	I checked for SSH keys inside the Git repository directory.
4.	The SSH keys were actually stored in /root/.ssh/.
5.	I executed cd ., which kept me in the same directory.
6.	I should have used cd .. to move to the parent directory.
7.	I unnecessarily executed ssh-keygen again, which asked me to overwrite the existing key.
8.	I navigated to the correct directory using cd /root/.ssh.
9.	I verified both SSH keys using ls -la.
10.	Finally, I used cat id_rsa.pub to display the public key.

```text
[root@ec2-host devops-learning-repo]# cd /root/.ssh
[root@ec2-host .ssh]# ll -a
total 16
drwx------. 2 root root   80 Dec 27 12:30 .
dr-xr-x---. 4 root root  163 Dec 27 12:25 ..
-rw-------. 1 root root  563 Dec 27 11:36 authorized_keys
-rw-------. 1 root root 2622 Dec 27 12:30 id_rsa
-rw-r--r--. 1 root root  588 Dec 27 12:30 id_rsa.pub
-rw-r--r--. 1 root root   92 Dec 27 12:29 known_hosts
[root@ec2-host .ssh]# cat id_rsa.pub
```

The public key (`id_rsa.pub`) can be registered with GitHub. The private key (`id_rsa`) must stay private. My lab used root, so the files were under `/root/.ssh/`; for a normal user they are under `~/.ssh/`.

### Register the public key with GitHub (recommended steps)

1. Copy the output of `cat id_rsa.pub` (not the private key).
2. GitHub → Settings → SSH and GPG keys → New SSH key.
3. Enter a title, paste the public key and save.
4. Test authentication with `ssh -T git@github.com`.
5. Clone from a parent directory, or change the existing remote to SSH:

```bash
git remote -v
git remote set-url origin git@github.com:YOUR_GITHUB_USERNAME/devops-learning-repo.git
```

SSH can still ask for a key passphrase. The transcript does not contain a successful SSH authentication test; the later pull output actually shows HTTPS, so SSH success is not confirmed.

**Reference picture 11: SSH key generation (no private key contents)**

<!-- Insert your screenshot here. Suggested path: images/11.png -->


**Reference picture 12: GitHub SSH key registration**

<!-- Insert your screenshot here. Suggested path: images/12.png -->


**Reference picture 13: Successful SSH authentication test, once verified**

<!-- Insert your screenshot here. Suggested path: images/13.png -->


## 11. Pull new changes from GitHub to the local machine

Create `index.html` on GitHub and commit some content to main. The new file will not appear locally until the changes are retrieved.

### Before pulling – my actual output

```text
example :   ef1a1ac..56c37a9  main -> main
[root@ec2-host devops-learning-repo]# ll -a
total 8
drwxr-xr-x. 4 root root 111 Dec 27 12:41 .
dr-xr-x---. 4 root root 163 Dec 27 12:25 ..
drwxr-xr-x. 7 root root 186 Dec 27 12:41 .git
-rw-r--r--. 1 root root  49 Dec 27 11:55 README.md
-rw-r--r--. 1 root root  41 Dec 27 12:25 aws
-rw-r--r--. 1 root root   0 Dec 27 12:25 azure
drwxr-xr-x. 3 root root  70 Dec 27 12:40 devops-learning-repo
-rw-r--r--. 1 root root   0 Dec 27 12:25 gcp
-rw-r--r--. 1 root root   0 Dec 27 12:41 kiran
[root@ec2-host devops-learning-repo]#
```

### Pull the changes

Check that the current branch is main before running `git pull origin main`. This command fetches main and integrates it into the currently checked-out branch.

```text
example: [root@ec2-host devops-learning-repo]# git pull origin main
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 964 bytes | 964.00 KiB/s, done.
From https://github.com/YOUR_GITHUB_USERNAME/devops-learning-repo
 * branch            main       -> FETCH_HEAD
   56c37a9..2dd4ef8  main       -> origin/main
Updating 56c37a9..2dd4ef8
Fast-forward
 index.html | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 index.html
[root@ec2-host devops-learning-repo]# ll -a
total 28
drwxr-xr-x. 4 root root   129 Dec 27 12:45 .
dr-xr-x---. 4 root root   163 Dec 27 12:25 ..
drwxr-xr-x. 7 root root 16384 Dec 27 12:45 .git
-rw-r--r--. 1 root root    49 Dec 27 11:55 README.md
-rw-r--r--. 1 root root    41 Dec 27 12:25 aws
-rw-r--r--. 1 root root     0 Dec 27 12:25 azure
drwxr-xr-x. 3 root root    70 Dec 27 12:40 devops-learning-repo
-rw-r--r--. 1 root root     0 Dec 27 12:25 gcp
-rw-r--r--. 1 root root    33 Dec 27 12:45 index.html
-rw-r--r--. 1 root root     0 Dec 27 12:41 kiran
```

The output shows a fast-forward update and creation of `index.html`. The final listing confirms that the file is now available locally.

**Reference picture 14: index.html created in GitHub**

<!-- Insert your screenshot here. Suggested path: images/14.png -->


**Reference picture 15: Terminal before and after git pull**

<!-- Insert your screenshot here. Suggested path: images/15.png -->


## 12. Mistakes and corrections

| Mistake or observation | Correct approach | Why |
|---|---|---|
| `ssh -keygen` | `ssh-keygen` | It is a separate executable. |
| Looking for keys inside the repository | `ls -la ~/.ssh` | Keys are stored in the user's home directory. |
| `cd .` to move up | `cd ..` | A single dot means current directory. |
| Running key generation again unnecessarily | Check existing keys first | Avoid overwriting keys. |
| SSH clone: permission denied | Register public key and test with `ssh -T git@github.com` | GitHub must recognise the key. |
| `https://gothub.com/...` in rough notes | `https://github.com/...` | Correct hostname. |
| Git auto-configured root identity | Configure name and email | Commits should have the correct author. |
| Cloning inside an existing repository | Clone from a parent directory or change origin URL | The listing shows a nested `devops-learning-repo` directory. |
| Assuming SSH clone changes existing origin | `git remote -v` and `git remote set-url origin ...` | A separate clone does not change the original repository. |

## 13. Quick command reference

| Command | Purpose |
|---|---|
| `git clone URL` | Download repository |
| `git branch` | List local branches |
| `git branch -a` | List local and remote-tracking branches |
| `git checkout -b raviteja` | Create and switch branch |
| `touch aws azure gcp` | Create files |
| `git add .` | Stage changes |
| `git status` | Check repository status |
| `git commit -m "message"` | Commit staged changes |
| `git push origin raviteja` | Push branch |
| `git push -u origin raviteja` | Push and configure upstream (optional) |
| `git remote -v` | Check remote URLs |
| `ssh-keygen` | Generate SSH key pair |
| `cat ~/.ssh/id_rsa.pub` | Display RSA public key |
| `ssh -T git@github.com` | Test SSH authentication |
| `git pull origin main` | Fetch and integrate main |
| `git log --oneline` | View short commit history |

## 14. Adding reference screenshots

Create an `images` folder in the repository alongside this Markdown file. Save your screenshots using the suggested names and replace each placeholder comment with a Markdown image link, for example:


<img width="940" height="521" alt="image" src="https://github.com/user-attachments/assets/0fd7e24f-f8e9-48ef-82d5-725c02382364" />
<img width="940" height="218" alt="image" src="https://github.com/user-attachments/assets/6ab0124f-f8db-4232-80c8-55653c40090b" />
<img width="940" height="350" alt="image" src="https://github.com/user-attachments/assets/6b7f3e7e-d90e-4f09-b7dd-06ee4667b556" />
<img width="940" height="162" alt="image" src="https://github.com/user-attachments/assets/23db4743-6f1a-4001-950e-4e19f4e0f45a" />
<img width="940" height="460" alt="image" src="https://github.com/user-attachments/assets/55106aa5-2b20-4686-adae-962b36931ef6" />
<img width="940" height="571" alt="image" src="https://github.com/user-attachments/assets/ae3989bf-b919-498c-ac5d-af599c97b80e" />
<img width="558" height="503" alt="image" src="https://github.com/user-attachments/assets/95883d2c-8be0-47c6-8fe7-2f761191e2af" />






``` 
Before uploading screenshots, hide tokens, private keys, personal account details and infrastructure identifiers.

**Documentation note:** Terminal examples are preserved from the supplied practice, including repeated commands, warnings, commit IDs, filenames and directory listings. Account handle, EC2 hostname and host connection details were replaced with placeholders for public sharing. Branch names were retained as learning examples. No token or private key content was present in the supplied transcript. Additional recommended commands and explanations are distinguished from observed practice.```
