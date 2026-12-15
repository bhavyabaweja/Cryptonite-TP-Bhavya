# Cryptonite: Linux Command-Line Notes

My notes and worked solutions for the Linux command-line modules I completed on [pwn.college](https://pwn.college) during the Cryptonite task phase. Each module is a short series of hands-on challenges, and every file here records the concept, the commands I used, and the things that tripped me up.

## Modules

| # | Module | What it covers | Key commands |
|---|--------|----------------|--------------|
| 01 | [Hello Hackers](01_Hello_Hackers.md) | Commands vs. arguments | `echo` |
| 02 | [Pondering Paths](02_Pondering_Paths.md) | Filesystem tree, absolute and relative paths, `.` and `..`, `~` expansion | `cd`, `pwd` |
| 03 | [Comprehending Commands](03_Comprehending_Commands.md) | Reading, listing, creating, finding and linking files, hidden files | `cat`, `ls -a`, `grep`, `touch`, `rm`, `mkdir`, `find`, `ln -s` |
| 04 | [Digesting Documentation](04_Digesting_Documentation.md) | Learning a tool from `--help`, man pages and shell builtin help | `man`, `man -k`, `help`, `--help` |
| 05 | [File Globbing](05_File_Globbbing.md) | Wildcards and character classes, including negation | `*`, `?`, `[abc]`, `[!abc]` |
| 06 | [Practicing Piping](06_Practicing_Piping.md) | Redirecting stdin, stdout and stderr, pipes, process substitution | `>`, `>>`, `2>`, `<`, `2>&1`, `tee` |
| 07 | [Shell Variables](07_Shell_Variables.md) | Setting, printing, exporting and reading variables | `export`, `env`, `read`, `$(...)` |
| 08 | [Processes and Jobs](08_Processes_and_Jobs.md) | Listing, killing, suspending and backgrounding processes, exit codes | `ps aux`, `kill`, `fg`, `bg`, `&`, `$?` |
| 09 | [Perceiving Permissions](09_Perceiving_Permissions.md) | Ownership, groups, permission bits, the SUID bit | `chown`, `chgrp`, `chmod`, `id` |
| 10 | [Untangling Users](10_Untangling_Users.md) | Switching users, privilege escalation, password hashes | `su`, `sudo`, `john` |
| 11 | [Chaining Commands](11_Chaining_Commands.md) | Command chaining and basic shell scripts | `;`, `bash script.sh`, `chmod +x` |
| 12 | [The PATH Variable](12_Pondering_Path.md) | How the shell finds commands, extending and hijacking `PATH` | `PATH`, `export` |

## Key takeaways

- A path is either absolute (starts at `/`) or relative to where you are, and the shell expands `~` only at the start of a word.
- - Every process has three streams: stdin (0), stdout (1) and stderr (2). Pipes carry stdout only, so use `2>&1` to include errors.
  - - A variable is not visible to child processes until it is exported.
    - - Permissions are set per owner, group and others, and a file's SUID bit makes a program run with its owner's privileges.
      - - `su` switches user, while `sudo` runs a single command with elevated rights.
        - - The shell runs whatever it finds first in `PATH`, so the order of its directories matters for both convenience and security.
         
          - ## Repository layout
         
          - Files are numbered in the order the modules were completed. Each follows the same pattern: a heading for each challenge, a short explanation of the concept, then the commands used.
          - 
