The Sequence Generator (SEQ) module keeps track of the current instruction being executed in the SQ register and extend bit along with whether a branch is being performed and the staging control.  If more than one memory cycle is required, the stage counter is incremented.  The memory cycle is defined in the memory section.  The stage register was increased to three bits in Block II to accommodate the new divide instruction.  The branch register is two bits.  There are various control pulses that drive the sequence generator. 
 
Given an opcode of three bits, only 8 instructions are possible.  This is too limiting, even for the Block I version.  The number of instructions is increased by using two methods; extension and partial codes.  Extension is where the EXT or extend instruction precedes the instruction to extend.  This is used for the less frequently used instructions because it requires an additional MCT.  Extension is used to double the number of instructions.  The extend bit is bit 16 of the SQ register which replaces the parity bit once the instruction has been read from memory.  This trick was used to get to the required 11 Block I instruction set. 

Block II introduced the concept of partial codes which consist of instructions that encroach on the opcode or address field by two bits.  Less than 12 bits are required to define erasable memory and channel addresses, therefore the instructions that do not operate on fixed memory addresses can be combined, each being assigned a quarter code.  

The following table shows a simplified view of the commands.  The opcode is the opcode field (0 - 7).  The quarter code field designated QC extends the opcode field.  The highest order 2 bits of the address (operand) is the QC field.  The Extracodes are instructions that are preceded by an EXTEND instruction which sets the extend bit (bit 16).  If the extend bit is set and the opcode is zero then this is a channel instruction.  The channel instruction is determined by the highest order 3 bits of the address field (operand) designated as PC.  
OpCode


0
1
2
3
4
5
6
7
Basic
Instructions

QC=0
TC
CCS
DAS
CA
CS
INDEX
AD
MASK


QC=1

TCF
LXCH


DXCH




QC=2


INCR


TS




QC=3


ADS


XCH


Extracodes

QC=0
PC=0
READ
DV
MSU
DCA
DCS
INDEX
SU
MP


PC=1
WRITE









QC=1
PC=2
RAND
BZF
QXCH



BZMF



PC=3
WAND









QC=2
PC=4
ROR

AUG







PC=5
WOR









QC=3
PC=6
RXOR

DIM







PC=7
EDRUPT








Another way to look at this is how the three types of instructions overlap in the following diagram.  Regular or general instructions are determined by the contents of bits 16 - 13 of SQ with bits 12-10 being irrelevant.  Regular instructions with quarter codes or erasable memory instructions are defined by bits 16 - 11 with bit 10 being irrelevant.  The channel opcodes use bits 16 - 10 of the SQ register.  For the channel instructions, the extend bit is always set.  There are a total of eight channel instructions.  
   
16 15 14 13 12 11 10  9  8  7  6  5  4  3  2  1 
   opcode               operand(address) 
|----------|-----------------------------------| Regular
|----------------|-----------------------------| Erasable 
|--------------------|-------------------------| Channel 

The current instruction is kept in the SQ register.  The following table lists each basic instruction, its opcode, SQ register value, usage and description.  'x' means the bit is ignored during instruction decoding.  Note that bit 16 of SQ is the extend bit which replaces the memory parity bit.  The “All” memory designator means that all memory can be addressed using this command.  The “Erasable” memory designator means that only erasable memory can be addressed using this command.  The “Fixed” memory designator means that only fixed memory is addressed using this command.  The “Channel” memory designator uses a special channel number instead of an address.  Bit 10 is only used for the channel command.  Bits 13-15 are the opcode.  Bits 11-12 are the quarter codes.

Code	        SQ Reg		Memory	        Description
	   16 15 14 13 12 11 10
TC         0  0  0  0  x  x  x	All		Transfer Control w/ Return Address 
CCS	   0  0  0  1  0  0  x	Erasable 	Count, Compare and Skip
TCF	   0  0  0  1  [1-3] x	Fixed 	        Transfer Control to Fixed F
DAS	   0  0  1  0  0  0  x	Erasable 	Double Add A & L to Storage E,E+1
LXCH	   0  0  1  0  0  1  x	Erasable 	Exchange L with Storage E
INCR	   0  0  1  0  1  0  x	Erasable 	Add 1 to Storage E
ADS	   0  0  1  0  1  1  x	Erasable  	Add A to Storage E
CA	   0  0  1  1  x  x  x	All		Clear & Add K to A
CS	   0  1  0  0  x  x  x 	All		Clear & Subtract K to A
NDX	   0  1  0  1  0  0  x	Erasable 	Index Next Basic Instruction
DXCH	   0  1  0  1  0  1  x	Erasable 	Double Exchange A & L with Storage E,E+1
TS	   0  1  0  1  1  0  x	Erasable 	Transfer to Storage E
XCH	   0  1  0  1  1  1  x	Erasable 	Exchange A with Storage E
AD	   0  1  1  0  x  x  x	All		Add K to A
MSK	   0  1  1  1  x  x  x	All		Bitwise AND of A with K
DV	   1  0  0  1  0  0  x	Erasable 	Divide A & L by Storage E to A
BZF	   1  0  0  1  [1-3] x	Fixed 	        Branch on Zero to Fixed 
MSU	   1  0  1  0  0  0  x	Erasable	Modular Subtract from A
QXCH	   1  0  1  0  0  1  x	Erasable 	Exchange Q with Storage E
AUG	   1  0  1  0  1  0  x 	Erasable 	Increase Abs Value of Storage E by 1
DIM	   1  0  1  0  1  1  x	Erasable	Decrease Abs Value of Storage E by 1
DCA	   1  0  1  1  x  x  x	All		Double Clear & Add K,K+1 to A & L
DCS  	   1  1  0  0  x  x  x 	All		Double Clear & Subtract K,K+1 from A & L
NDXX	   1  1  0  1  x  x  x 	All		Index Next Extra-Code Instruction 
SU	   1  1  1  0  0  0  x	Erasable 	Subtract E from A
BZMF	   1  1  1  0  [1-3] x	Fixed 	        Branch on Zero or Minus to Fixed 
MP	   1  1  1  1  x  x  x	All		Multiply K by A, store into A & L
Channel Instructions:
READ	   1  0  0  0  0  0  0	Channel	        Read from Channel to A
WRITE	   1  0  0  0  0  0  1	Channel  	Write A to Channel 
RAND	   1  0  0  0  0  1  0	Channel	        Read Channel to A (ANDed with A)
WAND	   1  0  0  0  0  1  1	Channel	        Write to Channel (ANDed with A)
ROR	   1  0  0  0  1  0  0	Channel	        Read Channel (ORed with A)
WOR	   1  0  0  0  1  0  1	Channel 	Write to Channel (ORed with A)
RXOR	   1  0  0  0  1  1  0	Channel 	Read Channel (XORed with A)
EDRUPT     1  0  0  0  1  1  1	Channel 	Force Interrupt (not implemented)
Special Instructions:
RUPT	   1  0  0  0  1  1  1 	n/a		Interrupt Processing
EXTEND     0  0  0  0  1  1  0  n/a		Extend instruction (K = 06)
INHINT     0  0  0  0  1  0  0  n/a		Inhibit interrupts (K = 04)
RELINT     0  0  0  0  0  1  1  n/a		Release inhibit interrupts (K = 03)
RSM	   0  1  0  1  0  0  x	n/a		Resume (K = 0017)
GOJ	   0  0  0  0  x  x  x	n/a		Take next instruction from storage 04000
TCSAJ	   0  0  0  0  0  0  0	n/a		Transfer Control to Specified Addr K

Instructions are combined with the state register to define instruction sub-sequences.  These are what actually run within the computer.  Some instructions such as TC have only a single instruction sub-sequence whereas others have two or more sub-sequences.  There are 66 total instruction sub-sequences, however I have only implemented 52 of them.  A single sub-sequence is executed during one timing pulse cycle.  The STD2 sub-sequence is used by many instruction sequences as the completion sub-sequence that performs common completion tasks such as loading the next instruction.  The instruction sub-sequences and their values are as follows:

 0 = unused
 1 = STD2
 2 = TC0
 3 = CCS0
 4 = TCF0
 5 = BZF0
 6 = BZMF0
 7 = CA0
 8 = CS0
 9 = DCA0
10 = DCA1
11 = DCS0
12 = DCS1
13 = TS0
14 = XCH0
15 = LXCH0
16 = QXCH0
17 = DXCH0
18 = DXCH1
19 = NDX0
20 = NDX1
21 = NDXX0
22 = NDXX1
23 = AD0
24 = SU0
25 = MP0
26 = MP1
27 = MP3
28 = DV0
29 = DV1
30 = DV3
31 = DV7
32 = DV6
33 = DV4
34 = ADS0
35 = DAS0
36 = DAS1
37 = INCR0
38 = AUG0
39 = DIM0
40 = MSU0
41 = MSK0
42 = READ0
43 = WRITE0
44 = RAND0
45 = WAND0
46 = ROR0
47 = WOR0
48 = RXOR0
49 = RSM3 (Resume)
50 = RUPT0
51 = RUPT1
52 = GOJ1 (causes restart)
53 = PINC (Triggered by oscillators, periodic time interrupt)
54 = MINC (not implemented)
55 = DINC (not implemented)
56 = PCDU (not implemented)
57 = MCDU (not implemented)
58 = SHINC (not implemented)
59 = SHANC (not implemented)
60 = TCSAJ3 (not implemented)
61 = FETCH0 (not implemented)
62 = FETCH1 (not implemented)
63 = STORE0 (not implemented)
64 = STORE1 (not implemented)
65 = INOTRD (not implemented)
66 = INOTLD (not implemented)

The numbers at the end of sub-sequences are the stage values.  Notice that STD2 is the only sub-sequence that can occur with a stage value of 2.  This is because most of the sub-sequences are followed by the STD2 sub-sequence.  This sub-sequence reads the next instruction and sets up to execute that instruction.  Other instructions require two or more sub-sequences.  The stage register's value is modified using various control pulses.  The ST1 control pulse sets the stage register to a value of 1.  This is used in the case of instructions such as the INDEX instruction.  The NDX0 sub-sequence asserts the ST1 control pulse to set the stage register to 1.  This causes the NDX1 sub-sequence to execute next.  The NDX2 sub-sequence asserts the ST2 control pulse to set the stage register to 2.  This causes the STD2 sub-sequence to execute next.  The STD2 sub-sequence always sets the stage register to 0.  

Notice that the multiply instruction requires three sub-instructions named MP0, MP1 and MP3.  The stage value of 2 was specifically skipped because this can only be used by STD2.  

The Block I architecture only has a two bit stage register.  Block II changed things up a bit due to the divide instruction.  The divide instruction is very strange and unlike anything in Block I.  The sequencing involves rotating and inverting the carry bit.  The stage counter sequence is as follows:

Seq	Stage Bits
DV0	000
DV1	001 
DV3	011
DV7	111
DV6	110
DV4	100

The sub-sequences as they relate to the timing pulses gets even stranger.  They overlap in two chunks; TP1-TP3 followed by TP4-TP12 of the next instruction.  The following table describes what gets executed.  Notice that there is no DV0 TP4-11 or DV4 TP1-3 defined.  This means that six sub-sequences are packed into five MCTs.  The developers did everything possible to reduce execution time and simplify hardware.  

TP1-3	TP4-11
DV0	DV1
DV1	DV3 
DV3	DV7
DV7	DV6
DV6	DV4
