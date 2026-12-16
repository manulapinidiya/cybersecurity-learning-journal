## Part 1

### Overview

This section covers essential Linux commands, filesystem navigation, file searching and shell operators. These skills form a foundation for Linux administration and security investigations.

### Talking to Linux

* **`whoami`**: Displays the effective username of the current user.
* **`echo`**: Outputs specified text directly to the terminal. Quotes can be used to preserve spacing and control shell interpretation.

**Practical Example:**

```bash
whoami
# Output: tryhackme

echo "hello world"
# Output: hello world
```

### Finding Your Way Around

* **`ls`**: Lists files and directories within the current directory.
* **`cd`**: Changes the current working directory.
* **`cat`**: Displays the contents of a file directly in the terminal.
* **`pwd`**: Prints the current working directory.

**Practical Example:**

```bash
pwd
# Output: /home/tryhackme

ls
# Output: Documents Downloads folder1 Pictures

cd folder1

ls
# Output: note.txt

cat note.txt
# Output: Linux practice notes
```

### Let the Machine Do the Searching

* **`find`**: Searches for files and directories based on attributes such as filename, size and type.
* **`grep`**: Searches for specific text patterns within files or command output.

**Practical Example:**

```bash
find . -name auth.log
# Output: ./auth.log

grep "Failed password" auth.log
# Output: Failed password for invalid user admin
```

### Shell Operators

* **`&`**: Runs a command in the background, allowing continued use of the terminal.
* **`&&`**: Executes the second command only if the first command completes successfully.
* **`>`**: Redirects command output into a file, overwriting its existing content.
* **`>>`**: Appends command output to a file without overwriting its existing content.

**Practical Example:**

```bash
# Run a command in the background
sleep 60 &

# List contents if changing directory succeeds
cd /var/log && ls

# Overwrite and append file content
echo "TryHackMe" > thm
echo "Linux Fundamentals" >> thm

cat thm
# Output:
# TryHackMe
# Linux Fundamentals
```

### Security Relevance

 * Identifying the current user during system investigations.
 * Locating files of interest using find.
 * Searching authentication logs for suspicious activity using grep.
 * Redirecting command output for evidence collection and analysis.

### Key Takeaways

* Developed confidence in navigating the Linux filesystem using the terminal.
* Learned how to efficiently locate files and search their contents using `find` and `grep`.
* Understood how shell operators can simplify command execution and output management.
* Gained foundational Linux skills applicable to system administration and cybersecurity investigations.