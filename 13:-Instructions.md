The instructions that are executed by the AGC are integral to the understanding of both the hardware and the software.  They are described here so as not to clutter the design section.  In the following sections, L is the location of the instruction and K is the data address (i.e. the operand) of the instruction.  Items in parenthesis preceded by “c” mean the resulting contents of that variable.  Items in parenthesis preceded by “b” mean the contents before the operations.  The “editing if K is 0020 – 0023” means the bit shifts and rotates occur.  

There are both “voluntary” and “involuntary” instructions.  The voluntary instructions are the ones that can be coded, compiled and placed in fixed memory to execute.  The involuntary instructions are triggered as part of counter interrupts and cannot be coded into a fixed memory program.  The only involuntary instruction implemented here is the PINC instruction due to the limited counters implemented.  

1.  TC K: Transfer Control

This instruction transfers control to address K after placing the return address into Q.  The special cases are K = 3, 4 & 6. 
   
> c(Q) ← L + 1

2. 