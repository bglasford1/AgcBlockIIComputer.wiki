The design is derived from various documents that can be found on-line at https://www.ibiblio.org/apollo/Documents/.  The following is a list of some of the more important documents.  R-393 is a good overview description of the Block I design.  R-700 is a good overview description of the Block II design.  The core document of how each instruction works from a hardware perspective is the Block II Machine Instructions manual.  Without this document, this effort would probably not have been possible. 

R-393.pdf → Logical Description for the Apollo Guidance Computer (AGC4)

E-2052.pdf → AGC4 Basic Training Manual 

1689.pdf  → AGC4 Memo #9 – Block II Instructions 

R-700.pdf → Computer Subsystem 

AGC Information Series, ISSUE 32 Block II Machine Instructions

The basic computer runs machine code instructions that are assembled with an assembler called the YUL.  These instructions are 16-bit words that are brought into the computer and converted into one or more sub-sequences.  Each sub-sequence runs within a single Memory Cycle Time (MCT).  Each MCT consists of twelve timing pulses.  Each timing pulse asserts zero or more control pulses.  A control pulse directs the hardware to perform a single function.  For example an RA control pulse which stands for Read register A will place the contents of the A register onto the write (data) bus.  A timing pulse may consist of the RA and WB control pulses which would place the contents of the A register onto the write bus and then place the bus contents into register B.  The Timing Pulse Generator is a state machine that cycles through the timing pulses.  During each timing pulse, the Control Pulse Matrix asserts zero to five control pulses read from the matrix plus any additional control pulses required by the computer to perform other functions such as memory functions.  

The design of the updated Block II version of the AGC is based on the original Block I design.  The modules described below came from the Block I design described in R-393.  Once the Block I design was understood, the Block II differences described in R-700 were added.  The main differences are in how memory is managed, the concept of channels, the instruction set expansion and other minor capabilities that were added and/or removed.   

This is a list of the main modifications from Block I to Block II.
1) The LP register was moved to just after the A register and renamed to the L register.  This was to accommodate double precision operations. 
2) More fixed memory was added and expanded using the super-bank bit, from 24,576 words to 36,864 words.
3) Erasable memory was doubled from 1,024 words to 2,048 words.
4) The Bank register was broken out into the EB, FB and BB registers to increase the amount of memory that can be addressed.
5) The SL editing register was removed and replaced by the EDOP (Edit Opcode) register which shifts data right seven bits. 
6) The DSKY was modified slightly to include a STBY/PRO key.  
7) Interrupt options were increased from 5 to 10.
8) Counters were increased from 20 to 29.
9) Interface channels were increased from 143 to 227.  The channels have their own address space  instead of being part of the erasable memory address space. 
10) Control Pulses were modified.
11) The multiply and divide instructions were modified to reduce execution time.
12) The parity generation and test are now automatic as they always need to occur.
13) The read bus was removed.
14) There are significantly more instructions and many more sub-sequences. 

**Buses:**
In Block I there was a read bus and a write bus.  This was a strange concept that did not survive in Block II.  The newer documentation refers to the single data bus as the write bus.  There are also added buses that move data directly from the A to X register and between the L and G registers.  These two buses facilitate the time reduction of the multiply and divide commands. 

**Data Format:** A computer word is 16 bits in length.  The math is primarily 1's compliment arithmetic.  The instruction word consists of a 3 bit opcode, 12 bit operand and 1 parity bit.  The parity bit exists because every word in memory has a single parity bit.  The data word in memory is similar in that it consists of 14 bits of data, a sign bit and a parity bit.  
When data is moved from memory into a central register, the parity is automatically checked and then replaced by a sign bit, so a central register word consists of the same 14 bits of data and two sign bits.    The sign bits decode as follows.  
Bit16	Bit15	Meaning
  0     0       Positive
  1     1       Negative
  0     1       + Overflow 
  1     0       - Overflow 
Block II introduced the concept of double precision numbers.  This is why the L register was moved next to the A register so the two registers together can make up a double precision number.  With A being the more significant number and L being the lower, the format for a double precision fraction is +/- A * +/- 2 ** B where the sign of A is the overall sign of the number and the sign of B is the sign of the exponent.
  
**Modules:** In the original R-393 document, Chapter 2 describes blocks of functionality diagramed in Figure 2-1.  I have choose to refer to these blocks as modules.  There are 17 modules described below; 15 from the original documentation and an additional module used to monitor and debug the hardware.  I added a pseudo module to describe the Channels.  In implementation, there is no Channel module as this functionality is parsed out into other modules. The modules are as follows:

1) Clock
2) Scalar
3) Central Registers
4) Arithmetic Logic Unit
5) Sequence Generator
6) Timing Pulse Generator
7) Control Pulse Matrix
8) Interrupts
9) Counters
10) Memory Address
11) Memory Buffer
12) Erasable/Fixed Memory
13) Parity Generator
14) Keyboard
15) Display
16) Channels
17) Monitor


