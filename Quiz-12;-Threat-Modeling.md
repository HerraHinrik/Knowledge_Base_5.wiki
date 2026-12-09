### 1. A message says an account is suspended and offers a link to restore it. The habit is to stop before clicking. Why does stopping help?
Answer: It takes away the pressure the message was built on.
### 2. One group argues that a phone hotspot makes cafe Wi-Fi safe, and another that a padlock proves a site is honest. Which statements are correct?
Answer 1: A login over HTTPS is already encrypted, so the cafe network sees little of it
Answer 2: A hotspot protects against the network operator, not against a phishing page.
Answer 3: A certificate warning means the chain to a trusted root did not validate.
### 3. A sign-in approval appears on your phone while you are not signing in anywhere. What does that most directly tell you?
Answer: Somebody already has your password and wants the second factor.
### 4. A laptop locks itself after two minutes and needs a password to wake. Which threats does that leave open? 
Answer 1: Someone watching the password being typed from behind. <br>
Answer 2: Someone who takes the powered-off laptop and reads its disk.
### 5. A web application runs as its own unprivileged user instead of as root. What does that change?
Answer: It limits what a compromised application can reach. 
### 6. An application validates every input and uses parameterised queries. Which problem remains?
Answer: A logged in user changing an ID to read another user's record
### 7.The habit is never to pipe a download straight into a shell. Which risk does it leave alone?
Answer: A package installed normally from a registry with a hijacked maintainer.
### 8. A key was committed and pushed an hour ago, and a later commit deletes the file. Which statements are correct? 
Answer 1:  The key is still in the repository history, whatever the next commit does.<br>
Answer 2:  A secret left in shell history or pasted into a chat is outside that scan.<br>
Answer 3: A scan that runs before each commit would have stopped it leaving at all.
### 9. A private SSH key is protected by a passphrase. Which attack does that stop?
Answer: Someone who copies the key file from a shared machine.
### 10. A service is about to be exposed to the internet and the group checks what it publishes. What does that check find first?
Answer: A debug endpoint and an admin page nobody meant to expose.