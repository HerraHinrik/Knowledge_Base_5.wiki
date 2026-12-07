<h3>1. In the context of password storage, what is the purpose of "Salting"? </h3>
Answer: To add random data before hashing, so precomputed tables fail.
<h3>2. A project publishes a large file for anyone to download. Users must be able to check that it really came from the project, without being given any secret. What does the project publish alongside the file? </h3>
Answer: A signature over the file, made with the project's private key.
<h3>3. A web application stores each password as SHA-256 of the password plus a per-user salt. Logging in is fast. What is the weakness? </h3>
Answer: A general-purpose hash is cheap, so each guess is cheap to check.
<h3>4. Flame in 2012 got Windows to accept a certificate that chained to a Microsoft root and signed malware with it. Which property of the hash had failed? </h3>
Answer: Collision resistance, because two different files shared a digest.
<h3>5. A program makes a session key with its language's usual random function, seeded from the clock. What is wrong with that? </h3>
Answer: The output follows from the seed, so the key can be recomputed.
<h3>6. A server presents a self-signed certificate. What does replacing it with one issued by a certificate authority actually buy?</h3> 
Answer: A client that trusts the authority accepts the key without warning.
<h3>7. Two parties agree a key over a channel that an eavesdropper can read in full. What does the exchange not tell either of them? </h3>
Answer: That the party at the other end is who they think it is.
<h3>8. Bob receives a message and a code computed under the key he shares with Alice. He is confident Alice sent it. Can he prove that to Charlie?</h3>
Answer: No, because Bob holds that key too, so he could have produced it.
<h3>9. TLS agrees a key with asymmetric cryptography and then protects the traffic with a symmetric cipher. Why not use asymmetric cryptography for the traffic as well? </h3>
Answer: Asymmetric encryption is slow and suits small inputs only.
<h3>10. Eight CA keys sat in trust stores for about eighteen months before anyone noticed. What check, made when the certificate was issued, would have caught them? </h3>
Answer: Verifying the private key is a full-length number before signing it.
