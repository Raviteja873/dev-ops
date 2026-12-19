# Linux User Management – Complete Practice Notes

## 1. Introduction to Linux Users

Linux is a multi-user operating system. Multiple users can access and use the same Linux machine with different permissions.

In Linux, we have different types of users:

1. Root User
2. Normal Users
3. System Users

### Root User

The root user is the superuser in Linux.

Think of the root user as the **King of the Linux system**.

- Root has UID 0.
- Root has extensive administrative permissions.
- Root can create and delete users.
- Root can modify system configurations.
- Root can install and remove software.
- Root can manage file permissions.

**Important:** In production environments, administrators generally avoid giving everyone root access. They follow the Principle of Least Privilege.

### Normal User

A normal user has limited permissions.

Examples:
- ec2-user
- ravi
- teja

Normal users can perform their assigned tasks but cannot automatically perform all administrative operations.

### System User

System users are generally created for running system services and background processes.

Examples:
- bin
- daemon
- nobody
- sshd

These accounts usually do not allow interactive login.

---

# 2. List All Linux Users

There are two commands I practised to list users.

### Command 1: getent passwd

```bash
getent passwd
```

Displays user account information from the system's configured user databases.

### Command 2: cat /etc/passwd

```bash
cat /etc/passwd
```

Displays locally defined user account entries stored in `/etc/passwd`.

**Difference:**

- `getent passwd` – Retrieves users through the system's configured account database sources.
- `cat /etc/passwd` – Displays entries in the local `/etc/passwd` file.

### Example Output

```text
root:x:0:0:root:/root:/bin/bash
bin:x:1:1:bin:/bin:/sbin/nologin
daemon:x:2:2:daemon:/sbin:/nologin
ec2-user:x:1000:1000:EC2 Default User:/home/ec2-user:/bin/bash
```

### Understanding /etc/passwd Fields

Example:

```text
ec2-user:x:1000:1000:EC2 Default User:/home/ec2-user:/bin/bash
```

| Field | Description |
|---|---|
| ec2-user | Username |
| x | Password information is stored separately |
| 1000 | User ID (UID) |
| 1000 | Primary Group ID (GID) |
| EC2 Default User | User description |
| /home/ec2-user | Home directory |
| /bin/bash | Login shell |

**Important:**

- UID 0 = Root user.
- UID 1000 and above commonly represent regular users on many Linux distributions.
- System account UID ranges depend on the Linux distribution and configuration.

---

# 3. Why Do We Need to Create Users?

In real-time production environments, multiple employees and administrators work on the same Linux servers.

Instead of sharing one root account, administrators create individual user accounts.

### Reasons for Creating Users

1. To provide individual login credentials.
2. To maintain security.
3. To assign different permissions.
4. To follow the Principle of Least Privilege.
5. To track user activities.
6. To prevent unauthorized access.

### Real-Time Example

Imagine a company has three employees:

| Employee | Username | Permission |
|---|---|---|
| Ravi | ravi | Application access |
| Teja | teja | Log file access |
| Krishna | krishna | Monitoring access |

Each employee should receive only the permissions required for their responsibilities.

**Remember:** Linux administrators and system administrators commonly manage user accounts and permissions.

---

# 4. Create a New User

### Command

```bash
useradd username
```

Example:

```bash
useradd ravi
```

This command creates a new user named `ravi`.

### My Practical Experience

Initially, I tried creating a user using the ec2-user account.

```bash
[ec2-user@ip-172-31-70-145 ~]$ useradd ravi
```

Output:

```text
useradd: Permission denied.
useradd: cannot lock /etc/passwd; try again later.
```

### Why Did This Error Occur?

The ec2-user account does not automatically have permission to modify system user account files.

User creation requires root privileges or appropriate sudo privileges.

### Correct Method 1: Switch to Root

```bash
sudo su
```

Now the terminal prompt changes:

```bash
[root@ip-172-31-70-145 ec2-user]#
```

Create the user:

```bash
useradd ravi
```

### Correct Method 2: Use sudo Directly

```bash
sudo useradd ravi
```

Both methods require appropriate administrative privileges.

---

# 5. Verify User Creation

After creating a user, verify it using:

```bash
getent passwd
```

Or check a particular user:

```bash
getent passwd ravi
```

Example output:

```text
ravi:x:1001:1001::/home/ravi:/bin/bash
```

This confirms that the user account exists.

---

# 6. Switch Between Linux Users

To switch from one user account to another, use the `su` command.

### Syntax

```bash
su - username
```

### Example

```bash
su - ravi
```

Output:

```bash
[ravi@ip-172-31-70-145 ~]$
```

Now we are logged in as the ravi user.

### What Does the Hyphen (-) Mean?

The hyphen starts a login shell.

It loads the target user's login environment and takes you to their home directory.

### Check Current User

```bash
whoami
```

Example output:

```text
ravi
```

---

# 7. Set a Password for a User

After creating a user, we can assign a password.

### Syntax

```bash
passwd username
```

### Example

```bash
passwd ravi
```

Output:

```text
Changing password for user ravi.
New password:
Retype new password:
```

Enter the new password and confirm it.

**Important:**

- Password characters are not displayed while typing.
- Use a strong password.
- Root can set or reset passwords for other users.
- A normal user can generally change their own password.

Example error:

```text
BAD PASSWORD: The password is shorter than 8 characters
```

This indicates that the password does not satisfy the system's password policy.

---

# 8. Understanding sudo Permissions

The `sudo` command allows an authorized user to execute commands with elevated privileges.

Example:

```bash
sudo su
```

This attempts to switch to a root shell.

### My Practical Experience

After switching to the ravi user, I tried:

```bash
sudo su
```

Output:

```text
ravi is not in the sudoers file.
```

### Why Did This Error Occur?

The ravi user was not authorized to execute sudo commands.

Creating a normal user does not automatically provide administrative permissions.

**Remember:**

- Root has administrative privileges.
- ec2-user commonly has sudo privileges on Amazon Linux EC2 instances.
- Normal users do not automatically have sudo privileges.
- Administrators should grant sudo access only when required.

---

# 9. Switch to Root User

There are different ways to obtain a root shell.

### Method 1

```bash
sudo su
```

### Method 2

```bash
sudo -i
```

`sudo -i` starts a root login shell and loads the root user's login environment.

Example:

```bash
[ec2-user@ip-172-31-70-145 ~]$ sudo -i
[root@ip-172-31-70-145 ~]#
```

Check the current user:

```bash
whoami
```

Output:

```text
root
```

---

# 10. Check User Information Using id

The `id` command displays UID, GID, and group membership.

### Syntax

```bash
id username
```

### Example

```bash
id ravi
```

Output:

```text
uid=1001(ravi) gid=1001(ravi) groups=1001(ravi)
```

### Understanding the Output

| Term | Meaning |
|---|---|
| uid | User ID |
| gid | Primary Group ID |
| groups | Groups to which the user belongs |

Example:

```text
uid=1001(ravi)
```

The UID of ravi is 1001.

```text
gid=1001(ravi)
```

The primary group ID is 1001.

---

# 11. Delete a Linux User

The `userdel` command is used to delete a user account.

There are two important methods.

### Method 1: Delete User Account Only

Syntax:

```bash
userdel username
```

Example:

```bash
userdel teja
```

This removes the user account but does not automatically remove the user's home directory.

### Method 2: Delete User Account and Home Directory

Syntax:

```bash
userdel -r username
```

Example:

```bash
userdel -r ravi
```

Here:

- `userdel` = Delete the user account.
- `-r` = Remove the user's home directory and mail spool.

### Difference Between userdel and userdel -r

| Command | Result |
|---|---|
| `userdel ravi` | Deletes the account but leaves the home directory. |
| `userdel -r ravi` | Deletes the account and removes the home directory and mail spool. |

### My Practical Experience

First, I executed:

```bash
userdel teja
```

Then I checked:

```bash
cd /home/
ll
```

The teja directory was still present.

Its ownership appeared as numeric UID and GID values because the corresponding user and group names were no longer available.

Then I tried:

```bash
userdel -r teja
```

Output:

```text
userdel: user 'teja' does not exist
```

### Why Did This Happen?

I had already deleted the teja account using `userdel teja`.

The account no longer existed, so I could not delete it again using `userdel -r`.

**Important:** If you need to remove both the account and its home directory, use `userdel -r username` directly.

---

# 12. Linux Home Directory

In Linux, normal users commonly have their individual home directories inside `/home`.

### Command

```bash
cd /home/
```

Display directories:

```bash
ll
```

Example output:

```text
drwx------. 2 bhai     bhai     62 Dec 19 09:14 bhai
drwx------. 3 ec2-user ec2-user 95 Dec 19 09:10 ec2-user
drwx------. 2 ravi     ravi     83 Dec 19 09:06 ravi
drwx------. 2 teja     teja     62 Dec 19 09:14 teja
```

### Explanation

| Directory | Description |
|---|---|
| /home/ravi | Home directory of ravi |
| /home/teja | Home directory of teja |
| /home/bhai | Home directory of bhai |
| /home/ec2-user | Home directory of ec2-user |
| /root | Home directory of root |

**Remember:**

- Normal users commonly have home directories under `/home`.
- Root user's home directory is `/root`.
- User accounts and home directories are different things.
- Deleting a user without `-r` can leave the home directory behind.

---

# 13. Creating Multiple Users

During my practice, I tried creating multiple users using one command.

```bash
useradd teja krishna kiran
```

Output:

```text
Usage: useradd [options] LOGIN
```

### Why Did This Happen?

The `useradd` command normally accepts one login name per execution.

To create multiple users, execute the command separately.

Example:

```bash
useradd teja
useradd krishna
useradd kiran
```

Similarly, delete users separately:

```bash
userdel teja
userdel krishna
userdel kiran
```

**Remember:** Basic `useradd` and `userdel` commands handle one username per execution.

---

# 14. Important Mistakes I Made During Practice

| Mistake | Correct Command |
|---|---|
| `gentent passwd` | `getent passwd` |
| `userdd teja` | `useradd teja` |
| Creating users without administrative privileges | `sudo useradd teja` |
| `useradd teja krishna kiran` | Execute `useradd` separately for each user |
| Trying sudo from an unauthorized account | Use an authorized administrative account |
| `userdel teja bhai` | Execute `userdel` separately |
| Trying `userdel -r teja` after already deleting teja | Use `userdel -r` when deleting the account initially |

---

# 15. Important Linux User Management Commands

| Command | Description |
|---|---|
| `getent passwd` | List user accounts from configured account databases |
| `cat /etc/passwd` | Display local user account entries |
| `getent passwd ravi` | Check a particular user |
| `useradd ravi` | Create a user |
| `passwd ravi` | Set or change user password |
| `su - ravi` | Switch to ravi |
| `whoami` | Display current username |
| `id ravi` | Display user ID and group information |
| `sudo su` | Switch to root shell if authorized |
| `sudo -i` | Start root login shell if authorized |
| `userdel ravi` | Delete user account |
| `userdel -r ravi` | Delete user and home directory |
| `cd /home/` | Navigate to home directory location |
| `ll` | List files and directories |
| `exit` | Exit current shell |

---

# 16. Introduction to Linux Groups

Linux groups are used to manage permissions for multiple users.

Instead of assigning permissions individually to every user, administrators can create groups and assign users to those groups.

### List All Groups

```bash
getent group
```

This displays group information from the system's configured group databases.

Another command:

```bash
cat /etc/group
```

This displays locally defined groups.

### Example Group Entry

```text
ec2-user:x:1000:
```

Group file format:

```text
group_name:password:GID:members
```

| Field | Description |
|---|---|
| group_name | Group name |
| x | Group password placeholder |
| GID | Group ID |
| members | Supplementary group members |

**Example:**

Imagine a company has 10 Linux users working on the same application.

Instead of giving permissions to each user individually, the Linux administrator can create an application group and assign all 10 users to that group.

This makes permission management easier.

---

# 17. Hands-on Practice – User Management

Practice these commands on your Linux EC2 instance.

### Step 1: Check existing users

```bash
getent passwd
```

### Step 2: Check current user

```bash
whoami
```

### Step 3: Switch to root

```bash
sudo -i
```

### Step 4: Create a new user

```bash
useradd ravi
```

### Step 5: Set the password

```bash
passwd ravi
```

### Step 6: Verify user creation

```bash
getent passwd ravi
```

### Step 7: Check user ID

```bash
id ravi
```

### Step 8: Switch to the new user

```bash
su - ravi
```

### Step 9: Check current username

```bash
whoami
```

### Step 10: Return to the previous shell

```bash
exit
```

### Step 11: Delete the user

```bash
userdel -r ravi
```

### Step 12: Verify deletion

```bash
getent passwd ravi
```

If the account was successfully deleted, this command will not return a user entry.

---

# 18. Important Real-Time Production Knowledge

1. Never share root credentials with normal users.
2. Follow the Principle of Least Privilege.
3. Create individual accounts for employees.
4. Provide sudo permissions only when required.
5. Use strong passwords and appropriate authentication policies.
6. Remove accounts when employees no longer require access.
7. Verify user and group permissions before making changes.
8. Avoid deleting accounts without checking their files and running processes.
9. Follow company security policies for production servers.

---

## Final Revision

**Linux User Management = Creating, Managing, Switching, and Deleting Users.**

The most important commands from today's practice:

```bash
getent passwd
cat /etc/passwd

sudo -i

useradd ravi
passwd ravi

getent passwd ravi
id ravi

su - ravi
whoami

exit

userdel ravi
userdel -r ravi

cd /home/
ll

getent group
cat /etc/group
```

**My Learning Goal:**

Understand Linux user management practically and learn how Linux administrators manage users, groups, permissions, and access in real-time production environments.
