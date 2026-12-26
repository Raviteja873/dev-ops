# GitHub – Remote Repository, Personal Access Token (PAT) & Pushing Branches

> **Environment:** Amazon Linux 2023 EC2 Instance (`ec2-server`)\
> **Project Folder:** `insta`\
> **Goal:** Move from a local Git repository to a centralized **GitHub** remote repository and push code/branches securely.

---

## 1. Why GitHub? (Local vs. Remote)

As of now, we were working on our **local machine** (EC2 instance) where we installed Git. Now we are moving to **GitHub**, which is a **centralized remote repository**.

### Real-World Example: Distributed Team

Imagine three developers working on the same project from different cities:

| Developer | Location | Work |
| :--- | :--- | :--- |
| **dev1** | Chennai | Frontend |
| **dev2** | Hyderabad (`hyd`) | Backend |
| **dev3** | Bengaluru (`blr`) | Database |

All developers need to share and combine their code. However, we **cannot** use **email, WhatsApp, or Instagram** for code sharing—those platforms are not authorized or safe for software development.

This is where **GitHub** comes in:

* GitHub is a **secure, centralized repository** to work remotely.
* It stores and shares code in one central place.
* Multiple teams can work on a single project safely using GitHub.

> 💡 **Suggested Image for Your Repo:**\
> Add a diagram showing `dev1 (Chennai)`, `dev2 (Hyderabad)`, and `dev3 (Bengaluru)` all pushing and pulling code to a central **GitHub** repository in the cloud.\
> `![GitHub Centralized Repository](./images/github-centralized-workflow.png)`

---

## 2. Creating a Repository on GitHub

To push all running local code files to GitHub:

1. Open your **GitHub account**.
2. Click **New repository**.
3. Give it a name: `Github practice` (your repo URL uses `.-Github-practice`).
4. Add a **Description**: *"This is the GitHub local files pushing into remote GitHub repository."*
5. Choose **Visibility**:
   * **Public** → Accessible to everyone on the internet.
   * **Private** → Only visible to you (and people you invite).
6. Enable **Add a README file** and add some description inside it (optional).
7. Click **Create repository**.
8. Copy the **HTTPS URL** of your new repository:

   ```text
   https://github.com/Raviteja873/.-Github-practice.git
   ```

> 💡 **Suggested Image for Your Repo:**  
> Add your screenshot of the **Create a new repository** page in GitHub.

<img width="940" height="667" alt="Create a new repository page" src="https://github.com/user-attachments/assets/f0605e3d-6ce1-43d3-88c5-a49a1c5f3e05" />


---

## 3. Connecting Local Repo to GitHub (`git remote add origin`)

Run this command inside your local `insta` project folder to attach your local Git repository to the remote GitHub repository:

```bash
[ec2-user@ec2-server ~]$ sudo -i
[root@ec2-server ~]# cd insta

[root@ec2-server insta]# git remote add origin https://github.com/Raviteja873/.-Github-practice.git

[root@ec2-server insta]# git remote -v
origin  https://github.com/Raviteja873/.-Github-practice.git (fetch)
origin  https://github.com/Raviteja873/.-Github-practice.git (push)
```

### What Do These Commands Do?

* `git remote add origin <URL>` → Links your local repo to GitHub and gives that remote link the short nickname **`origin`**.
* `git remote -v` → Verifies the remote URLs connected for **fetch** (pulling/downloading) and **push** (uploading).

---

## 4. Generating a Personal Access Token (PAT)

When you run `git push`, GitHub will ask for your **Username** and **Password**. GitHub no longer accepts your normal account password in the terminal—you must use a **Personal Access Token (PAT)**.

### Steps to Generate a Classic PAT

1. Go to your **GitHub Profile** (top-right icon).
2. Click **Settings**.
3. On the left sidebar, scroll down and click **Developer settings**.
4. Click **Personal access tokens** → **Tokens (classic)**.
5. Click **Generate new token (classic)**.
6. Set an **Expiration date**.
7. Under **Scopes**, select **`repo`** (check all under `repo`).
8. Click **Generate token** and **copy it immediately** (GitHub only shows it once).

> **Security Tip:** Never paste or commit your PAT token into any GitHub repository or public file!

---

## 5. Pushing Code to GitHub (`git push origin master`)

Now push your local `master` branch commits to GitHub:

```bash
[root@ec2-server insta]# git push origin master
Username for 'https://github.com': Raviteja873
Password for 'https://Raviteja873@github.com':
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 2 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (9/9), 754 bytes | 754.00 KiB/s, done.
Total 9 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'master' on GitHub by visiting:
remote:      https://github.com/Raviteja873/.-Github-practice/pull/new/master
remote:
To https://github.com/Raviteja873/.-Github-practice.git
 * [new branch]      master -> master
```

### Important Linux Note About Password Visibility

When you paste your PAT token at the `Password` prompt in Linux, **nothing will appear on the screen** (no characters, dots, or stars). This is normal security behavior in Linux—just paste it once and press **Enter**.

Now open GitHub in your browser and refresh your repository. All your pushed files will be visible there.

> 💡 **Suggested Image for Your Repo:**\
> Add your screenshot showing the files successfully pushed inside your GitHub repository.\
> `<img width="940" height="571" alt="image" src="https://github.com/user-attachments/assets/c1e6dc23-f553-43c3-a9d6-913303bd770c" />
)`

---

## 6. Creating & Pushing a New Branch (`devops`)

Create a new branch on your local machine:

```bash
[root@ec2-server insta]# git checkout -b devops
Switched to a new branch 'devops'
```

Push the new `devops` branch to GitHub:

```bash
git push origin devops
```

> 💡 **Suggested Image for Your Repo:**\
> Add your screenshot showing the `devops` branch appearing in the branch dropdown on GitHub.\
> `![GitHub DevOps Branch](./images/github-devops-branch.png)`

---

## 7. Pushing All Branches at Once

If you have 20 branches locally and want to push all of them to GitHub at the same time:

```bash
git push origin --all
```

GitHub will again ask for your **Username** and **PAT Password** (unless you configure a credential helper).

---

## 8. Small Mistakes & Corrections to Remember

| \# | Incorrect Command / Action | Problem | Correct Command | Simple Explanation |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `git push origin DevOps` | `error: src refspec DevOps does not match any` | `git push origin devops` | Git branch names are **case-sensitive**. You created `devops` (lowercase). |
| 2 | `git push origin – all` | Invalid dash / space | `git push origin --all` | Use **two standard hyphens** (`--`) with no space before `all`. |
| 3 | Pasting password and thinking it didn't work | No `*` or dots shown in Linux terminal | Paste once and press **Enter** | Linux hides password/token input for security. |

---

## 9. Quick Command Reference

| Command | Purpose |
| :--- | :--- |
| `git remote add origin <URL>` | Connect your local repository to a remote GitHub repo |
| `git remote -v` | Verify the remote fetch and push URLs |
| `git push origin master` | Push the `master` branch to GitHub |
| `git checkout -b <branch>` | Create and switch to a new local branch |
| `git push origin <branch>` | Push a specific branch to GitHub |
| `git push origin --all` | Push **all** local branches to GitHub at once |

Add comment
