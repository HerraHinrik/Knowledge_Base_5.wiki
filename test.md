### Security Tools

| Command | What it does | Example | Command | What it does | Example |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `nmap` | Scan hosts/networks for active devices, open ports, and services/OS | `nmap -sV target` | `curl` | Transfer data via HTTP/HTTPS/FTP; test APIs and inspect headers | `curl -I https://example.com` |
| `smbclient` | Access SMB/CIFS shares, list shares, and transfer files | `smbclient //host/share` | `gobuster` | Brute-force hidden web directories, files, DNS subdomains, or vhosts | `gobuster dir -u URL -w list.txt` |
| `dirb` | Classic web scanner that brute-forces directories and files | `dirb http://target/` | `nc` | Read/write network connections, banner grab, listen, or run shells | `nc -lvnp 4444` |
| `ssh` | Connect securely to a remote machine over an encrypted session | `ssh user@host` | `scp` | Copy files/directories securely between local and remote hosts over SSH | `scp file.txt user@host:/tmp/` |
| `exiftool` | Read, write, and edit metadata in media and document files | `exiftool photo.jpg` | `journalctl` | Query and display systemd-journald logs on Linux | `journalctl -u ssh.service` |
| `log show` | Query and export unified system logs on macOS | `log show --last 1h` | `Get-WinEvent` | PowerShell cmdlet to query Windows Event Logs via filters/XPath | `Get-WinEvent -LogName System` |
| `dmesg` | Print or control kernel ring buffer messages since boot | `dmesg -T` | `volatility` | Memory forensics framework for analyzing RAM dumps | `volatility -f mem.raw pslist` |
| `qemu-img` | Create, convert, inspect, and manage VM disk images | `qemu-img info disk.qcow2` | `find` | Search directory trees by name, size, type, permissions, or time | `find / -perm -4000 2>/dev/null` |
| `grep` | Search text or output for matching strings or regex patterns | `grep -rn "key" /etc` | `sha256sum` | Compute or verify SHA-256 checksums for integrity/tampering | `sha256sum -c checksums.txt` |
| `sudo -l` | List commands current user can run with `sudo` | `sudo -l` | `chmod` | Change read, write, and execute permissions (symbolic or octal) | `chmod 755 script.sh` |
| `chown` | Change user and/or group owner of files or directories | `chown user:group file` | `file` | Identify true file type from contents/magic bytes | `file binary_blob` |
| `unzip` | Extract files from `.zip` compressed archives | `unzip archive.zip` | `strings` | Extract printable character sequences from binaries or dumps | `strings firmware.bin` |
| `objdump` | Disassemble compiled binaries and show object file info | `objdump -d prog` | `checksec` | Report enabled binary security mitigations (NX/DEP, ASLR/PIE, etc.) | `checksec --file=./vuln` |
| `ROPgadget` | Search executable binaries for ROP gadgets ending in `ret` | `ROPgadget --binary ./vuln` | `gdb` | Interactive debugger for stepping, breakpoints, registers, and crashes | `gdb ./vuln` |

---

### Shell Commands

| Command | What it does | Example | Command | What it does | Example |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `pwd` | Print full path of current working directory | `pwd` | `ls` | List files and subdirectories | `ls -la` |
| `cd` | Change current working directory | `cd /var/log` | `cat` | Print entire contents of one or more files to stdout | `cat file.txt` |
| `less` | View large text files interactively one screen at a time | `less app.log` | `more` | Older pager displaying file output one screen at a time | `more notes.txt` |
| `head` | Output first N lines of a file or stream (default 10) | `head -n 10 app.log` | `tail` | Output last N lines (default 10); `-f` follows live appended lines | `tail -f /var/log/syslog` |
| `grep` | Filter lines matching a text pattern or regex | `grep "error" app.log` | `find` | Locate files and folders across directories by attributes/filters | `find . -name "*.log"` |
| `sort` | Sort lines of text alphabetically, numerically, or by column/key | `sort -n numbers.txt` | `uniq` | Filter adjacent duplicate lines (often with `sort` and `-c`) | `sort items.txt \| uniq -c` |
| `cut` | Extract specific fields or character ranges using a delimiter/position | `cut -d: -f1 /etc/passwd` | `tr` | Translate, squeeze, or delete characters from stdin | `tr 'a-z' 'A-Z'` |
| `sed` | Stream editor for scripted text transforms (e.g., `s/old/new/g`) | `sed 's/foo/bar/g' file.txt` | `awk` | Pattern-scanning/text processing for structured fields and summaries | `awk '{print $1}' access.log` |
| `xargs` | Build and execute command lines from stdin input | `find . -name "*.tmp" \| xargs rm` | `jq` | Parse, filter, format, and query JSON data from command line | `jq '.items[]' data.json` |
| `whoami` | Print username of currently effective user | `whoami` | `id` | Display current user's UID, primary GID, and supplementary GIDs | `id` |
| `ps` | Show snapshot of currently running processes | `ps aux` | `top` | Real-time interactive view of processes, CPU/memory, and load | `top` |
| `kill` | Send a signal (e.g., `SIGTERM` or `SIGKILL` / `-9`) to a PID | `kill -9 1234` | `sudo` | Run a single command with elevated privileges (typically `root`) | `sudo apt update` |
| `date` | Display or set system date and time | `date` | `cp` | Copy files or directories (`-r` for recursive directory copies) | `cp -r src/ backup/` |
| `mv` | Move or rename files and directories | `mv old.txt new.txt` | `rm` | Remove files or directories (`-r` recursive, `-f` force) | `rm -rf temp_dir/` |
| `mkdir` | Create one or more new directories (`-p` creates parent dirs) | `mkdir -p a/b/c` | `touch` | Create empty file or update access/modification timestamps | `touch newfile.txt` |
| `chmod` | Modify read, write, and execute permissions on files/dirs | `chmod u+x run.sh` | `history` | Show previously executed commands from session/history file | `history` |
| `man` | Open manual page documentation for a command/utility/syscall | `man tar` | `echo` | Print text or variable values to standard output | `echo "$PATH"` |
| `tee` | Read stdin and write to both stdout and one or more files | `cmd \| tee out.txt` | `alias` | Create a custom shortcut name for a command or command string | `alias ll='ls -la'` |
| `which` | Show full path of executable that will run for a command name | `which python3` | `file` | Identify file type based on file content rather than name | `file sample.bin` |
| `strings` | Extract printable text strings from binary files | `strings app` | `dmesg` | Display kernel ring buffer messages | `dmesg` |

---

### Shell Operators & Wildcards

| Command | What it does | Example | Command | What it does | Example |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `\|` (Pipe) | Send stdout of one command directly as stdin of the next | `ps aux \| grep nginx` | `>` (Overwrite Redirect) | Redirect command output to a file, creating or overwriting it | `echo "hello" > out.txt` |
| `>>` (Append Redirect) | Redirect command output to a file, appending without erasing | `date >> log.txt` | `*` (Asterisk Wildcard) | Match zero or more characters in a filename/path (no leading `.`) | `rm *.tmp` |
| `?` (Question Mark) | Match any single character in a filename or path | `ls report?.pdf` | `~` (Tilde) | Expand to current user's home directory (or `~user` for another) | `cd ~/Desktop` |