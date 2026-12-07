<h3>1. What is the fundamental concept of virtualization? </h3>
Answer: Creating a software-based, isolated computer system that runs on a physical machine.

<h3>2. Which of the following are primary benefits of using virtualization over individual physical computers?</h3> 
Answer 1: Tenants who never meet each other can share one machine safely. <br>
Answer 2: Unknown code can be run and thrown away without risking the host.<br>
Answer 3: A crash or a compromise in one workload stays away from the others.

<h3> 3. Which virtualization method is characterized by the guest operating system being modified or having special drivers to communicate directly with the hypervisor for better performance? </h3>
Answer: Paravirtualisation

<h3>4. Regarding OS-Level Virtualisation (Containerisation), which of the following statements are true?</h3> 
Answer 1: Containers offer extremely lightweight and fast startup times.<br>
Answer 2: Containers are fundamentally less isolated than traditional Virtual Machines due to a shared kernel.<br>
Answer 3: An image carries the application and its dependencies, so it runs the same on a laptop and on a server.

<h3>5. What is "VM/Container Escape" in the context of virtualization security?</h3> 
Answer: An attacker leaving a guest VM or container to control the host.

<h3>6. When comparing the inherent isolation mechanisms, which of the following typically offers the least level of isolation among the common virtualization methods discussed? </h3>
Answer: OS-Level Virtualisation (Containerisation)

<h3>7. For OS-based virtualization (containers), what is the primary purpose of "orchestration"? </h3>
Answer: To automate deploying, scaling and networking containers across hosts.

<h3>8. In a multi-tenant cloud environment, what is the primary concern with side-channel attacks in virtualisation? </h3>
Answer: A malicious VM inferring a neighbour's data from shared caches and timing.

<h3>9. What is the main security risk associated with using untrusted or vulnerable container images from public repositories? </h3>
Answer: They may carry malware, unpatched flaws or a bad configuration onto the host.

<h3>10. Which of the following are crucial mitigation strategies for enhancing virtualisation security? </h3>
Answer: Implementing strong access control for management interfaces. & Segmenting management networks from guest networks. & Regularly patching hypervisors, hosts, and guests.