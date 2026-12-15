# Linux vi and vim Editor – Complete Practice Notes

## 1. Introduction to vi and vim

- `vi` is a text editor available in Linux.
- `vim` stands for Vi Improved.
- Both editors are used to create, edit, and modify files directly from the Linux terminal.

### Open or Create a File

```bash
vi raviteja
vim raviteja
```

**Explanation:**
- `vi raviteja` – Opens the file named raviteja.
- `vim raviteja` – Opens the file using Vim.
- If the file does not exist, Vim opens a new empty file. It is created when you save it.

Check files:

```bash
ls
ls -l
ll
```

---

## 2. Three Main Modes in Vim

Vim has three important modes.

| Mode | Description |
|---|---|
| Normal Mode (Command Mode) | Used to navigate and execute editing commands. |
| Insert Mode | Used to type and edit text. |
| Command-Line Mode | Used to save, quit, search, and replace text. |

**Important:** When you open a file, Vim normally starts in Normal Mode.

Press `Esc` to return to Normal Mode.

---

## 3. Insert Mode Commands

These commands are used to enter Insert Mode.

| Command | Description |
|---|---|
| `i` | Insert text before the cursor. |
| `a` | Insert text after the cursor. |
| `I` | Move to the beginning of the line and enter Insert Mode. |
| `A` | Move to the end of the line and enter Insert Mode. |
| `o` | Create a new line below the current line. |
| `O` | Create a new line above the current line. |

### Example

1. Open a file using `vim raviteja`.
2. Press `i`.
3. Type your content.
4. Press `Esc` to return to Normal Mode.

---

## 4. Save and Quit Commands

These commands are used in Command-Line Mode.

| Command | Description |
|---|---|
| `:w` | Save the file. |
| `:q` | Quit Vim if there are no unsaved changes. |
| `:wq` | Save and quit. |
| `:q!` | Quit without saving changes. |
| `:wq!` | Force save and quit, when permitted. |
| `:x` | Save if changes exist and quit. |

### Example

```vim
:w
:wq
:q!
```

**Remember:**
- `w` = Write (Save).
- `q` = Quit.
- `!` = Force the operation.

---

## 5. Cursor Navigation Commands

These commands are used to move the cursor inside a file.

| Command | Description |
|---|---|
| `h` | Move left. |
| `j` | Move down. |
| `k` | Move up. |
| `l` | Move right. |
| `0` | Move to the beginning of the line. |
| `^` | Move to the first non-blank character. |
| `$` | Move to the end of the line. |
| `gg` | Move to the first line of the file. |
| `G` | Move to the last line of the file. |
| `:1` | Move to line 1. |
| `:10` | Move to line 10. |

### Examples

```vim
gg
G
:10
```

---

## 6. Display Line Numbers

To display line numbers inside Vim:

```vim
:set number
```

To hide line numbers:

```vim
:set nonumber
```

---

## 7. Copy and Paste Commands

These commands are used to copy and paste lines.

| Command | Description |
|---|---|
| `yy` | Copy the current line. |
| `p` | Paste after the current line. |
| `P` | Paste before the current line. |
| `5yy` | Copy 5 lines. |
| `5p` | Paste the copied content 5 times. |

### Example

1. Move the cursor to the required line.
2. Press `yy` to copy the line.
3. Move to the required location.
4. Press `p` to paste.

---

## 8. Delete Commands

| Command | Description |
|---|---|
| `dd` | Delete the current line. |
| `5dd` | Delete 5 lines. |
| `D` | Delete from the cursor to the end of the line. |
| `x` | Delete the character under the cursor. |

### Example

```vim
dd
5dd
```

**Remember:** `dd` deletes the current line, while `5dd` deletes five lines starting from the current line.

---

## 9. Undo and Redo Commands

| Command | Description |
|---|---|
| `u` | Undo the last change. |
| `Ctrl + r` | Redo the undone change. |

### Example

1. Delete a line using `dd`.
2. Press `u` to restore the deleted line.
3. Press `Ctrl + r` to redo the deletion.

---

## 10. Search Commands

Search for specific words inside a file.

| Command | Description |
|---|---|
| `/word` | Search forward. |
| `?word` | Search backward. |
| `n` | Move to the next matching result. |
| `N` | Move to the previous matching result. |

### Example

```vim
/the
```

Press `Enter` to search for the word `the`.

Press `n` to find the next occurrence.

---

## 11. Find and Replace Commands

Use the substitute command to replace text.

### Replace the first matching occurrence on each line

```vim
:%s/old/new/
```

### Replace all matching occurrences in the file

```vim
:%s/old/new/g
```

### Example

```vim
:%s/i/me/g
```

This replaces every occurrence of `i` with `me` throughout the file.

**Command explanation:**

- `%` – Apply to all lines.
- `s` – Substitute.
- `i` – Old text.
- `me` – New text.
- `g` – Replace all matching occurrences on each line.

---

# 12. Linux Commands to View File Content

These commands are executed directly in the Linux terminal.

## 12.1 cat Command

Display the complete file content.

```bash
cat raviteja
```

## 12.2 cat -n Command

Display file content with line numbers.

```bash
cat -n raviteja
```

## 12.3 head Command

Display the first 10 lines of a file.

```bash
head raviteja
```

Display the first 5 lines:

```bash
head -n 5 raviteja
```

## 12.4 tail Command

Display the last 10 lines of a file.

```bash
tail raviteja
```

Display the last 5 lines:

```bash
tail -n 5 raviteja
```

## 12.5 sed Command

Display a specific line from a file.

Example:

```bash
sed -n '50p' raviteja
```

This displays only line number 50.

**Command explanation:**

- `-n` – Disable automatic printing.
- `50p` – Print line number 50.
- `p` – Print.

Display lines 10 to 15:

```bash
sed -n '10,15p' raviteja
```

---

# 13. Copying and Appending File Content

## 13.1 cp Command

Copy content from one file to another file.

```bash
cp oldfile newfile
```

**Explanation:**

- `oldfile` – Source file.
- `newfile` – Destination file.

**Important:** If the destination file already exists, `cp` normally overwrites its existing content.

The original source file remains unchanged.

## 13.2 Append Content Using >>

To append content from one file to another without removing existing destination content:

```bash
cat oldfile >> newfile
```

### Example

```bash
touch tejabhai
cat raviteja >> tejabhai
cat tejabhai
```

**Explanation:**

1. `touch tejabhai` – Creates an empty file.
2. `cat raviteja >> tejabhai` – Appends the content of raviteja to tejabhai.
3. `cat tejabhai` – Displays the destination file content.

### Difference Between > and >>

| Operator | Description |
|---|---|
| `>` | Overwrites existing destination content. |
| `>>` | Appends content without deleting existing destination content. |

Example:

```bash
cat raviteja > tejabhai
cat raviteja >> tejabhai
```

---

# 14. Hands-on Practice

Follow these steps to practice all the commands.

### Step 1: Create a file

```bash
vim practice.txt
```

### Step 2: Insert content

Press `i` and type some text.

### Step 3: Save the file

Press `Esc` and execute:

```vim
:w
```

### Step 4: Display line numbers

```vim
:set number
```

### Step 5: Navigate through the file

```vim
gg
G
:3
```

### Step 6: Copy and paste

```vim
yy
p
```

### Step 7: Delete a line

```vim
dd
```

### Step 8: Undo and redo

```vim
u
```

Press `Ctrl + r` to redo.

### Step 9: Search for a word

```vim
/word
```

### Step 10: Save and exit

```vim
:wq
```

### Step 11: View file content

```bash
cat -n practice.txt
```

### Step 12: Display the first 5 lines

```bash
head -n 5 practice.txt
```

### Step 13: Display the last 5 lines

```bash
tail -n 5 practice.txt
```

### Step 14: Display a specific line

```bash
sed -n '3p' practice.txt
```

---

# 15. Quick Revision Cheat Sheet

| Requirement | Command |
|---|---|
| Open a file | `vim filename` |
| Insert text | `i` |
| Insert after cursor | `a` |
| Insert at beginning of line | `I` |
| Insert at end of line | `A` |
| Create a new line below | `o` |
| Create a new line above | `O` |
| Return to Normal Mode | `Esc` |
| Save file | `:w` |
| Quit editor | `:q` |
| Save and quit | `:wq` |
| Quit without saving | `:q!` |
| First line | `gg` |
| Last line | `G` |
| Go to line 10 | `:10` |
| Show line numbers | `:set number` |
| Copy current line | `yy` |
| Paste content | `p` |
| Delete current line | `dd` |
| Delete 5 lines | `5dd` |
| Undo | `u` |
| Redo | `Ctrl + r` |
| Search forward | `/word` |
| Search backward | `?word` |
| Replace all occurrences | `:%s/old/new/g` |
| Display file content | `cat filename` |
| Display with line numbers | `cat -n filename` |
| First 10 lines | `head filename` |
| Last 10 lines | `tail filename` |
| Display line 50 | `sed -n '50p' filename` |
| Copy a file | `cp oldfile newfile` |
| Append file content | `cat oldfile >> newfile` |

---

## Important Points to Remember

1. Normal Mode is used for navigation and editing commands.
2. Insert Mode is used to type text.
3. Command-Line Mode is used to save, quit, search, and replace.
4. Always press `Esc` before entering Normal Mode commands or save/quit commands.
5. `:wq` saves and exits.
6. `:q!` exits without saving.
7. `yy` copies a line.
8. `dd` deletes a line.
9. `u` undoes the last change.
10. `Ctrl + r` redoes the undone change.

**Practice every day. Understanding Linux commands through hands-on practice is more important than memorizing them.**
