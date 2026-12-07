<h3>1. Which of the following best describes the "Trusted Computing Base" (TCB)? </h3>
Answer: The hardware, firmware and software the guarantees rest on
<h3>2. What is the primary architectural difference between the Kernel and User Space?</h3> 
Answer: The Kernel runs in Ring 0 with full hardware access; User Space is restricted.
<h3>3. Which of these produce the audit record, by enabling auditing or generating the evidence, rather than only reading it? </h3>
Answer 1: The Linux audit daemon, with rules that watch /etc/shadow <br>
Answer 2: A stored hash of /bin/login, compared so a Trojan raises an alarm
<h3>4. A "Race Condition" (specifically TOCTOU) exploits which specific aspect of an Operating System? </h3>
Answer: The gap between the permission check and the use, which a context switch can fill.
<h3>5. If a binary file /usr/bin/program has the SUID bit set and is owned by root, what happens when a standard user executes it? </h3>
Answer: The program runs as root, the file's owner, until the process exits.
<h3>6. Why is the SUID bit a dangerous attack vector for Privilege Escalation? </h3>
Answer 1: find / -perm -4000 lists them, an attacker's shortlist of entry points.<br>
Answer 2: A bug in the SUID binary, like a buffer overflow, yields a root shell.
<h3>7. Which of the following are true of Mandatory Access Control? </h3>
Answer 1: SELinux and the mobile operating systems implement it. <br>
Answer 2: A web-server process cannot read /home even as root. <br>
Answer 3: A system policy decides, and a user cannot override it.)
<h3>8. Files, devices and sockets all pass the same permission check on Linux. Why is one check enough for all three? </h3>
Answer: All three are reached as file descriptors, so one interface governs them.
<h3>9. sudo -l shows: (root) NOPASSWD: /usr/bin/find for an ordinary account. Why does one permitted program amount to root? </h3>
Answer: It runs as uid 0, and its own arguments start a shell that stays uid 0
<h3>10. 30 3 * * * root /usr/local/bin/backup.sh runs the script as root in /etc/crontab. The line pasted into a user's own crontab does not. Why? </h3>
Answer: A user's table has no user field: root is the command's first word.
