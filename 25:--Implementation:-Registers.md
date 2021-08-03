The registers are all described in their respective modules.  This is simply a list of all registers, their size in bits, their sub-system:module and purpose.

Register | Size | SubSys:Module | Purpose
-------|---------|--------|--------
A | 16 | PROC:CRG | The Accumulator general purpose register.
L | 16 | PROC:CRG | A general purpose register sometimes paired with A.
Q | 16 | PROC:CRG | The return address from a subroutine.
Z | 16 | PROC:CRG | The Program Counter that holds the next instruction's address.
X | 16 | PROC:ALU | The X register along with the Y register feeds the adder.
Y | 16 | PROC:ALU | The Y register along with the X register feeds the adder.
U | 16 | PROC:ALU | Hold the output of the adder (not a physical register).
CI | 1 | PROC:ALU | Used to set the adder carry bit.
B | 16 | PROC:ALU | Holds the next instruction and as input to the ALU.
C | 16 | PROC:ALU | The 1's compliment of the B register (not a physical register).
