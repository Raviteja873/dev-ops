# Git Merge Conflict and Conflict Resolution in GitHub

## 1. What is a merge conflict?

A merge conflict occurs when Git cannot automatically combine changes from two branches. The developer needs to manually resolve the conflict and complete the merge.

## 2. Real-world example – Restaurant menu

Imagine you are a restaurant owner. The original price of biryani is ₹200. You give two employees separate copies of the menu and ask them to update it.

- Employee 1 changes the price from ₹200 to ₹250.
- Employee 2 changes the price from ₹200 to ₹300.

Now you want to combine both menus into a single menu. Both employees changed the price of the same item to different values. Which price should be kept: ₹250 or ₹300? The restaurant owner must manually decide before finalizing the menu.

<!-- Insert restaurant menu conflict diagram here -->

The same situation happens in Git when two developers modify the same part of a file differently in separate branches. Git cannot automatically decide which change is correct, so it stops the merge and asks the developer to resolve the conflict.

## 3. Developer example

```mermaid
flowchart TD
 A[Original code: x = 0] --> B[DEV 1: x = 1]
 A --> C[DEV 2: x = 7]
 B --> D[Git merge conflict]
 C --> D
 D --> E[Manual resolution]
```

<img width="757" height="317" alt="image" src="https://github.com/user-attachments/assets/380e1758-41d7-4dd2-939e-1190b48f5534" />


## 4. Hands-on practice in GitHub

### Step 1: Select the raviteja branch

Open the existing `azure` file in the `raviteja` branch and add the following content. Commit the changes.

```text
x = 10
y = 20
z = x * y
```

<!-- Insert raviteja branch Azure file screenshot here -->

### Step 2: Create the teja branch

Create a branch named `teja` from the same original version, before the conflicting edits. Open `azure`, change its content and commit it.

```text
x = 10
y = 20
z = x - 1
```

**Important:** Both branches need different edits to the same original section. Creating `teja` from the already-modified `raviteja` branch may not produce a conflict.

<img width="940" height="481" alt="image" src="https://github.com/user-attachments/assets/d3087a45-f2d3-401b-ba2c-ca66588d868f" />


### Step 3: Compare and pull request

Merge `teja` into `raviteja` through GitHub. Click **Compare & pull request**.

| Branch type | Name |
|---|---|
| Base (destination) | raviteja |
| Compare (source) | teja |

<img width="940" height="538" alt="image" src="https://github.com/user-attachments/assets/867c5e5b-3f9a-4d8b-9538-193aad7b6951" />


### Step 4: Merge conflict detected

GitHub displays a message similar to:

```text
Can't automatically merge.
Don't worry, you can still create the pull request.
```

Click **Create pull request**. GitHub identifies the conflicting `azure` file.

<img width="940" height="187" alt="image" src="https://github.com/user-attachments/assets/b2cf0740-8d66-4e41-b0ad-7dda970d5ee0" />


### Step 5: Resolve conflicts

Click **Resolve conflicts** in GitHub. Example conflict markers:

```text
x = 10
y = 20
<<<<<<< teja
z = x - 1
=======
z = x * y
>>>>>>> raviteja
```

| Marker | Purpose |
|---|---|
| `<<<<<<<` | Beginning of conflict |
| `=======` | Separates versions |
| `>>>>>>>` | End of conflict |

<img width="940" height="187" alt="image" src="https://github.com/user-attachments/assets/29df9ea7-43b3-4e7b-b009-3f3a7bf32113" />


## 5. Ways to resolve a conflict

- Accept Current Change: keep the current branch's changes.
- Accept Incoming Change: keep the incoming branch's changes.
- Accept Both Changes: combine both versions and adjust the code if necessary.

These labels are common in editors such as VS Code. GitHub's web editor generally requires manually editing the content and removing conflict markers. Check the branch labels before choosing a version.

Keep raviteja changes:

```text
x = 10
y = 20
z = x * y
```

Keep teja changes:

```text
x = 10
y = 20
z = x - 1
```

Keep both calculations (illustrative example):

```text
x = 10
y = 20
z_multiply = x * y
z_subtract = x - 1
```

### Step 6: Mark as resolved

1. Remove conflict markers and verify the final content.
2. Click **Mark as resolved**.
3. Click **Commit merge**.
4. Complete the pull request using **Merge pull request**, if available.
5. Click **Confirm merge**.

<img width="940" height="313" alt="image" src="https://github.com/user-attachments/assets/e76c581c-7253-4596-a110-448181ba65b3" />




## 6. Real-world DevOps usage

Multiple developers may modify the same application code, configuration files, Dockerfiles, Terraform files or CI/CD pipeline files. Git stops conflicting merges so developers can review both versions, communicate and verify the final code.

## 7. Quick reference

| Concept | Meaning |
|---|---|
| Merge conflict | Git cannot automatically combine conflicting changes |
| Base branch | Destination branch |
| Compare branch | Source branch |
| Conflict markers | Identify conflicting sections |
| Resolve conflicts | Select or combine changes manually |
| Mark as resolved | Confirm conflict resolution |
| Commit merge | Save the resolution |

**Practice note:** The dictated expressions were unclear and were interpreted as `z = x * y` and `z = x - 1`. Conflict markers and messages are illustrative, not captured terminal output. The common-ancestor requirement was added to make the exercise reproducible. No successful final merge output was supplied.
