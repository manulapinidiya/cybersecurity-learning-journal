## Part 2 – Linux Fundamentals

### Overview

This section covers command-line arguments, file and directory management, Linux filesystem structure, file permissions, and user account management.

### Command-Line Arguments

Linux commands accept options (flags) that modify their default behavior.

| Command | Description |
|---|---|
| `ls -a` | Lists all files, including hidden files. |
| `ls --help` | Displays available options and command usage. |
| `man ls` | Opens the manual page for the `ls` command. |

Hidden files and directories begin with a dot (`.`). Manual pages can be navigated using the arrow keys and exited by pressing `q`.

### File and Directory Management

| Command | Description | Example |
|---|---|---|
| `touch` | Creates an empty file if it does not exist. | `touch notes.txt` |
| `mkdir` | Creates a directory. | `mkdir documents` |
| `cp` | Copies a file or directory. | `cp notes.txt backup.txt` |
| `mv` | Moves or renames a file or directory. | `mv notes.txt report.txt` |
| `rm` | Removes a file or directory. | `rm notes.txt` |

The `-r` option allows commands such as `cp` and `rm` to operate recursively on directories.

**Practical Example:**

```bash
mkdir reports
touch notes.txt
cp notes.txt reports/backup.txt
mv notes.txt report.txt
rm report.txt
```

### Common Linux Directories

The Linux filesystem follows a hierarchical structure starting from the root directory (`/`).

| Directory | Purpose |
|---|---|
| `/etc` | Stores system and application configuration files, including `passwd`, `shadow`, and `sudoers`. |
| `/var` | Stores frequently changing data, including system logs and databases. |
| `/root` | Home directory of the root superuser. |
| `/tmp` | Stores temporary files and may be cleared automatically or during reboot. |

### File Permissions and Ownership

Linux permissions control how users interact with files and directories.

| Permission | Symbol | File | Directory |
|---|---|---|---|
| Read | `r` | Read contents | List contents |
| Write | `w` | Modify contents | Create or remove entries |
| Execute | `x` | Execute the file | Access or traverse the directory |

Permissions are assigned to three categories:

- **Owner:** The user who owns the file.
- **Group:** Users belonging to the file's assigned group.
- **Others:** All remaining users.

**Practical Example:**

```bash
ls -l
```

Example output:

```text
-rw-r----- 1 user1 developers 128 Dec 16 notes.txt
```

- Owner (`user1`): Read and write.
- Group (`developers`): Read only.
- Others: No access.

### Switching Users

The `su` command allows users to switch between user accounts.

```bash
su -l user2
whoami
```

The `-l` option starts a login shell using the target user's environment. Authentication is normally required unless the command is executed by the root user.

### Security Relevance

- Hidden files may contain sensitive information or malicious scripts.
- System logs in `/var/log` are valuable for security monitoring and incident investigations.
- Incorrect file permissions can expose sensitive information or allow unauthorized modifications.
- The `/tmp` directory may be abused by attackers to store malicious files.
- Proper user and group management supports the principle of least privilege.

### Key Takeaways

- Use command-line arguments to extend command functionality.
- Create, copy, move, and remove files and directories.
- Understand the purpose of common Linux system directories.
- Interpret file permissions and ownership.
- Switch between user accounts and understand access restrictions.
