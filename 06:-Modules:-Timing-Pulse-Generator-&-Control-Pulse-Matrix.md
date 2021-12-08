The **Timing Pulse Generator (TPG)** module creates the timing pulses.  There are 12 timing pulses per MCT called an instruction sub-sequence.  Some instructions can completely execute in one sub-sequence and others such as multiplication and division require multiple sub-sequences. The timing pulse generator is a state machine that cycles through each of the timing pulse states asserting up to five control pulses each cycle.  This controls the movement of data through the system in an orderly fashion.  There are four other states; Standby, PowerOn, Wait and Switch Release (SRLSE).  These states have been introduced in this implementation to aid debugging of the system.  These states are discussed in more detail in the implementation sections.  

The original AGC has two SR flip flops (R1 and R2) that generated 3 states (STANDBY, POWERON, RUN).  This implementation combines these into one 16-state state machine.  This state machine requires a 4-bit register to hold the current state.  The standby operations consist of Standby and PowerOn.  The remaining two states (Switch Release and Wait) handle the front panel switch inputs for single stepping.
The states are as follows.

Value | State 
------|------
0 | Standby
1 | Power-On
2 | TP1
3 | TP2
4 | TP3
5 | TP4
6 | TP5
7 | TP6
8 | TP7
9 | TP8
10 | TP9
11 | TP10
12 | TP11
13 | TP12
14 | Switch Release
15 | Wait

The state machine transitions between the TP states using the F13 clock pulse.  The transition between the non-TP states is governed by the states of the various debug switches.  The switches and states are as follows.

Switch | Purpose | States
-------|---------|-------
RUN | Free run or step mode | 0 = Step, 1 = Run
INST | Step over Instruction or Subseq. | 0 = Sub-sequence 1 = Instruction
STEP | Perform next step | Momentary switch
FCLK | Free run or step clock | 0 = Step clock, 1 = Free Run clock
SA | Standby Enabled | 
SNI | Select next instruction | 1 = active
PURST | Power-On reset | 1 = active

Upon startup the state is STBY.  To get from STBY to Power-On, the PURST has to occur along with an F17 timing pulse.  From there the 12 TP states transition based on the F13 clock pulses or if not free running, based on the step switch and types of stepping.  At TP12 the next state is TP1 if RUN = 1 and INST = 1 and not SNI, else it goes to the Switch Release state.  From this state it goes directly to the WAIT state after the momentary switch is released.  The wait state stops the process and waits for the next STEP switch press.  Once the switch is pressed, the state machine transitions to the TP1 state and the process cycles.  In the transition out of TP12, the breakpoint address, if enabled, is checked against the current instruction address and if equal, the free running simulation is stoped by setting the clock mode to manual.  A state transition diagram is provided in the Data Flow Diagram section.

It should be noted that the production machine did not have all these debug switches.  There was however a test prototype that had this type of capability within a lab at MIT.  

-------

The **Control Pulse Matrix (CPM)** module defines the control pulses that are to be asserted for each sub-instruction's timing pulse given the staging and branching states.  The original control pulse matrix was created using a diode matrix.  In other words, this is a fixed read only matrix.  This implementation stores the matrix in a series of EPROMs. 

An address needs to be defined to pull the required control pulses from the EPROMs.  I was unable to determine how the original CPM was structured so I created my own structure.  The address is a 16 bit quantity that is broken up into sub-fields.  Note that the CTR sequence has been taken out and dealt with independently.  The following diagram shows the structure of the address used to define and retrieve the control pulses from the EPROMs.  

![CPM Address](CpmAddress.png)

Branch state: Defines branching subsequences.
			bit 1 = BR2
			bit 2 = BR1

Timing Pulse Generator(TPG) state: Defines the TPG stage (see TPG. module above)

Stage state: Defines the stage (instruction sub-sequence, see SEQ. module above)

Opcode: Defines the opcode of the instruction. (from the SQ register bits 10-16, see Seq. module above)  This includes the quarter code and the channel bit.

Instruction Sub-sequence: Defines the instruction sub-sequence to run (see Seq. module above)

Control Pulses: Defines a specific set of control pulses for a given timing pulse.

The counter sub-sequences determine if counters need to be modified.  Only the PINC sub-sequence is implemented.  The PINC sub-sequence is internally generated and is not an instruction that can be externally used in the assembly code.  The concept is called cycle stealing.  The PINC is accessed within the control pulse matrix by setting the instruction sub-sequence to all ones. 

The control pulses are defined in the Control Pulse Matrix wiki page.  Table 32-5 in the AGC Information Series Issue 32, Block II Machine Instructions document defines each control pulse.  Table 32-4 in the same document defines the control pulse matrix for each subsequence by timing pulse, by branch.  There are 72 control pulses defined by this matrix.  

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

Section C implements the control pulses to drive the memory cycle.  The memory cycle occurs within one MCT and contains 12 timing pulses.  This occurs no matter what instruction is being executed.  The basic memory cycle is key to memory access.  During a single memory cycle, data is read from memory and then new data is written to memory.  

The actions per timing pulse are as follows:

TP1: Load the address into the S register.

TP4: Read from erasable memory (RAM) if address < 03777.  Place data into G reg.

TP6: Read from fixed memory (ROM) if address > 03777.  Place data into G reg.

TP7 - TP9: Data read is available in G register.  If data needs to be written to RAM, place date into G register.

TP10: Write G register to RAM memory.

TP12: Always used to get next instruction.  