The control pulses are the heart of the system.  Each instruction has a sequence of control lines that are activated to cause data to flow through the system.  Some of the control pulses have a control number in the control number column.  These numbers came from the R-700 documentation.  Through testing it was discovered there are a few minor errors in the matrix.  I found another version that had the correct control pulses.  These errors were in the multiply and divide instructions.  

The following table lists each control pulse, where it originates and terminates on the hardware diagrams and what function is performed.  The hardware diagram names are sub-system followed by module followed by sub-module.  The hardware diagram names are color coded based on the sub-system.  The MEM sub-system is yellow, the I/O sub-system is green, the PROC sub-system is blue and the CTL sub-system is orange.  The Active State column can have a value of Low or High meaning the control pulse is active low or high, or values of Pulse meaning it is a pulse such as a clock pulse or a value of Bit meaning the value represents a bit value.  Most of the control pulses are active low because many of the TTL chip inputs that are controlled are active low.  That and many more of the TTL chips are active low logic.  The few control pulses that are active high were chosen to be because that resulted in fewer chips required.  

Control Line | Origin | Destination | Purpose | Cntl # | Active State 
-------------|--------|-------------|---------|--------|-------------
A2X | CTL-CPM-A | PROC-CRG-AREG, PROC-ALU | Copy A1-16 into X1-16 by private line (i.e. not through WL). | 1 | Low
B15X | CTL-CPM-A | PROC-ALU  | Set bit 15 of X to 1 | 2 | Low
BR1 | CTL-SEQ | CTL-CPM-A | BR1 state  | n/a | High
BR2 | CTL-SEQ | CTL-CPM-A | BR2 state  | n/a | High
CI | CTL-CPM-A  | PROC-ALU  | Set carry in bit into CI register. | Adds 1 to adder value. | 3 | Low
CLXC | CTL-CPM-A | PROC-ALU  | Clear X register if BR1=0. Used in Divide. | 4 | Low
DCDSUB | CTL-CPM-C | CTL-SEQ | Decode Sub-sequence  | n/a | High
DVST | CTL-CPM-A | CTL-SEQ | Cause Divide staging by complimenting the next higher bit position.  Sequence: 0, 1, 3, 7, 6, 4.    | 5 | Low
CI | CTL-CPM-A | PROC-ALU | Set the carry bit | n/a | High
CLISQ | CTL-CPM-C | CTL-SEQ | Clear the SNI bit | n/a | High
CLK1 | CTL-CLK | All | 1 MHz Clock  | n/a | Pulse
CLK2 | CTL-CLK | All | 1 MHz Clock | n/a | Pulse
CLRP | CTL-CPM-C | MEM-INT | Clear RpCell register | n/a | Low
DISP | CTL-CPM-B | IO-DSP  | Write to Channel 10  | n/a | High
DOTP1 | CTL-SEQ | CTL-CPM-C | Do TP1 commands | n/a | High
DOTP4 | CTL-SEQ | CTL-CPM-C | Do TP4 commands | n/a | High
DOTP6 | CTL-SEQ | CTL-CPM-C | Do TP6 commands | n/a | High
DOTP7 | CTL-SEQ | CTL-CPM-C | Do TP7 commands | n/a | High
DOTP10 | CTL-SEQ | CTL-CPM-C | Do TP10 commands | n/a | High
DOTP12 | CTL-SEQ | CTL-CPM-C | Do TP12 commands | n/a | High
DVST | CTL-CPM-A | CTL-SEQ | Divide goto next Stage | n/a | High
EQU3 | MEM-MBF | CTL-CPM-B | Instruction address = 3 | n/a | High
EQU4 | MEM-MBF | CTL-CPM-B | Instruction address = 4 | n/a | High
EQU6 | MEM-MBF | CTL-CPM-B | Instruction address = 6 | n/a | High
EQU17 | MEM-ADR | CTL-SEQ | Inst. address = 17 | n/a | High
EXAMNXT | MEM-ADR_S | MEM-ADR-MDE | Examine next key pressed | n/a | Low
EXT | CTL-CPM-A, CTL-CPM-B | CTL-SEQ-SEQB | Set the extend bit. | 6 | Low
EXTEND | CTL-SEQ-SEQB | CTL-CPM-C, CTL-CPM-A, CTL-SEQ | The state of the EXT bit. | n/a | Bit
F10X | CTL-SCL | MEM-CTR-CTL | 100 Hz timeout | n/a | Low
F13X | CTL-SCL | CTL-TPG | 12.5 Hz timeout | n/a | Low
F17X | CTL-SCL | CTL-TPG | 0.78125 Hz timeout | n/a | Low
FCLK | CTL-MON | MEM-ADR-MDE | Clock Mode | n/a | Low
GENRST | CTL-MON | All | General Reset | n/a | Low
G1 | MEM-MBF | PROC-CRG-AREG | G reg bit 1 value | n/a | Bit
G16 | MEM-MBF | PROC-CRG-AREG | G reg bit 16 value | n/a | Bit
G2LS | CTL-CPM-A | PROC-CRG-LREG, MEM-MBF-GMB | Copy G16,15-4,1 into L16,12-1 and X15 | 7 | Low
GETBP | CTL-TPG | MEM-ADR-ATS, MEM-ADR-CTL | Get Breakpoint Address  | n/a | High
GMZ | MEM-MBF-GMB | CTL-SEQ-SEQA | G reg. is all zeros | n/a | High
