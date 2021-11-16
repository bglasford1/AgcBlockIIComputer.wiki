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

The following buses can be found on the various circuit diagrams.  Each bus has a unique acronym designator.  In general, the bus in front of a register has a suffix of 'MUX' for multiplexor and the bus behind a register has a suffix of 'M' for monitor. 

Name | Acronym | Module(-Subsystem) | Purpose
-----|-----|-----|-----
Control Bus | C | All | Routes the control signals
Write Bus | W | All | Routes data between registers
Channel Bus | CH | DSKY, PROC  | Routes the channel data.
Memory Bus | M | MEM, PROC | Routes data to/from memory
L to G Bus | LG | PROC, MEM  | Routes data directly between  the L & G registers.
A to X Bus | AX | PROC  | Routes data directly between the A & X registers.
TPG Bus | TPG | CTL   | Routes TPG encoded value.
TPG Decode Bus | TD | CTL-TPG | Contains the decoded TPG values. 
Internal TPG Bus | ITPG | CTL-TPG  | Routes TPG internal control signals.
EPROM Address Bus | ADR | CTL-CPM-A | Routes EPROM address to EPROM chips.
Address Bus | AD | CTL  | Routes the address of the current command.
Sub-Sequence Bus | SS | CTL-CPM-A  | The numeric subsequence number.
Internal Address Bus | IAB | MEM-ADR-ATS | Routes data to address decoder.
S Monitor Bus | SM | MEM-ADR  | Routes data from the S register.
E-Bank Monitor Bus | EBM | MEM-ADR  | Routes data from E-Bank register.
F-Bank Monitor Bus | FBM | MEM-ADR  | Routes data from F-Bank register.
Memory Switch Bus | MS | MEM-ADR  | Routes the switch states.
Manual Address Bus | MA | MEM-ADR  | Routes the manually entered memory address.
SQ Multiplexor Bus | SQMUX | MEM-ADR  | Routes data to the SQ register.
Address Bus | A | MEM | Routes the memory address.
Memory Address Bus | MEMA | MEM  | Routes a converted address to the RAM/ROM.
RAM/ROM Address | MEMA | MEM-ADR, MEM-EFM | Routes the ROM/RAM address.
G Monitor Bus | GM | MEM-MBF  | Routes data from the G register.
G Multiplexer Bus | GMUX | MEM-MBF  | Routes data to the G register. 
Internal Write Bus | IW | MEM-MBF, PROC | Routes write bus data within the MEM-MBF & PROXC modules.
P Monitor Bus | PM | MEM-PAR | Routes data from the P register.
Plus In Sync Bus | PIS | MEM-CTR | Routes the counter ???
Selected Counter Bus | SC | MEM-CTR  | Routes the selected counter number.
Decoded Counter Bus | RP | MEM-CTR  | Routes the decoded counter value.
RUPT Latch Bus | RL | MEM-INT | Routes the interrupt number.
Selected RUPT Bus | SR | MEM-INT | Routes data from the RpCell register.
X Multiplexor Bus | XMUX | PROC-ALU-X | Routes data to the X register.
X Monitor Bus | XM | PROC-ALU  | Routes data from the X register.
Y Multiplexor Bus | YMUX | PROC-ALU-Y | Routes data to the Y register.
Y Monitor Bus | YM | PROC-ALU  | Routes data from the Y register.
U Monitor Bus | UM | PROC-ALU  | Routes data from the U register.
B Monitor Bus | BM | PROC-ALU  | Routes data from the B register.
A Multiplexor Bus | AMUX | PROC-CRG-AREG  | Routes data to the A register.
A Monitor Bus | AM | PROC-CRG-AREG | Routes data from the A register.
L Multiplexer Bus | LMUX | PROC-CRG-LREG  | Routes data to the L register.
L Monitor Bus | LM | PROC-CRG-LREG | Routes data from the L register.
Q Multiplexer Bus | QMUX | PROC-CRG-QREG  | Routes data to the Q register.
Q Monitor Bus | QM | PROC-CRG-QREG | Routes data from the Q register.
Z Monitor Bus | ZM | PROC-CRG-ZREG | Routes data from the Z register.
Keyboard Monitor Bus | KM | DSKY-KBD | Routes keyboard key presses.
Keyboard Mux. Bus | KMUX | DSKY-KBD | Routes the encoded keyboard keypress code.
Output Write Bus | OW | DSKY-DSP  | Routes data from the Channel 10 register.
Out Internal Write Bus | OIW | DSKY-OUT | Routes data to the Channel 10 register. 
Indicator Bus | IND  | DSKY-DSP  | Routes data from the Channel 11 register.
Binary Coded Decimal Bus | BCD | DSKY-DSP | Routes converted BCD data.
Digital Enable Bus | DE | DSKY-DSP  | Routes digit enable signals.
Relay Word Bus | RWD | DSKY-DSP | Routes the relay word control lines.
Output A Bus | OUTA | DSKY-DSP | Routes data from first of two selected display registers.
Output B Bus | OUTB | DSKY-DSP | Routes data from second of two selected display registers.
Bank A High Bus | BAH | DSKY-DSP | Routes bank A high signals to selected LED.
Bank A Low Bus | BAL | DSKY-DSP | Routes bank A low signals to selected LED.
Bank B High Bus | BBH | DSKY-DSP | Routes bank B high signals to selected LED.
Bank B Low Bus | BBL | DSKY-DSP | Routes bank B low signals to selected LED.
Sign Bus | SGN | DSKY-DSP | Routes sign values to appropriate LEDs.
Digit Driver A Bus | DDA | DSKY-DSP | Routes digit driver A signals to enabled LED.
Digit Driver B Bus | DDB | DSKY-DSP | Routes digit driver B signals to enabled LED.
