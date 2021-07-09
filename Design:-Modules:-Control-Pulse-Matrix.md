The **Control Pulse Matrix (CPM)** module defines the control pulses that are to be asserted for each sub-instruction's timing pulse given the staging and branching states.  The original control pulse matrix was created using a diode matrix.  In other words, this is a fixed read only matrix.  This implementation stores the matrix in a series of EPROMs. 

An address needs to be generated to determine what control pulses to assert.  I was unable to determine how the original CPM was structured so I created my own structure.  The address is a 16 bit quantity that is broken up into sub-fields.  Note that the CTR sequence has been taken out and dealt with independently.  The following diagram shows the structure of the address used to define and retrieve the control pulses from the EPROMs.  

Bits: 16 15 14 13 12 11 10  9  8  7  6  5  4  3  2  1
Ext
Opcode 
 Stage
TPG 
Branch
Instruction Sub-sequence
Control Pulses


Branch state: Defines branching subsequences.
			bit 1 = BR2
			bit 2 = BR1

Timing Pulse Generator(TPG) state: Defines the TPG stage (see TPG. module above)

Stage state: Defines the stage (instruction sub-sequence, see SEQ. module above)

Opcode: Defines the opcode of the instruction. (from the SQ register bits 10-16, see Seq. module above)  This includes the quarter code and the channel bit.

Instruction Sub-sequence: Defines the instruction sub-sequence to run (see Seq. module above)

Control Pulses: Defines a specific set of control pulses for a given timing pulse.

The counter sub-sequences determine if counters need to be modified.  Only the PINC sub-sequence is implemented.  The PINC sub-sequence is internally generated and is not an instruction that can be externally used in the assembly code.  The concept is called cycle stealing.  The PINC is accessed within the control pulse matrix by setting the instruction sub-sequence to all ones. 

The control pulses are defined in the Control Pulse section below.  Table 32-5 in the AGC Information Series Issue 32, Block II Machine Instructions document defines each control pulse.  Table 32-4 in the same document defines the control pulse matrix for each subsequence by timing pulse, by branch.  There are 72 control pulses defined by this matrix.  

The control pulse matrix is divided into three sections.  Section A implements the logic described above.  
Section B implements reading and writing of the registers in the lowest address locations; 0 - 27 octal.  Reading and writing of the registers in address 0 - 15 use the RSC and WSC control pulses.  These control pulses are translated into individual control pulses based on the address.  The following is a table of these registers and their octal addresses.  Note that the first seven are considered the “Central Registers” and the next seven are considered the “Special Registers.

00 = A register

01 = L register

02 = Q register

03 = EB register

04 = FB register

05 = Z register

06 = BB register

07 = all zeros

10 = ARUPT (A register)

11 = LRUPT (L register)

12 = QRUPT (Q register)

13 = spare

14 = spare

15 = ZRUPT (Z register)

16 = BBRUPT 

17 = BRUPT  (next instruction)

Addresses 20 - 23 are special shift and rotate locations. Writing to these addresses causes the system to shift or rotate the data right or left.  This shifting is implemented in the MBF module.  They are as follows:

20 = CYR (rotate right)  	Results: 01 15 14 13 12 11 10 09 08 07 06 05 04 03 02

21 = SR (shift right)		Results: 15 15 14 13 12 11 10 09 08 07 06 05 04 03 02

22 = CYL (rotate left)		Results: 14 13 12 11 10 09 08 07 06 05 04 03 02 01 15

23 = EDOP (shift 7 to right)	Results: xx xx xx xx xx xx xx xx 14 13 12 11 10 09 08

The remaining addresses are contained in RAM and have special purposes.  

Section C implements the control pulses to drive the memory cycle.  The memory cycle occurs once every 12 timing pulses and always occurs no matter what instruction is being executed.  The basic memory cycle is key to memory access.  During a single memory cycle, data is read from memory and then new data is written to memory.  

The actions per timing pulse are as follows:

TP1: Load the address into the S register.

TP4: Read from erasable memory (RAM) if address < 03777.  Place data into G reg.

TP6: Read from fixed memory (ROM) if address > 03777.  Place data into G reg.

TP7 - TP9: Data read is available in G register.  If data needs to be written to RAM, place date into G register.

TP10: Write G register to RAM memory.

TP12: Always used to get next instruction.  
