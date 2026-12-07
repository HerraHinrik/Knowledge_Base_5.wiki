<h3>1. In the x86_64 program stack diagram, where is the "Return Address" located relative to the Saved Base Pointer (RBP)?  </h3>
Answer: It is stored at a higher memory address (RBP + 8).
<h3>2. Why is gets() considered highly dangerous and removed from modern C standards? </h3>
Answer: It gives the caller no way to limit how many characters are written into the buffer.
<h3>3. Rust's safe subset is memory-safe by construction. Why can a Rust program still end up with a memory-safety bug? </h3>
Answer: Safe code can call unsafe blocks, and dependencies may contain them.
<h3>4. The Memory Layout picture splits a process into Text, Data, BSS, Heap and Stack. Which region holds the global and static variables the program never initialises? </h3>
Answer: BSS, which the runtime fills with zeroes.
<h3>5. The crafting slide fixes the offset at 40 bytes. Why is that number critical for the exploit to work? </h3>
Answer: It is the padding up to the return address, so the next eight bytes replace RIP.
<h3>6. To successfully redirect execution to the reachMe function, which of the following must be true? </h3>
Answer: You must know the address of the reachMe function. & You must input the address in Little Endian format (reverse byte order) if using an x86/64 processor.
<h3>7. The program receives SIGSEGV when the payload overwrites the return address with 0x4141414141414141. Why does this crash happen? </h3>
Answer: RIP now holds 0x4141..., an address nothing is mapped at.
<h3>8. In pwntools, what does the line p = process("./program") do? </h3>
Answer: It starts the binary as a child process the script can send to and read from.
<h3>9. In a use-after-free, what does the program do? </h3>
Answer: Uses a pointer after the block was freed, so the memory may be someone else's.
<h3>10. Why do attackers often look for the gadget pop rdi; ret when building a ROP chain on x86-64? </h3>
Answer: It allows setting the first function argument, which goes in RDI
