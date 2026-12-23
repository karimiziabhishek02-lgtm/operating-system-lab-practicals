# Operating System Lab – Practicals 1 and 2

Lab work on Linux commands, file system navigation, file permissions, process management and shell scripting.

## Contents

| Week | Task | Topic | Files |
|---|---|---|---|
| 1 | 1 | File system navigation and file operations | [Program](practical%20week%201/p-1) |
| 1 | 2 | Miscellaneous commands, redirection and pipes | [Program](practical%20week%201/p-2), [Screenshots](practical%20week%201) |
| 2 | 3 | File permissions and ownership | [Document](practical%20week%202/p-1/P-1.docx), [Screenshot 1](practical%20week%202/p-1/p%201-1.png), [Screenshot 2](practical%20week%202/p-1/p%201-2.png) |
| 2 | 4 | Process management and shell scripting | [Document](practical%20week%202/p-2/P-2.docx) |

## Requirements

- Linux, Ubuntu on WSL, or Google Cloud Shell
- Bash shell
- `sudo` access (for `chown` and installing packages)
- `ncal` for the `cal` command, if it is missing:

```bash
sudo apt update
sudo apt install ncal
```

## Getting Started

```bash
git clone https://github.com/karimiziabhishek02-lgtm/operating-system-lab-practical-1-2.git
cd operating-system-lab-practical-1-2
```

Open the program or document for a task and run the commands one at a time in the terminal.

## Task 1: File System Navigation

**Aim:** Navigate the file system and create, copy, move and delete files and directories.

**Commands:** `man`, `pwd`, `ls`, `cd`, `mkdir`, `rmdir`, `touch`, `cp`, `mv`, `rm`, `cat`, `more`, `head`, `tail`

## Task 2: Miscellaneous Commands, Redirection and Pipes

**Aim:** Use system and text-processing commands, and redirect or chain their output.

**Commands:** `date`, `cal`, `who`, `whoami`, `echo`, `clear`, `history`, `wc`, `sort`, `grep`, `find`

**Operators:** `>` (overwrite), `>>` (append), `|` (pipe)

```bash
grep "CSE" students.txt | wc -l
```

## Task 3: File Permissions and Ownership

**Aim:** Inspect and change permissions and ownership, and observe their effect on read, write and execute access.

**Commands:** `ls -l`, `chmod` (symbolic and octal), `chown`, `umask`, `id`

| Octal | Permissions | Meaning |
|---|---|---|
| 755 | `rwxr-xr-x` | Owner has full access; others can read and execute |
| 644 | `rw-r--r--` | Owner can read and write; others can read |
| 600 | `rw-------` | Only the owner can read and write |

## Task 4: Process Management and Shell Scripting

**Aim:** Monitor and control processes, and automate a file-management task.

**Commands:** `ps`, `top`, `kill`, `jobs`, `bg`, `fg`

The script `file_management.sh` (source code is in the Task 4 document) creates a `Backup` directory if needed, copies every `.txt` file from `Source` into it, and counts the files copied.

```bash
chmod +x file_management.sh
./file_management.sh
```

Expected output on the first run with three sample `.txt` files:

```
Backup directory created
Copied: Source/file1.txt
Copied: Source/file2.txt
Copied: Source/file3.txt
Total files copied: 3
```

## Outcome

These practicals cover working with files and directories, processing text from the command line, managing permissions, controlling processes and writing a basic Bash script.

## Author

[karimiziabhishek02-lgtm](https://github.com/karimiziabhishek02-lgtm)
