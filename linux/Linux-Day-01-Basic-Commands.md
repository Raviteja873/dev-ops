# Linux Fundamentals – Day 01
## Basic Linux Commands and File & Directory Management

**Operating System:** Amazon Linux 2023  
**Environment:** AWS EC2 Instance  
**User:** root  
**Practice Date:** 13 December 2026  
**Level:** Beginner

---

# 1. Introduction

Linux is an open-source operating system widely used in servers, cloud computing, and DevOps.

As an AWS Cloud Engineer, Linux knowledge is important because most cloud servers use Linux-based operating systems.

In this practice session, I learned:

- Creating files and directories.
- Listing files and directories.
- Removing files and directories.
- Navigating between directories.
- Copying files and directories.
- Moving and renaming files.
- Understanding absolute and relative paths.
- Connecting to EC2 using SSH.
- Switching between Linux users.

---

# 2. File Management Commands

## 2.1 touch – Create Files

**Purpose:** Creates empty files.

### Syntax
```bash
touch filename
```

### Example
```bash
touch ravi
```

Creates an empty file named `ravi`.

### Create Multiple Files
```bash
touch ravi teja kiran krishna manga devi
```

This creates six separate files.

### Verify
```bash
ls
```

**Important:** Spaces separate filenames when passing multiple arguments to `touch`.

---

## 2.2 ls – List Files and Directories

**Purpose:** Displays files and directories in the current location.

### Commands

```bash
ls
```
Displays file and directory names.

```bash
ls -l
```
Displays detailed information.

```bash
ll
```
Displays detailed information (commonly configured as an alias for `ls -l`).

### Understanding ls -l output

Example:
```text
-rw-r--r--. 1 root root 0 Dec 13 10:37 ravi
```

| Field | Meaning |
|---|---|
| -rw-r--r-- | File permissions |
| 1 | Hard link count |
| root | Owner |
| root | Group |
| 0 | File size |
| Dec 13 10:37 | Last modification time |
| ravi | File name |

**Remember:**
- `ls` = List files.
- `ls -l` = Detailed listing.
- `ll` = Long listing (if alias is configured).

---

## 2.3 rm – Remove Files

**Purpose:** Deletes files.

### Remove a Single File
```bash
rm teja
```

Linux may ask for confirmation depending on your system configuration.

Example:
```text
rm: remove regular empty file 'teja'? y
```

Type `y` to confirm.

### Forcefully Remove a File
```bash
rm -f abhi
```

Explanation:
- `rm` = Remove.
- `-f` = Force removal.
- `abhi` = Filename.

### Remove Multiple Files
```bash
rm -f ravi teja kiran
```

### Remove All Non-hidden Entries in Current Directory
```bash
rm -f *
```

**Important:** This removes non-hidden files, but does not recursively remove directories.

### Remove Files with a Specific Extension
```bash
rm -f *.py
```

Deletes files ending in `.py`.

Example:
```text
ravi.py
teja.py
```

Both will be deleted.

### Wildcard (*) Explanation

The `*` symbol matches zero or more characters.

Examples:

```bash
rm -f *.txt
```
Removes all files ending in `.txt`.

```bash
rm -f ravi*
```
Removes entries whose names start with `ravi` (subject to the command's file-type restrictions).

```bash
rm -f *py
```
Matches names ending in `py`.

**Important:** Always check files using `ls` before deleting them.

---

# 3. Directory Management Commands

## 3.1 mkdir – Create Directories

**Purpose:** Creates directories (folders).

### Create One Directory
```bash
mkdir raviteja
```

### Create Multiple Directories
```bash
mkdir kiran hari krishna manga devi
```

Creates five directories.

### Create Nested Directories
```bash
mkdir -p hero/teja
```

Explanation:
- `mkdir` = Create directory.
- `-p` = Create parent directories when required.
- `hero/teja` = Directory path.

If `hero` does not exist, Linux creates both `hero` and `teja`.

If `hero` already exists, Linux creates only `teja`.

### Verify
```bash
ls -l
```

---

## 3.2 rmdir – Remove Empty Directories

**Purpose:** Removes empty directories.

### Syntax
```bash
rmdir directory_name
```

### Example
```bash
rmdir mangadevi
```

Removes the empty `mangadevi` directory.

### Remove Multiple Empty Directories
```bash
rmdir dir1 dir2
```

### Important

`rmdir` only removes empty directories.

If a directory contains files or other directories, it will fail.

Example:
```bash
rmdir dasari
```

Output:
```text
rmdir: failed to remove 'dasari': Directory not empty
```

This means the directory contains something.

---

## 3.3 rm -r – Remove Directories Recursively

**Purpose:** Removes directories along with their contents.

### Syntax
```bash
rm -r directory_name
```

### Forcefully Remove a Directory
```bash
rm -rf dasari
```

Explanation:

| Option | Meaning |
|---|---|
| -r | Recursive removal |
| -f | Force removal |

Example:
```bash
rm -rf dasari
```

Removes the `dasari` directory and everything inside it.

**WARNING:** Be extremely careful with `rm -rf`, especially when working as root. Always verify the directory path before executing.

---

# 4. Directory Navigation Commands

## 4.1 pwd – Present Working Directory

**Purpose:** Displays your current directory location.

```bash
pwd
```

Example output:
```text
/root/raviteja
```

This means your current location is `/root/raviteja`.

---

## 4.2 cd – Change Directory

**Purpose:** Moves from one directory to another.

### Enter a Directory
```bash
cd raviteja
```

### Move One Directory Backward
```bash
cd ..
```

Example:

Current location:
```text
/root/raviteja/dasari
```

Execute:
```bash
cd ..
```

New location:
```text
/root/raviteja
```

### Move Two Directories Backward
```bash
cd ../..
```

Example:

Current location:
```text
/root/raviteja/dasari
```

New location:
```text
/root
```

### Move Three Directories Backward
```bash
cd ../../..
```

### Go to Root Directory
```bash
cd /
```

### Go to Home Directory
```bash
cd
```

or

```bash
cd ~
```

For the root user, this takes you to `/root`.

### Return to Previous Directory
```bash
cd -
```

This switches to your previous working directory.

### Enter a Nested Directory
```bash
cd hero/ravibabu
```

---

## 4.3 Understanding Linux Path Symbols

| Symbol | Meaning |
|---|---|
| `/` | Root directory |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Current user's home directory |
| `-` | Previous working directory |

### Absolute Path

An absolute path starts from `/`.

Example:
```bash
cd /root/raviteja/hero
```

You can execute this from any directory.

### Relative Path

A relative path starts from your current directory.

Example:
```bash
cd hero
```

This works if `hero` exists inside your current directory.

---

# 5. cp – Copy Files and Directories

**Purpose:** Copies files and directories.

## 5.1 Copy a File

### Syntax
```bash
cp source destination
```

Example:
```bash
cp ravi teja
```

Copies the contents of `ravi` into `teja`.

If `teja` exists, its contents are overwritten.

## 5.2 Copy a File into Another Directory

```bash
cp ravi /root/raviteja/
```

Copies `ravi` into `/root/raviteja/`.

## 5.3 Copy a Directory

To copy directories, use `-r`.

```bash
cp -r hero herione
```

Explanation:

| Part | Meaning |
|---|---|
| cp | Copy |
| -r | Recursive copy |
| hero | Source directory |
| herione | Destination directory |

If `herione` already exists, the result will be:

```text
herione/
└── hero/
    ├── ravibabu/
    └── teja/
```

## 5.4 Copy a Directory to a New Name

```bash
cp -r raviteja suresh
```

If `suresh` does not exist, Linux creates it as a copy of `raviteja`.

---

# 6. mv – Move and Rename Files

**Purpose:** Moves files/directories or renames them.

## 6.1 Move a File into a Directory

```bash
mv ravi hero
```

Moves the file `ravi` into the existing `hero` directory.

## 6.2 Move Multiple Files into a Directory

```bash
mv abhi mca prabhas hero
```

Moves all three files into the `hero` directory.

The destination must be a directory.

## 6.3 Rename a File

```bash
mv ravi raviteja
```

Renames the file `ravi` to `raviteja`, provided the destination is not an existing directory.

## 6.4 Rename a Directory

```bash
mv hero herione
```

Renames the directory `hero` to `herione` if the destination does not already exist.

**Remember:**

- `cp` = Copy. Original remains.
- `mv` = Move. Original is removed from its old location.

---

# 7. Linux User Management Basics

During practice, I connected to EC2 using SSH and switched to the root user.

## 7.1 SSH – Connect to EC2

```bash
ssh -i "devops-practice.pem" ec2-user@EC2_PUBLIC_DNS
```

Explanation:

| Part | Meaning |
|---|---|
| ssh | Secure Shell |
| -i | Identity/private key file |
| devops-practice.pem | EC2 private key |
| ec2-user | Default Amazon Linux user |
| EC2_PUBLIC_DNS | Public DNS of EC2 |

SSH allows secure remote access to an EC2 Linux server.

## 7.2 sudo su

```bash
sudo su
```

Switches to the root user.

## 7.3 sudo -i

```bash
sudo -i
```

Starts a root login shell and loads root's login environment.

## 7.4 Check Current User

```bash
whoami
```

Example output:
```text
root
```

**Important:** Root has administrative privileges. Avoid using root unnecessarily.

---

# 8. Mistakes I Made and Their Corrections

Learning Linux also means understanding mistakes.

## Mistake 1: Incorrect rm Command

Incorrect:
```bash
rm -f*
```

Error:
```text
rm: invalid option -- '*'
```

Correct:
```bash
rm -f *
```

Reason:

There must be a space between `-f` and `*`.

---

## Mistake 2: Incorrect cd Command

Incorrect:
```bash
cd..
```

Error:
```text
-bash: cd..: command not found
```

Correct:
```bash
cd ..
```

Reason:

A space is required between the command and its argument.

---

## Mistake 3: Multiple Arguments with cd

Incorrect:
```bash
cd dasari mangadevi
```

Error:
```text
bash: cd: too many arguments
```

Correct:
```bash
cd dasari
```

Reason:

`cd` accepts one destination path at a time.

---

## Mistake 4: Incorrect Directory Navigation

Incorrect:
```bash
cd ../cd ../
```

Correct:
```bash
cd ../..
```

Reason:

Use `..` to move to the parent directory. Do not insert another `cd` into the path.

---

## Mistake 5: Copying a Directory Without -r

Incorrect:
```bash
cp hero herione
```

Error:
```text
cp: -r not specified; omitting directory 'hero'
```

Correct:
```bash
cp -r hero herione
```

Reason:

Use `-r` to copy directories and their contents.

---

## Mistake 6: Removing a Non-empty Directory with rmdir

Incorrect:
```bash
rmdir dasari
```

Error:
```text
Directory not empty
```

Correct:
```bash
rm -r dasari
```

For forceful removal:
```bash
rm -rf dasari
```

Reason:

`rmdir` only removes empty directories.

---

## Mistake 7: Using the Wrong Command for Directory Removal

Incorrect:
```bash
rmdir -rf dasari
```

Error:
```text
rmdir: invalid option -- 'r'
```

Correct:
```bash
rm -rf dasari
```

Reason:

`-rf` belongs to `rm`, not `rmdir`.

---

## Mistake 8: Incorrect File Extension

You created:
```bash
touch ravi.py teja.py kiran,py
```

Notice the mistake:

`kiran,py` contains a comma instead of a dot.

Correct:
```bash
touch kiran.py
```

When you executed:
```bash
rm -f *.py
```

The files `ravi.py` and `teja.py` were deleted, but `kiran,py` remained.

Reason:

Linux treats commas and dots as different characters.

---

## Mistake 9: Moving Files into an Existing Directory with Conflicting Names

You tried:
```bash
mv abhi mca teja hero
```

The command encountered a conflict because `hero/teja` was already a directory, while `teja` was a regular file.

Linux cannot replace an existing directory with a regular file using a normal move operation.

**Lesson:** Before moving multiple files, inspect the destination:

```bash
ls -l hero
```

Then move files individually if necessary.

---

## Mistake 10: Executing a Directory Name as a Command

Incorrect:
```bash
hero
```

Error:
```text
-bash: hero: command not found
```

Correct:
```bash
cd hero
```

Reason:

`hero` is a directory, not an executable command.

---

# 9. Important Command Differences

| Command | Purpose |
|---|---|
| touch | Create files |
| ls | List files |
| ls -l | Detailed listing |
| pwd | Show current location |
| cd | Change directory |
| mkdir | Create directories |
| mkdir -p | Create nested directories |
| rm | Remove files |
| rm -f | Forcefully remove files |
| rm -r | Remove directories recursively |
| rm -rf | Forcefully remove directories and contents |
| rmdir | Remove empty directories |
| cp | Copy files |
| cp -r | Copy directories |
| mv | Move or rename files/directories |
| whoami | Display current username |
| sudo su | Switch to root user |
| sudo -i | Start root login shell |
| ssh | Connect to remote Linux server |

---

# 10. Hands-on Practice Exercises

Perform these exercises on your EC2 instance.

## Task 1: Create Files

```bash
mkdir linux-practice
cd linux-practice
touch ravi teja kiran abhi
ls -l
```

Expected result: Four empty files.

## Task 2: Create Directories

```bash
mkdir aws azure devops
ls -l
```

Expected result: Three directories.

## Task 3: Create Nested Directories

```bash
mkdir -p aws/ec2/linux
```

Verify:
```bash
ls -R aws
```

Expected structure:
```text
aws/
└── ec2/
    └── linux/
```

## Task 4: Navigate Between Directories

```bash
pwd
cd aws
pwd
cd ec2
pwd
cd ..
pwd
cd ../..
pwd
```

Observe how the location changes.

## Task 5: Copy Files

```bash
cp ravi teja
```

Verify:
```bash
ls -l
```

## Task 6: Copy Directories

```bash
cp -r aws azure
```

Verify:
```bash
ls -R azure
```

## Task 7: Move Files

```bash
mv abhi devops
```

Verify:
```bash
ls -l devops
```

## Task 8: Rename Files

```bash
mv kiran krishna
```

Verify:
```bash
ls
```

## Task 9: Remove Files

```bash
rm ravi
```

Verify:
```bash
ls
```

## Task 10: Remove Empty Directory

```bash
mkdir testing
rmdir testing
```

Verify:
```bash
ls
```

## Task 11: Remove a Directory with Contents

```bash
mkdir -p testing/demo
touch testing/demo/test.txt
```

Inspect:
```bash
ls -R testing
```

Remove:
```bash
rm -r testing
```

---

# 11. Important Linux Safety Practices

1. Always execute `pwd` before performing file deletion.
2. Use `ls -l` or `ls -la` to inspect files.
3. Avoid executing `rm -rf` without checking the path.
4. Avoid unnecessary root access.
5. Understand the difference between files and directories.
6. Use absolute paths when you are unsure about your current location.
7. Verify the result after every important operation.

---

# 12. What I Learned Today

By completing this practice, I learned:

- How to create multiple files using `touch`.
- How to list files using `ls`, `ls -l`, and `ll`.
- How to delete files using `rm`.
- How to create directories using `mkdir`.
- How to remove empty and non-empty directories.
- How to navigate using `cd`, `cd ..`, `cd ../..`, and `cd -`.
- How to identify my current location using `pwd`.
- How to copy files and directories using `cp`.
- How to move and rename files using `mv`.
- How to connect to an EC2 instance using SSH.
- How to switch to the root user using `sudo -i`.

**My Learning Goal:**

Build strong Linux fundamentals through daily hands-on practice on AWS EC2. Understand commands, their options, practical usage, and troubleshooting instead of simply memorising them.

---

**Next Learning Topics:**
- Linux file permissions: `chmod`, `chown`, `chgrp`
- File viewing: `cat`, `less`, `more`, `head`, `tail`
- Searching: `find`, `grep`, `locate`
- System monitoring: `lscpu`, `top`, `free`, `df`, `lsblk`
- Process management: `ps`, `kill`, `systemctl`
