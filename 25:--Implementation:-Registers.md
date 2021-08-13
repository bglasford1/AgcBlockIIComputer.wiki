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
S | 12 | MEM:ADR | Holds the address of a memory location.
TempS | 12 | MEM:ADR | Holds a future S value for use later in the memory cycle.
BANK | 9 | MEM:ADR | Holds both the erasable and fixed memory bank addresses.
CHN7 | 1 | MEM:ADR | Used to pass the super-bank bit via the channel bus.
G | 16 | MEM:MBF | Holds data going to/from memory.
INH | 1 | MEM:INT | Indicates interrupts are disabled.
RUPT3 | 1 | MEM:INT | Indicates a Time3 interrupt is pending.
RUPT4 | 1 | MEM:INT | Indicates a Time4 interrupt is pending.
RUPT5 | 1 | MEM:INT | Indicates a keyboard interrupt is pending.
+CTR | 4 | MEM:CTR | Indicates which of the four counter increments is pending.
TIME1 | 1 | MEM:CTR | Indicated that the TIME1 momentary switch was pressed.
TIME2 | 1 | MEM:CTR | Indicated that the TIME1 momentary switch was pressed.
TIME3 | 1 | MEM:CTR | Indicated that the TIME1 momentary switch was pressed.
TIME4 | 1 | MEM:CTR | Indicated that the TIME1 momentary switch was pressed.
PALM | 1 | MEM:PAR | Used to indicate a parity alarm.
TPG | 4 | CTL:TPG | Stores the current TPG state.
STG | 3 | CTL:SEQ | Holds the current stage value.
PSTG | 3 | CTL:SEQ | Holds the pre-stage value.
BR1 | 1 | CTL:SEQ | Holds the branch one bit value.
BR2 | 1 | CTL:SEQ | Holds the branch two bit value.
SEQ | 6 | CTL:SEQ | Holds the sub-sequence value.
SNI | 1 | CTL:SEQ | Indicates a new instruction is to be loaded.
KBD | 5 | DSKY:KBD | Holds the keyboard code for the last key pressed.
CHN32 | 1 | DSKY:KBD | Holds the Proceed Key pressed value.
CHN15 | 5 | DSKY:KBD | Used to pass the keyboard code via the channel bus. 
CHN10 | 15 | DSKY:DSP | Used to pass a display update via the channel bus.
CHN11 | 7 | DSKY:DSP | Used to pass an indicator update via the channel bus.
