# Linux Group Management – Complete Practice Notes

## 1. Introduction to Linux Groups

Linux groups are used to manage multiple users and their permissions.

Instead of assigning permissions individually to every user, Linux administrators can create groups and add users to those groups.

### Real-Time Example

Imagine a company has three teams:

| Team | Group Name |
|---|---|
| Development Team | developers |
| Security Team | security |
| DevOps Team | devsecops |

If multiple users work in the DevOps team, the administrator can create a `devsecops` group and add those users to it.

This makes user and permission management easier.

**Important:** Groups help administrators manage access to files, directories, and resources efficiently.

---

## 2. List All Groups in Linux

### Command

```bash
getent group
```

This command displays group information from the system's configured group databases.

### Example Output

```text
root:x:0:
bin:x:1:
daemon:x:2:
sys:x:3:
adm:x:4:ec2-user
wheel:x:10:ec2-user
users:x:100:
ec2-user:x:1000:
ravi:x:1001:
bhai:x:1003:
```

### Another Method

```bash
cat /etc/group
```

This displays locally defined groups from the `/etc/group` file.

### Difference

| Command | Description |
|---|---|
| `getent group` | Retrieves groups from configured group databases. |
| `cat /etc/group` | Displays locally defined group entries. |

---

## 3. Understanding /etc/group

Example:

```text
devsecops:x:1005:bhai
```

The format is:

```text
group_name:password:GID:members
```

| Field | Description |
|---|---|
| devsecops | Group name |
| x | Password placeholder |
| 1005 | Group ID (GID) |
| bhai | Group member |

### Important Points

- GID means Group ID.
- Every Linux group has a unique GID.
- Groups help manage permissions.
- One user can belong to multiple groups.

---

## 4. Create a New User

Before creating groups, I practised creating a new user.

### Command

```bash
useradd username
```

Example:

```bash
useradd kiren
```

Verify the user:

```bash
id kiren
```

Output:

```text
uid=1004(kiren) gid=1004(kiren) groups=1004(kiren)
```

**Explanation:**

- UID = User ID.
- GID = Primary Group ID.
- groups = Groups to which the user belongs.

A new user commonly gets a private primary group with the same name as the username.

---

## 5. Create a New Group

The `groupadd` command is used to create a new group.

### Syntax

```bash
groupadd group_name
```

### Example

```bash
groupadd devsecops
```

This creates a new group named `devsecops`.

### Verify Group Creation

```bash
getent group
```

Or check only the particular group:

```bash
getent group devsecops
```

Example output:

```text
devsecops:x:1005:
```

This confirms that the group was created.

**Important:** Group creation requires root privileges or appropriate sudo privileges.

Example:

```bash
sudo groupadd devsecops
```

---

## 6. Add a User to a Group

The `usermod` command is used to modify an existing user account.

To add a user to an additional group, use:

### Syntax

```bash
usermod -aG group_name username
```

### Example

```bash
usermod -aG devsecops bhai
```

This adds the user `bhai` to the `devsecops` group.

### Understanding the Command

| Part | Meaning |
|---|---|
| `usermod` | Modify user account |
| `-a` | Append the user to additional groups |
| `-G` | Specify supplementary groups |
| `devsecops` | Group name |
| `bhai` | Username |

### Important Difference Between -aG and -G

```bash
usermod -aG devsecops bhai
```

Adds `devsecops` without removing the user's existing supplementary group memberships.

```bash
usermod -G devsecops bhai
```

Replaces the user's supplementary group list with the specified group.

**Always use `-aG` when you want to add a user to another group without removing existing supplementary groups.**

### My Practical Experience

Initially, I executed:

```bash
usermod -aG devsecops
```

Output:

```text
Usage: usermod [options] LOGIN
```

### Why Did This Error Occur?

I forgot to provide the username.

Correct command:

```bash
usermod -aG devsecops bhai
```

### Verify Group Membership

```bash
id bhai
```

Or:

```bash
groups bhai
```

You can also check:

```bash
getent group devsecops
```

Example:

```text
devsecops:x:1005:bhai
```

---

## 7. Root Permissions for Group Management

During practice, I tried modifying users and groups without administrative permissions.

Normal users cannot automatically modify system-level user and group information.

For example:

```bash
usermod -aG devsecops bhai
```

This requires root privileges or appropriate sudo privileges.

### Switch to Root

```bash
sudo -i
```

Then execute:

```bash
usermod -aG devsecops bhai
```

### Important

The user performing group management must have the required administrative permissions.

In production environments, Linux administrators normally manage these operations.

---

## 8. Remove a User from a Group

The `gpasswd` command can remove a user from a supplementary group.

### Syntax

```bash
gpasswd -d username group_name
```

### Example

```bash
gpasswd -d bhai devsecops
```

Output:

```text
Removing user bhai from group devsecops
```

This removes `bhai` from the supplementary group `devsecops`.

### Verify

```bash
id bhai
```

Or:

```bash
getent group devsecops
```

The user `bhai` should no longer appear as a supplementary member of that group.

**Important:** Removing a user from a supplementary group does not delete the user account.

---

## 9. Important Linux Group Commands

| Command | Description |
|---|---|
| `getent group` | List all groups from configured group databases |
| `cat /etc/group` | Display local group entries |
| `getent group devsecops` | Check a particular group |
| `groupadd devsecops` | Create a new group |
| `groupdel devsecops` | Delete a group |
| `usermod -aG devsecops bhai` | Add user to supplementary group |
| `gpasswd -d bhai devsecops` | Remove user from supplementary group |
| `id bhai` | Display user and group information |
| `groups bhai` | Display group memberships of a user |

---

## 10. Difference Between User and Group

| User | Group |
|---|---|
| Represents an individual account. | Represents a collection of users. |
| Has a UID. | Has a GID. |
| Created using `useradd`. | Created using `groupadd`. |
| Deleted using `userdel`. | Deleted using `groupdel`. |
| Password managed using `passwd`. | Membership managed using commands such as `usermod` and `gpasswd`. |

### Example

```bash
useradd ravi
useradd bhai

groupadd devsecops

usermod -aG devsecops ravi
usermod -aG devsecops bhai
```

Now both users are members of the `devsecops` supplementary group.

Verify:

```bash
getent group devsecops
```

---

## 11. Hands-on Practice – Linux Group Management

Follow these steps on your Linux EC2 instance.

### Step 1: Check Existing Groups

```bash
getent group
```

### Step 2: Switch to Root

```bash
sudo -i
```

### Step 3: Create Three Users

```bash
useradd ravi
useradd teja
useradd bhai
```

### Step 4: Verify Users

```bash
getent passwd ravi
getent passwd teja
getent passwd bhai
```

### Step 5: Create a Group

```bash
groupadd devsecops
```

### Step 6: Verify Group Creation

```bash
getent group devsecops
```

### Step 7: Add Users to the Group

```bash
usermod -aG devsecops ravi
usermod -aG devsecops teja
usermod -aG devsecops bhai
```

### Step 8: Verify Group Membership

```bash
id ravi
id teja
id bhai
```

Or:

```bash
getent group devsecops
```

### Step 9: Remove One User from the Group

```bash
gpasswd -d teja devsecops
```

### Step 10: Verify Again

```bash
getent group devsecops
```

Teja should no longer be listed as a supplementary member.

### Step 11: Delete the Group

```bash
groupdel devsecops
```

**Note:** Delete the group only after checking that it is not being used as the primary group of any user.

---

## 12. Real-Time Production Examples

Imagine a company has the following structure:

| Username | Team |
|---|---|
| ravi | DevOps |
| teja | DevOps |
| bhai | Security |
| kiren | Security |

The administrator can create two groups:

```bash
groupadd devops
groupadd security
```

Add users:

```bash
usermod -aG devops ravi
usermod -aG devops teja

usermod -aG security bhai
usermod -aG security kiren
```

Verify:

```bash
getent group devops
getent group security
```

This approach makes it easier to manage team-based access.

### Why Are Groups Important?

1. Easy permission management.
2. Better access control.
3. Reduced administrative work.
4. Improved security.
5. Easier management of multiple users.

---

## 13. Important Points to Remember

1. `getent group` displays configured group database entries.
2. `groupadd` creates a new group.
3. `usermod` modifies an existing user.
4. `-aG` adds a user to supplementary groups without replacing existing supplementary memberships.
5. `gpasswd -d` removes a user from a group.
6. `id` displays UID, GID, and group membership.
7. `groups` displays group memberships.
8. One user can belong to multiple groups.
9. A group can contain multiple users.
10. Group management normally requires administrative privileges.

---

## 14. Quick Revision Cheat Sheet

```bash
# List all groups
getent group

# Display local group information
cat /etc/group

# Create a user
useradd ravi

# Create a group
groupadd devsecops

# Check a group
getent group devsecops

# Add user to a group
usermod -aG devsecops ravi

# Check user information
id ravi

# Display user's groups
groups ravi

# Remove user from a group
gpasswd -d ravi devsecops

# Delete a group
groupdel devsecops

# Switch to root
sudo -i
```

---

## My Learning Summary

Today I practised Linux Group Management on an AWS EC2 Linux instance.

Topics covered:

- Listing Linux groups.
- Understanding `/etc/group`.
- Creating users.
- Creating groups.
- Adding users to groups.
- Removing users from groups.
- Checking group memberships.
- Understanding root permissions.
- Practising `groupadd`, `usermod`, `gpasswd`, and `getent`.

**Learning Goal:** Understand how Linux administrators manage users, groups, and access permissions in real-time production environments.

Practice commands regularly instead of only memorizing them.
