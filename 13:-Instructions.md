The instructions that are executed by the AGC are integral to the understanding of both the hardware and the software.  They are described here so as not to clutter the design section.  In the following sections, L is the location of the instruction and K is the data address (i.e. the operand) of the instruction.  Items in parenthesis preceded by “c” mean the resulting contents of that variable.  Items in parenthesis preceded by “b” mean the contents before the operations.  The “editing if K is 0020 – 0023” means the bit shifts and rotates occur.  

There are both “voluntary” and “involuntary” instructions.  The voluntary instructions are the ones that can be coded, compiled and placed in fixed memory to execute.  The involuntary instructions are triggered as part of counter interrupts and cannot be coded into a fixed memory program.  The only involuntary instruction implemented here is the PINC instruction due to the limited counters implemented.  

1.  **TC K: Transfer Control**

This instruction transfers control to address K after placing the return address into Q.  The special cases are K = 3, 4 & 6. 
   
> c(Q) ← L + 1

2.  **TC 3: RELINT: Allow Interrupts**

This instruction allows the resumption of interrupts after the INHINT instruction.

3.  **TC 4: INHINT: Inhibit Interrupts**

This instruction inhibits interrupts from occurring.

4.  **TC 6: EXTEND: Extracode Bit**

This instruction sets the extracode bit which sets the high order, bit 16 of the opcode.  This is used to double the number of available instructions and is used for less frequently used instructions as it requires this extra instruction to execute the extracode instructions.

5.  **CCS K: Count, Compare & Skip**

This instruction is a four way branching instruction.  The following describes the four branching conditions.  The value assigned to K is called the Diminished Absolute Value (DABS) which replaces A with one less than the its previous value.  This allows for a looping count down construct.  

> c(A) ← DABS[(K)] where DABS(x) = |x| - 1 if |x| > 1 or +0 if |x| <= 1

> c(K) ← b(K), editing if K is 0020 - 0023

> if b(K) > +0 then no skip

> if b(K) = +0 then skip to L + 2

> if b(K) < -0 then skip to L + 3

> if b(K) = -0 then skip to L + 4

6.  **DAS K: Double Add to Storage**

This instruction adds the contents of K and K + 1 to the A and L registers.  If K or K + 1 is 0020 through 0023 then the shifts/rotates occur.

> c(K, K + 1) ← b(A, L) + b(K, K + 1)

7.  **LXCH K: Exchange L and K**

This instruction exchanges L with K.  The prime tick indicates overflow correction. 
 
> c(L) ← b'(K)

> c(K) ← b(L), editing if K is 0020 - 0023

8.  **INCR K: Increment** 

This instruction increments K.  

> c(K) ← b(K) + 1, editing if K is 0020 - 0023

9.  **ADS K: Add to Storage**

This instruction adds A to K and the results are both placed into A and K. 

> c(A) & c(K) ← b(K) + b(A), editing if K is 0020 - 0023

10.  **CA K: Clear and Add**

This instruction places the value of K into A.

> c(A) ← b(K)

> c(K) ← b(K), editing if K is 0020 – 0023

11.  **CS K: Clear and Subtract**

This instruction places the negated value of K into register A.

> c(A) ← -b(K)

> c(K) ← b(K), editing if K is 0020 - 0023

12.  **INDEX K: Index Next Instruction** 

This instruction modifies the next instruction by adding the operand to the next instruction.  

> c(K) ← b(K), editing if K is 0020 – 0023

> Use [b(K) + c(I + 1)] as next instruction 

13.  **INDEX 0017: Resume Interrupted Program**

This is a special instruction that resumes from an interrupted program.  c(0017) contains the next instruction.

> c(Z) = c(0015)

14.  **DXCH K: Double Exchange**

This instruction exchanges the contents of A and L with K and K + 1.

> c(A, L) ← b(K, K + 1)

> c(K, K + 1) ← b(A, L), editing if K or K + 1 is 0020 - 0023

15.  **TS K: Transfer to Storage**

This instruction transfers the contents of K to storage. 
 
> c(K) ← b(A), editing if K is 0020 - 0023

> if (A) has positive overflow, A ← +1, skip to L + 2

> if (A) has negative overflow, A ← -1, skip to L + 2

16.  **XCH K: Exchange**

This instruction exchanges the data in K with the data in register A.

> c(A) ← b(K)

> c(K) ← b(A), editing if K is 0020 - 0023

17.  **MASK K: Mask**

This instruction ORs the contents of K with the contents of A.

> c(A) ← b(A) || c(K)

18.  **READ KC: Read Channel KC**

This instruction reads the KC channel into register A.

> c(A) ← c(KC)

19.  **WRITE KC: Write Channel KC**

This instruction writes the contents of register A onto the KC channel.

> c(KC) ← c(A)

20.  **RAND KC: Read and Mask**

This instruction reads the KC channel and ANDs it with the contents of register A.

> c(A) ← b(A) & c(KC)

21.  **WAND KC: Write and Mask**

This instruction writes the contents of register A masked with the contents of KC channel into A and KC.

> c(KC) and c(A) ← b(A) & b(KC)

22.  **ROR KC: Read and Superimpose**

This instruction reads the KC channel and ORes it with the contents of register A.

> c(A) ← b(A) || c(KC)

23.  **WOR KC: Write and Superimpose**

This instruction writes the contents of register A ORed with the contents of KC channel into A and KC.

> c(KC) and c(A) ← b(A) || b(KC)

24.  **RXOR KC: Read and Invert**

This instruction reads the KC channel and XORes it with the contents of register A.

> c(A) ← b(A) xor c(KC)

25.  **DV K: Divide**

This instruction divides the contents of A by the contents of K.  The quotient is placed in A and the remainder is places in Q.

> c(A) ← b(A, L) / c(K)

> c(L) ← remainder

26.  **BZF K: Branch Zero to Fixed **
This instruction branches to instruction in K if  the contents of A is zero else it simply executes the next instruction.

> If c(A) = 0 then branch to K.

27.  **MSU K: Modular Subtract**

This instruction performs a 1's compliment subtraction of K from A.   A modular subtraction is the difference between two unsigned 2's compliment inputs.   

> c(A) ← b(A) 0 b(K) where 0 is a modular subtract

> c(K) ← b(K), editing if K is 0020 – 0023

28.  **QXCH K: Exchange Q and K**

This instruction exchanges the contents of the Q register and the contents of K.

> c(Q) ← b(K)

> c(K) ← b(Q), editing if K is 0020 – 0023

29.  **AUG K: Augment**

This instruction augments K which means the value is incremented if positive or decremented if negative.

> If b(K) >= +0, c(K) ← b(K) + 1, editing if K is 0020 – 0023

> If b(K) <= -0, c(K) ← b(K) - 1, editing if K is 0020 – 0023

30.  **DIM K: Diminish** 

This instruction diminishes K which means the value is decremented if positive or incremented if negative. 
 
> If b(K) > +0, c(K) ← b(K) - 1, editing if K is 0020 – 0023

> if b(K) = 0, c(K) ← b(K), editing if K is 0020 - 0023

> If b(K) < -0, c(K) ← b(K) +1, editing if K is 0020 – 0023

31.  **DCA K: Double Clear and Add**

This instruction moves K and K + 1 to A and L.

> c(A, L) ← b(K, K + 1)

> c(K) ← b(K), editing if K is 0020 – 0023

> c(K + 1) ← b(K + 1), editing if K is 0020 – 0023

32.  **DCS K: Double Clear and Subtract** 

This instruction moves the negated values of K and K + 1 to A and L.

> c(A, L) ← -b(K, K + 1)

> c(K) ← b(K), editing if K is 0020 – 0023

> c(K + 1) ← b(K + 1), editing if K is 0020 – 0023

33.  **INDEX K: Index Extracode**

This instruction is the same as the non-extracode version except the extracode switch is not reset. 

34.  **SU K: Subtract**

This instruction subtracts the contents of K from A.  If an overflow occurs, either +1 or -1 is placed into A depending on the type of overflow.

> c(A) ← b(A) – b(K)

> c(K) ← b(K), editing if K is 0020 – 0022

35.  **BZMF K: Branch Zero or Minus to Fixed**

This instruction branches to the instruction at K if register A is zero or negative, otherwise it continues with the next instruction.

> if c(A) <= +0, branch to instruction at K,

> else execute next instruction

36.  **MP K: Multiply**

This instruction multiplies the contents of  with the contents of K. The results are placed into the A and L registers.  

> c(A, L) ← b(A) * c(K)

37.  **PINC: Positive Increment**

This involuntary instruction is used to increment a counter by one.

> c(CTR) = b(CTR) + 1
