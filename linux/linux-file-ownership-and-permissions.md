# Linux File Ownership, Group Ownership, and Permissions

**Suggested file name:** `linux-file-ownership-and-permissions.md`

## 1. Linux File Ownership

Every Linux file and directory has an owner (user), an associated group, and permissions.

Example:

```bash
-rw-r--r--. 1 ravi ravi 0 Dec 19 10:28 aws
```

| Field | Meaning |
|---|---|
| `-` | Regular file |
| `rw-r--r--` | Permissions |
| `1` | Number of hard links |
| First `ravi` | Owner (user) |
| Second `ravi` | Group |
| `0` | File size in bytes |
| `aws` | File name |

The first username is the file owner. The second name is the group associated with the file.

## 2. Check Ownership and Permissions

```bash
ls -l
```

Or, where the `ll` alias is configured:

```bash
ll
```

To inspect a directory itself:

```bash
ls -ld /home/ravi
```

## 3. Switch Between Users

```bash
su - ravi
whoami
```

`su` switches users. The `-` starts a login shell for the target user.

### Switching from `ec2-user` to another user

A direct command such as `su - rahul` may ask for Rahul's password and fail if you do not know it.

If `ec2-user` has sudo privileges, become root first:

```bash
sudo -i
su - rahul
```

`sudo -i` opens a root login shell. Use root privileges carefully.

## 4. Create Files and Understand Their Default Ownership

Switch to `ravi` and create files:

```bash
su - ravi
touch aws azure gcp ravi jagadeep
ll
```

Example:

```text
-rw-r--r--. 1 ravi ravi 0 Dec 19 10:28 aws
-rw-r--r--. 1 ravi ravi 0 Dec 19 10:28 azure
-rw-r--r--. 1 ravi ravi 0 Dec 19 10:28 gcp
-rw-r--r--. 1 ravi ravi 0 Dec 19 10:28 jagadeep
-rw-r--r--. 1 ravi ravi 0 Dec 19 10:28 ravi
```

Normally, the user who creates a file becomes its owner, and the file is assigned that user's primary group (subject to directory settings and system configuration).

## 5. Create a User and a Group

Run administrative commands as root or with suitable sudo privileges:

```bash
sudo -i
useradd jenkins
groupadd docker
```

Check:

```bash
id jenkins
getent group docker
```

If `docker` already exists, `groupadd docker` reports that it already exists. Do not create it again.

Switch to the new user and create files:

```bash
su - jenkins
touch raviteja bhia aws azure
ll
```

The files will normally show `jenkins` as the owner and `jenkins` as the group (the user's primary group).

## 6. Change File Owner and Group with `chown`

The `chown` command changes the owner and/or group associated with files and directories.

### Change both owner and group

Syntax:

```bash
chown username:groupname filename
```

Example:

```bash
chown jenkins:docker aws azure
```

This sets the owner to `jenkins` and the group to `docker` for both files.

**Do not put spaces around the colon.**

Incorrect:

```bash
chown jenkins : docker aws azure
```

Correct:

```bash
chown jenkins:docker aws azure
```

Verify:

```bash
ls -l
```

### Change only the group

```bash
chown :docker aws
```

This changes the group to `docker` while keeping the current owner.

### Change only the owner

```bash
chown ravi aws
```

This changes the owner to `ravi` while keeping the current group.

### Change ownership of multiple files

```bash
chown rahul:developers dasari ravi teja
```

This changes the owner to `rahul` and group to `developers` for all three files.

Run the command from the directory containing those files, or provide full paths:

```bash
chown rahul:developers /home/rahul/dasari /home/rahul/ravi /home/rahul/teja
```

### Change ownership recursively

`-R` applies the ownership change to a directory and everything inside it:

```bash
chown -R rahul:developers /home/rahul/project
```

Be careful with recursive ownership changes, especially on system directories.

**Privilege note:** Changing another user's file owner generally requires root privileges. A regular user can change a file's group only to a group they belong to, subject to system permissions.

## 7. Linux File Permissions

Linux has three permission categories:

1. **User (u):** The file owner.
2. **Group (g):** Users who belong to the file's group.
3. **Others (o):** All other users.

Linux uses three basic permissions:

| Permission | Symbol | Numeric value | Meaning |
|---|---:|---:|---|
| Read | `r` | 4 | View/read file contents |
| Write | `w` | 2 | Modify file contents |
| Execute | `x` | 1 | Execute a file or access a directory |
| No permission | `-` | 0 | No permission |

### Permission calculation

Add the numeric values for the enabled permissions:

- Read + Write + Execute = `4 + 2 + 1 = 7`
- Read + Write = `4 + 2 + 0 = 6`
- Read + Execute = `4 + 0 + 1 = 5`
- Read only = `4 + 0 + 0 = 4`
- Write + Execute = `0 + 2 + 1 = 3`
- Write only = `0 + 2 + 0 = 2`
- Execute only = `0 + 0 + 1 = 1`
- No permission = `0 + 0 + 0 = 0`

### Example: Understand permission `644`

```text
-rw-r--r--
```

| Category | Symbols | Calculation | Number |
|---|---|---:|---:|
| User | `rw-` | 4 + 2 + 0 | 6 |
| Group | `r--` | 4 + 0 + 0 | 4 |
| Others | `r--` | 4 + 0 + 0 | 4 |

Therefore, the numeric permission is:

```text
644
```

Meaning:
- Owner: read and write.
- Group: read only.
- Others: read only.

The first character (`-` in this example) identifies the file type. It is not part of the three-digit permission calculation.

## 8. Change Permissions with `chmod`

The `chmod` command changes file or directory permissions.

Syntax:

```bash
chmod permission filename
```

### Give full permissions using `777`

The number `7` means:

```text
Read + Write + Execute
4 + 2 + 1 = 7
```

The three digits in `777` apply to:

| Category | Number | Permissions |
|---|---:|---|
| User | 7 | Read, write, execute |
| Group | 7 | Read, write, execute |
| Others | 7 | Read, write, execute |

Command:

```bash
chmod 777 dasari
```

Check:

```bash
ll
```

Expected permission display:

```text
-rwxrwxrwx. 1 rahul developers 0 Dec 19 10:46 dasari
```

All three categories have read, write, and execute permissions.

**Security note:** `777` gives everyone full permissions. Avoid using it as a routine fix, especially on production systems. Grant only the permissions required.

### Change permissions for matching entries in the current directory

```bash
chmod 777 *
```

The `*` wildcard matches non-hidden entries in the current directory. This can affect files and directories, so check your current location and the matched items before running it.

Correct:

```bash
chmod 777 *
```

Incorrect:

```bash
chmod 777*
```

The space separates the permission value from the file-name pattern.

### Common numeric permissions

| Mode | User | Group | Others | Meaning |
|---|---|---|---|---|
| `777` | `rwx` | `rwx` | `rwx` | Everyone has full permissions |
| `755` | `rwx` | `r-x` | `r-x` | Owner has full permissions; others can read and execute |
| `700` | `rwx` | `---` | `---` | Only owner has permissions |
| `644` | `rw-` | `r--` | `r--` | Owner can read/write; others can read |
| `600` | `rw-` | `---` | `---` | Only owner can read/write |

## 9. Common Mistakes from Practice

### Mistake 1: Typing the wrong filename

Incorrect:

```bash
chmod 777 dasri
```

If the actual file is `dasari`, Linux reports that `dasri` does not exist.

Correct:

```bash
chmod 777 dasari
```

### Mistake 2: Forgetting the space before `*`

Incorrect:

```bash
chmod 777*
```

Correct:

```bash
chmod 777 *
```

### Mistake 3: Confusing `chown` and `chmod`

| Command | Purpose |
|---|---|
| `chown` | Changes file owner and/or group |
| `chmod` | Changes file permissions |

Remember:
- `chown` = ownership.
- `chmod` = permissions.

### Mistake 4: Putting spaces around the colon in `chown`

Incorrect:

```bash
chown rahul : developers dasari
```

Correct:

```bash
chown rahul:developers dasari
```

### Mistake 5: Running a command in the wrong directory

If a file is in `/home/rahul`, but your current directory is `/root`, a command using only the filename may not find it.

Use the full path:

```bash
chown rahul:developers /home/rahul/dasari
```

## 10. Practical Exercise

Perform these tasks on your Linux EC2 instance:

1. Become root using `sudo -i`.
2. Create a user named `developer`.
3. Create a group named `cloudteam`.
4. Add `developer` to the supplementary group `cloudteam`.
5. Switch to `developer`.
6. Create five files: `aws`, `azure`, `linux`, `docker`, and `kubernetes`.
7. Check their owner, group, and permissions using `ls -l`.
8. Return to root.
9. Change the owner and group of the five files to `developer:cloudteam`.
10. Set the permissions of `aws` to `644`.
11. Set the permissions of `docker` to `755`.
12. Verify the results.

Commands:

```bash
sudo -i

useradd developer
groupadd cloudteam
usermod -aG cloudteam developer

su - developer

touch aws azure linux docker kubernetes
ls -l

exit

chown developer:cloudteam /home/developer/aws /home/developer/azure /home/developer/linux /home/developer/docker /home/developer/kubernetes

chmod 644 /home/developer/aws
chmod 755 /home/developer/docker

ls -l /home/developer/
id developer
```

Expected:
- All five files have owner `developer`.
- All five files have group `cloudteam`.
- `aws` has permission `644`.
- `docker` has permission `755`.

## 11. Quick Revision

| Command | Purpose |
|---|---|
| `whoami` | Show current username |
| `sudo -i` | Open a root login shell |
| `su - username` | Switch to another user |
| `touch filename` | Create an empty file |
| `ls -l` | Show permissions and ownership |
| `id username` | Show user ID and group memberships |
| `getent group` | Look up group entries |
| `useradd username` | Create a user |
| `groupadd groupname` | Create a group |
| `usermod -aG group user` | Add a user to a supplementary group |
| `chown user:group file` | Change owner and group |
| `chown :group file` | Change only the group |
| `chmod 644 file` | Set permissions to `644` |
| `chmod 777 file` | Give everyone read, write, and execute permissions |
| `chmod 777 *` | Set `777` on matching non-hidden entries in the current directory |
| `chown -R user:group directory` | Change ownership recursively |

## Key Takeaways

- Every file has an owner, a group, and permissions.
- `ls -l` helps you inspect all three.
- `chown` changes ownership.
- `chmod` changes permissions.
- `r = 4`, `w = 2`, and `x = 1`.
- `644` means owner can read/write; group and others can read.
- `777` gives everyone read, write, and execute permissions.
- Use the least permissions needed. Avoid `777` on production systems.
