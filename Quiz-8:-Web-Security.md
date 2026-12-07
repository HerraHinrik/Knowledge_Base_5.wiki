<h3>1. A developer creates a registration form using HTML tags <input type="email">, <input type="password"> and a JavaScript function that checks if the password is at least 12 characters long. Why are these measures insufficient for security? </h3>
Answer: An attacker can bypass the browser and send raw HTTP requests directly to the server.
<h3>2. Which of the following components are considered part of a web application's "Attack Surface"? </h3>
Answer 1: The HTTP User-Agent header sent by the browser. <br>
Answer 2: The hidden ?debug=true parameter that the developer forgot to remove. <br>
Answer 3: A third-party JavaScript library used to display charts (e.g., Chart.js). <br>
Answer 4: The API endpoint /api/v1/deleteAccount that has no UI button linked to it.)
<h3>3. You are reviewing a colleague's code. They attempt to prevent SQL Injection by writing a function that deletes the characters ' (single quote) and ; (semicolon) from all user input. How would you evaluate this approach </h3>
Answer: It is insecure; attackers can often use other characters or encodings to bypass "blacklists."
<h3>4. In the context of an SQL Injection attack, what is the primary function of the payload ' OR '1'='1? </h3>
Answer: To alter the logic of the SQL statement so the WHERE clause always evaluates to true.
<h3>5. An attacker successfully exploits a Cross-Site Scripting (XSS) vulnerability on a banking website. What is the most likely immediate consequence? </h3>
Answer: The attacker's script executes in the victim's browser, allowing them to hijack the victim's session
<h3>6. Which of the following mechanisms help mitigate the risk of XSS?</h3>
Answer 1: Implementing a Content Security Policy (CSP). & Context-aware Output Encoding (converting < to &lt;). <br>
Answer 2: Setting the HttpOnly flag on session cookies.
<h3>7. You log into a web application and notice the URL is site.com/profile?user_id=450. You change the number to 451 and suddenly see another user's private email and address. What specific vulnerability have you discovered?</h3>
Answer: Insecure Direct Object Reference (IDOR)
<h3>8. In the authorisation-code flow, which of these travel through the browser rather than over the back channel between the application and the provider?</h3>
Answer: The authorisation code, in the query string of the redirect. & The state value the client issued earlier, returned with the code.
<h3>9. An API endpoint takes `PUT /api/users/42` and binds the whole JSON body to the user record. A client sends `{"email":"a@b.c","role":"admin"}`, and the reply shows `"role":"admin"`. What went wrong?</h3> 
Answer: Mass assignment: the framework wrote fields the client was never meant to set.
<h3>10. You have updated every library listed in your project's configuration file to the latest secure version. However, a security scan still blocks your deployment, citing a critical vulnerability in a library you did not install and does not appear in your configuration file. What is the most likely explanation?</h3>
Answer: It is a Transitive Dependency (a dependency of one of your dependencies) buried deep in the tree.
