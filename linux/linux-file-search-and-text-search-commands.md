# Linux – File Search and Text Search Commands

## 1. Introduction

In this practice session, I learned how to search for specific words inside files and find files and directories in Linux.

I practised the following commands:

1. `wc` – Count lines, words, and bytes.
2. `grep` – Search for specific words inside files.
3. `find` – Search for files and directories.
4. `locate` – Quickly search for files using an indexed database.

---

# 2. Creating a Practice File

First, I connected to my AWS EC2 instance using SSH.

### Step 1: Open an SSH client

Open your terminal or Git Bash.

### Step 2: Locate your private key

Make sure your `.pem` private key file is available.

### Step 3: Set the correct permissions

```bash
chmod 400 "your-key.pem"
```

This ensures that the private key is not publicly accessible.

### Step 4: Connect to the EC2 instance

```bash
ssh -i "your-key.pem" ec2-user@<PUBLIC_DNS>
```

Replace `your-key.pem` and `<PUBLIC_DNS>` with your actual details.

### Step 5: Create a practice file

Use the `touch` command to create a file.

```bash
touch ravi
```

Open the file using Vim.

```bash
vim ravi
```

Insert some sample content and save the file.

---

# 3. WC Command – Word Count

The `wc` command is used to count lines, words, characters, and bytes in a file.

### Syntax

```bash
wc filename
```

### Example

```bash
wc ravi
```

Output:

```text
25 105 890 ravi
```

Explanation:

- `25` – Number of lines.
- `105` – Number of words.
- `890` – Number of bytes.
- `ravi` – File name.

### Different WC Options

**1. Count lines**

```bash
wc -l ravi
```

Output:

```text
25 ravi
```

**2. Count words**

```bash
wc -w ravi
```

Output:

```text
105 ravi
```

**3. Count bytes**

```bash
wc -c ravi
```

Output:

```text
890 ravi
```

**4. Count characters**

```bash
wc -m ravi
```

Note: `-c` counts bytes, whereas `-m` counts characters.

### Quick Reference

| Command | Purpose |
|---|---|
| `wc ravi` | Count lines, words and bytes |
| `wc -l ravi` | Count lines |
| `wc -w ravi` | Count words |
| `wc -c ravi` | Count bytes |
| `wc -m ravi` | Count characters |

---

# 4. GREP Command – Search for Words

GREP stands for **Global Regular Expression Print**.

The `grep` command is used to search for a particular word or pattern inside a file.

### Basic Syntax

```bash
grep "word" filename
```

### Example 1: Search for a specific word

```bash
grep ssh ravi
```

This command searches for the word `ssh` inside the `ravi` file.

Output:

```text
ssh -i "devops-practice.pem" ec2-user@<PUBLIC_DNS>
```

It displays the lines containing the matching word.

### Example 2: Search for another word

```bash
grep to ravi
```

This searches for the word `to` inside the file.

---

# 5. GREP Options

## 5.1 Search with Line Numbers (-n)

If we want to know the line number where a particular word appears, we use `-n`.

### Syntax

```bash
grep -n "word" filename
```

### Example

```bash
grep -n ssh ravi
```

Output:

```text
20:ssh -i "devops-practice.pem" ec2-user@<PUBLIC_DNS>
21:ssh -i "devops-practice.pem" ec2-user@<PUBLIC_DNS>
22:ssh -i "devops-practice.pem" ec2-user@<PUBLIC_DNS>
```

Here, the numbers represent the line numbers where the word was found.

## 5.2 Ignore Case Sensitivity (-i)

Linux is case-sensitive.

For example:

- `SSH`
- `ssh`
- `Ssh`

Linux treats these as different words.

If we want to search without considering uppercase and lowercase differences, we use `-i`.

### Syntax

```bash
grep -i "word" filename
```

### Example

```bash
grep -i SSH ravi
```

This command finds both `SSH` and `ssh`.

## 5.3 Count Matching Lines (-c)

If we want to count how many lines contain a particular word, we use `-c`.

### Syntax

```bash
grep -c "word" filename
```

To ignore case sensitivity while counting:

```bash
grep -ic "word" filename
```

### Examples

```bash
grep -ic ssh ravi
```

Output:

```text
15
```

Another example:

```bash
grep -ic to ravi
```

Output:

```text
1
```

**Important:** `grep -c` counts matching lines, not every occurrence of a word.

If a word appears multiple times in the same line, that line is counted only once.

To count every occurrence:

```bash
grep -oic "ssh" ravi
```

Here, `-o` prints each matching occurrence separately, and `wc -l` can also be used to count them.

## 5.4 Search Multiple Words (-e)

If we want to search for multiple words in a single command, we use the `-e` option.

### Syntax

```bash
grep -in -e "word1" -e "word2" filename
```

### Example

```bash
grep -in -e ssh -e to -e devops ravi
```

Explanation:

- `-i` – Ignore uppercase and lowercase differences.
- `-n` – Display line numbers.
- `-e` – Specify a search pattern.
- `ssh`, `to`, `devops` – Words to search.
- `ravi` – File name.

To count matching lines:

```bash
grep -ic -e ssh -e to -e devops ravi
```

**Important:** `-e` means that we are providing a search pattern. It does not mean echo.

### Mistake I Made While Practising

Initially, I executed:

```bash
grep -ic -e ssh -e to -e devops
```

I forgot to provide the file name.

The terminal waited for input because no file was specified.

I corrected it by adding the file name:

```bash
grep -ic -e ssh -e to -e devops ravi
```

## 5.5 Search in Multiple Files

We can search for the same word in multiple files using a single command.

### Syntax

```bash
grep -in "word" file1 file2
```

### Practical Example

First, I created another file.

```bash
touch teja
```

Copied the content from `ravi` to `teja`.

```bash
cp ravi teja
```

Now both files contain similar content.

Check the files:

```bash
ll
```

Open the second file:

```bash
vim teja
```

Search for `ssh` in both files:

```bash
grep -in ssh ravi teja
```

Output format:

```text
ravi:1:1. Open an SSH client
ravi:20:ssh -i "devops-practice.pem" ec2-user@<PUBLIC_DNS>
teja:1:1. Open an SSH client
teja:20:ssh -i "devops-practice.pem" ec2-user@<PUBLIC_DNS>
```

Explanation:

- `ravi` – First file name.
- `20` – Line number.
- Remaining text – Matching line.

If we search multiple files, Linux displays the file name along with the matching line.

### Mistake I Made While Practising

Incorrect command:

```bash
grep in ssh -e to ravi teja
```

Error:

```text
grep: in: No such file or directory
grep: ssh: No such file or directory
```

Reason:

I forgot to add the hyphen before `in`.

Correct command:

```bash
grep -in -e ssh -e to ravi teja
```

---

# 6. FIND Command – Search for Files and Directories

The `find` command is used to search for files and directories in Linux.

For example, imagine an EC2 instance contains 2,500 files and many directories.

If we want to find a particular file, we can use the `find` command.

### Basic Syntax

```bash
find path -name filename
```

Example:

```bash
find . -name aws
```

Here:

- `find` – Search command.
- `.` – Current directory.
- `-name` – Search based on the name.
- `aws` – File or directory name.

The dot (`.`) represents the current directory.

## 6.1 Creating Practice Directories

For practice, I created three directories.

```bash
mkdir folder1 folder2 folder3
```

Inside `folder1`, I created three files:

```bash
cd folder1
touch aws azure gcp
```

Return to the home directory:

```bash
cd
```

Inside `folder2`:

```bash
cd folder2
touch azure ibm infosys
```

Return to the home directory:

```bash
cd
```

Inside `folder3`:

```bash
cd folder3
touch aws tencent
```

Return to the home directory:

```bash
cd
```

Now we have different files inside different directories.

## 6.2 Search for a File in a Specific Directory

If we want to search for the `aws` file only inside `folder1`:

```bash
find folder1 -name aws
```

Output:

```text
folder1/aws
```

## 6.3 Search for a File in the Current Directory and Subdirectories

If we want to search for all files or directories named `aws` from the current location:

```bash
find . -name aws
```

Output:

```text
./ravi/aws
./teja/ravi/aws
./folder1/aws
./folder3/aws
```

This searches recursively inside the current directory and its subdirectories.

---

# 7. FIND Command – Search Only Files

If we want to search only files and exclude directories, we use:

```bash
find . -type f -name ravi
```

Explanation:

- `.` – Current directory.
- `-type` – Specify the type of item.
- `f` – Regular file.
- `-name ravi` – Search for the name `ravi`.

### Example Output

```text
./ravi
./teja/ravi
```

Here, only regular files named `ravi` are displayed.

# 8. FIND Command – Search Only Directories

If we want to search only directories, we use `-type d`.

### Syntax

```bash
find . -type d -name directory_name
```

### Examples

```bash
find . -type d -name folder1
```

```bash
find . -type d -name folder2
```

```bash
find . -type d -name folder3
```

```bash
find . -type d -name teja
```

Output:

```text
./folder1
./folder2
./folder3
./teja
```

### Difference Between -type f and -type d

| Option | Purpose |
|---|---|
| `-type f` | Search only files |
| `-type d` | Search only directories |

If we want to search both files and directories, we can simply use:

```bash
find . -name ravi
```

---

# 9. FIND Command – Search Based on User Ownership

Linux files and directories have owners.

We can search for files and directories based on their owner.

First, I created a new user and group.

### Step 1: Switch to Root User

```bash
sudo -i
```

### Step 2: Create a New User

```bash
useradd jekkins
```

### Step 3: Create a New Group

```bash
groupadd k8s
```

### Step 4: Change File Ownership

```bash
chown jekkins ravi
```

This changes the owner of `ravi` to `jekkins`.

### Step 5: Change Group Ownership

```bash
chgrp k8s ravi
```

This changes the group ownership of `ravi` to `k8s`.

### Step 6: Check Ownership

```bash
ll
```

Example output:

```text
drwxr-xr-x. 2 jekkins k8s 41 Dec 20 10:40 ravi
```

Explanation:

- `jekkins` – Owner.
- `k8s` – Group.
- `ravi` – Directory name.

## 9.1 Find Files Based on User Ownership

If we want to search for all files owned by the user `jekkins`:

```bash
find . -user jekkins -type f
```

To search for both files and directories owned by `jekkins`:

```bash
find . -user jekkins
```

## 9.2 Find Files Based on Group Ownership

If we want to search for all files and directories belonging to the `k8s` group:

```bash
find . -group k8s
```

Example output:

```text
./ravi
./teja
```

**Important:** In my practice, `ravi` and `teja` were directories. That is why the search without `-type f` displayed directories too.

### Quick Reference

| Command | Purpose |
|---|---|
| `find . -user jekkins` | Search by owner |
| `find . -group k8s` | Search by group |
| `find . -user jekkins -type f` | Search only files owned by the user |
| `find . -group k8s -type d` | Search only directories belonging to the group |

---

# 10. FIND Command – Search Based on Permissions

Linux provides different permissions for files and directories.

| Permission | Symbol | Numeric Value |
|---|---|---|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |
| No Permission | - | 0 |

### Example: Full Permissions

```bash
chmod 777 folder1/aws
```

Here:

- Owner = 7 (Read + Write + Execute).
- Group = 7 (Read + Write + Execute).
- Others = 7 (Read + Write + Execute).

Therefore, `777` gives full permissions to everyone.

## 10.1 Search for Files or Directories with 777 Permissions

```bash
find . -perm 777
```

This searches for files and directories with exactly `777` permissions.

Example output:

```text
./ravi
./folder1/aws
```

## 10.2 Search Only Files with 777 Permissions

```bash
find . -perm 777 -type f
```

Example output:

```text
./folder1/aws
```

This searches only regular files with exactly `777` permissions.

**Important:** Giving `777` permissions is generally not recommended in production environments because everyone gets full access.

---

# 11. FIND Command – Additional Practice

Search for all files or directories named `aws`:

```bash
find . -name aws
```

Search for files named `azure`:

```bash
find . -type f -name azure
```

Search for files owned by a particular user:

```bash
find . -user jekkins
```

Search for files belonging to a particular group:

```bash
find . -group k8s
```

Search for directories with a particular name:

```bash
find . -type d -name folder1
```

Search for files with full permissions:

```bash
find . -type f -perm 777
```

---

# 12. LOCATE Command – Search Files Quickly

The `locate` command is another way to search for files and directories in Linux.

Unlike `find`, which searches the filesystem directly, `locate` searches using a previously created database.

It is generally faster when searching large filesystems.

### Basic Syntax

```bash
locate filename
```

Example:

```bash
locate ravi
```

## 12.1 Installing the LOCATE Package

In my EC2 practice, the `locate` command was not available initially.

I needed to install the required package.

On Amazon Linux 2, we can use:

```bash
sudo yum install mlocate -y
```

Note: The package name and installation command depend on the Linux distribution. Some distributions use `plocate`.

## 12.2 Update the Locate Database

Initially, I executed:

```bash
locate ravi
```

Output:

```text
locate: can not stat () `/var/lib/mlocate/mlocate.db': No such file or directory
```

Reason:

The locate database was not created yet.

To create or update the database, run:

```bash
sudo updatedb
```

Now execute:

```bash
locate ravi
```

Example output:

```text
/home/ec2-user/ravi
/root/ravi
/root/ravi/aws
/root/ravi/azure
/root/ravi/gcp
/root/teja/ravi
/root/teja/ravi/aws
/root/teja/ravi/azure
/root/teja/ravi/gcp
```

Now the command displays the matching paths from the database.

**Important:** `locate` may display outdated results if the database has not been updated recently.

Run `updatedb` to refresh the database.

---

# 13. Difference Between FIND and LOCATE

Both commands are used to search for files and directories, but their working methods are different.

| Feature | FIND | LOCATE |
|---|---|---|
| Working method | Searches the filesystem directly | Searches an indexed database |
| Speed | Can be slower on large directories | Usually faster |
| Database | Does not require a database | Requires a database |
| Latest results | Searches the current filesystem | Depends on the database update |
| Search by name | Yes | Yes |
| Search by owner | Yes | No |
| Search by group | Yes | No |
| Search by permissions | Yes | No |
| Search by file type | Yes | No |
| Search by file size | Yes | No |

### FIND Examples

Search by name:

```bash
find . -name aws
```

Search by user:

```bash
find . -user jekkins
```

Search by group:

```bash
find . -group k8s
```

Search by permissions:

```bash
find . -perm 777
```

Search by file type:

```bash
find . -type f
```

Search by file size:

```bash
find . -type f -size +100M
```

### LOCATE Example

Search for a file:

```bash
locate aws
```

---

# 14. Common Mistakes I Made and Their Corrections

During practical Linux learning, I made a few mistakes. Here are the corrections.

| Incorrect Command | Correct Command | Reason |
|---|---|---|
| `grep in ssh -e to ravi teja` | `grep -in -e ssh -e to ravi teja` | Forgot the hyphen before `in` |
| `grep -ic -e ssh -e to -e devops` | `grep -ic -e ssh -e to -e devops ravi` | Forgot the file name |
| `find . type f -name ravi` | `find . -type f -name ravi` | Forgot the hyphen before `type` |
| `find . -typr d -name folder1` | `find . -type d -name folder1` | Spelling mistake in `type` |
| `locate ravi` | `sudo updatedb` followed by `locate ravi` | Locate database was missing |

### Important Learning Points

1. Linux commands are case-sensitive.
2. Always check command spelling.
3. Use a hyphen before command options.
4. Provide the correct file name when using `grep`.
5. Use `-type f` to search only files.
6. Use `-type d` to search only directories.
7. Use `updatedb` to refresh the locate database.
8. Understand the difference between files and directories.

---

# 15. Quick Revision – All Commands

| Command | Explanation |
|---|---|
| `touch ravi` | Create an empty file |
| `vim ravi` | Open a file using Vim |
| `wc ravi` | Count lines, words and bytes |
| `wc -l ravi` | Count lines |
| `wc -w ravi` | Count words |
| `wc -c ravi` | Count bytes |
| `wc -m ravi` | Count characters |
| `grep ssh ravi` | Search for ssh |
| `grep -n ssh ravi` | Search with line numbers |
| `grep -i SSH ravi` | Ignore case sensitivity |
| `grep -ic ssh ravi` | Count matching lines |
| `grep -in -e ssh -e to ravi` | Search multiple patterns |
| `grep -in ssh ravi teja` | Search multiple files |
| `find . -name aws` | Search by name |
| `find . -type f` | Search only files |
| `find . -type d` | Search only directories |
| `find . -user jekkins` | Search by owner |
| `find . -group k8s` | Search by group |
| `find . -perm 777` | Search by permissions |
| `find . -type f -size +100M` | Search files larger than 100 MB |
| `locate ravi` | Search using the locate database |
| `sudo updatedb` | Update the locate database |

---

# 16. What I Learned Today

In this practical session, I learned:

- How to count lines, words, and bytes using `wc`.
- How to search for specific words using `grep`.
- How to display line numbers using `grep -n`.
- How to ignore case sensitivity using `grep -i`.
- How to count matching lines using `grep -c`.
- How to search multiple words using `grep -e`.
- How to search across multiple files.
- How to find files and directories using `find`.
- How to search based on file ownership and group ownership.
- How to search based on file permissions.
- How to install and use the `locate` command.
- The differences between `find` and `locate`.
- How to identify and correct mistakes while executing Linux commands.

**Practice Environment:** AWS EC2 – Amazon Linux

**Learning Category:** Linux Fundamentals / DevOps

**Practice Level:** Beginner

**Goal:** Improve Linux command-line skills through hands-on practice.
