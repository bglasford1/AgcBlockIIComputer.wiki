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
GP | MEM-EFM | MEM-PAR  | Generate Parity | n/a | Low
GTR7 | MEM-ADR-CTL | CTL-CPM-B | Address is > 07 | n/a | High
GTR1777 | MEM-ADR-CTL | CTL-CPM-B, MEM-EFM | Address is > 01777 | n/a | High
INDC | CTL-CPM-B | IO-DSP | Write to channel 11 | n/a | High
INHINT | CTL-CPM-B | MEM-INT | Execute INHINT command | n/a | Low
INTR | CTL-CPM-C | CTL-SEQ | Perform Interrupt (RUPT) | n/a | Low
IRQ | MEM-INT | CTL-CPM-C | Interrupt requested | n/a | Low
ISBP | MEM-ADR-CTL | CTL-TPG | The address = memory switches | n/a | High
ISRUPT | MEM-INT | CTL-TPG  | Is an interrupt pending? | n/a | High
KB_STR | IO-KBD | MEM-INT | Key Strobe, data is latched | n/a | Pulse
KBD1 | CTL-CPM-B | IO-KBD | Read Channel 15 | n/a | High
KRPT | CTL-CPM-A | MEM-INT | Reset the current RUPT priority (cell). | 8 | Low
L15 | PROC-CRG-LREG | PROC-ALU | L register bit 15 value | n/a | Bit
L16 | CTL-CPM-A | PROC-CRG-LREG  | Set bit 16 of L to one. | 9 | Low
L2GD | CTL-CPM-A | MEM-MBF, PROC-CRG-LREG | Copy L1-14,16 directly (not through WL) into G2-15,16. Also set G1 bit if MCRO pulse is set. | 10 | Low
MANDATA | MEM-ADR-MDE | MEM-EFM, MEM-MBF-GMB | 0 = AGC (normal ops), 1 = Manual Data | n/a | Low
MONEX | CTL-CPM-A | PROC-ALU  | Set bits 2-16 of X to ones, clear bit 1. | 11 | Low
MOUT | Only used by DINC, not implemented. | N/A | Causes generation of one minus drive pulse. | n/a | Low
NEACOF | CTL-CPM-A | PROC-ALU  | Permit end around carry after end of MP3. | 12 | Low
NEACON | CTL-CPM-A | PROC-ALU  | Inhibit end around carry until NEACOF. | 13 | Low
NISQ | CTL-CPM-A, CTL-CPM-C | CTL-SEQ | Set SNI bit. Next instruction to be loaded into SQ register.  Permits increments and interrupts. | 14 | Low
PARALM | MEM-PAR | IO-DSP-IND | Parity Alarm | n/a | High
PIFL | CTL-CPM-A | PROC-ALU  | Prevents writing into bit 1 of Y reg on a WYD pulse if bit 15 of L reg contains a 1.  Used  for DV instruction. | 15 | Low
PINC | CTL-CPM-C | CTL-SEQ  | Execute PINC command  | n/a | High
PONEX | CTL-CPM-A | PROC-ALU  | Clear X register and set bit 1 of X to 1. | 16 | Low
PSTGZ | CTL-SEQ-SEQA | CTL-CPM-C | PreStage is zero. | n/a | Low
PTWOX | CTL-CPM-A | PROC-ALU | Clear X register and set bit 2 of X to 1. | 17 | Low
R15 | CTL-CPM-A | PROC-ALU  | Octal 015 to WL's | 18 | Low
R1C | CTL-CPM-A | PROC-ALU | 1’s compliment of octal 1 to write bus (WL's) | 19 | Low
R6 | CTL-CPM-A | PROC-ALU | Octal 6 to WL's | 20 | Low
RA | CTL-CPM-A | PROC-CRG-AREG | Read A1-16 to WL1-16. | 21 | Low
