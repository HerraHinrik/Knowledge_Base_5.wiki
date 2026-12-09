<h3>1. The current directory holds `a.log` and `sub/` holds `b.log`. `find . -name '*.log'` lists both; `find . -name *.log` lists only `./a.log`. Why? </h3>
Answer: Unquoted, the shell expands `*.log` against the current directory before `find` runs, leaving one name.
<h3>2. What is the fundamental difference in how Bash and PowerShell handle piping (|)? </h3>
Answer: Bash pipes text streams; PowerShell pipes .NET Objects.
<h3>3. A Linux administrator switches to PowerShell and types `ls -la` to see hidden files. What happens? </h3>
Answer: It runs, but `ls` is an alias for `Get-ChildItem`, which has no `-la` parameter at all.
<h3>4. You have a text output where the spacing between columns is messy and inconsistent. You need to extract exactly the 3rd column. Which tool is best suited for this?</h3>
Answer: awk
<h3>5. Which of the following statements is TRUE regarding the `*` symbol?</h3>
Answer: In File Globs, `*` matches "everything." In Regex, `*` matches "zero or more of the previous element."
<h3>6. You are writing a script to delete files in a directory that may contain malicious filenames (like `-rf`). Which of the following are valid ways to prevent Wildcard Injection? </h3>
Answer: rm ./* & rm -- *
<h3>7. Consider the command: `sh -c "rm $userInput"`. If a malicious user inputs `file.txt; rm -rf /`, why does rm try to delete /? </h3>
Answer: The shell that `-c` starts parses the expanded text, reads the semicolon as a command separator, and runs both deletes.
<h3>8. What is the purpose of the "Shebang" (`#!/bin/bash`) at the very first line of a Unix script? </h3>
Answer: It names the interpreter - Bash, Python, Ruby - that the operating system should hand the file to
<h3>9. Why is passing a password as a flag (e.g., `mysql -u root -pSecret123`) considered a security vulnerability? </h3>
Answer: The shell writes the command you typed into its history file, so the password sits in plain text on the disk.
<h3>10. In Bash, you might use `cut` or `awk` to extract data. In PowerShell, you would typically use which command to achieve the same result?</h3>
Answer: Select-Object
