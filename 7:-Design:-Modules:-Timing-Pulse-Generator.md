The **Timing Pulse Generator (TPG)** module creates the timing pulses.  There are 12 timing pulses per memory cycle called an instruction sub-sequence.  Some instructions can completely execute in one sub-sequence and others such as multiplication and division require multiple sub-sequences. The timing pulse generator is a state machine that cycles through each of the timing pulse states asserting up to five control pulses each cycle.  This controls the movement of data through the system in an orderly fashion.  There are four other states; Standby, PowerOn, Wait and SRLSE.  These states have been introduced in this implementation to aid debugging of the system.  These states are discussed in more detail in the implementation section.  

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

Upon startup the state is STBY.  To get from STBY to Power-On, the PURST has to occur along with an F17 timing pulse.  From there the 12 TP states transition based on the F13 clock pulses or if not free running, based on the step switch and types of stepping.  At TP12 the next state is TP1 if RUN = 1 and INST = 1 and not SNI, else it goes to the Switch Release state.  From this state it goes directly to the WAIT state after the momentary switch is released.  The wait state stops the process and waits for the next STEP switch press.  Once the switch is pressed, the state machine transitions to the TP1 state and the process cycles. 
 
In the transition out of TP12, the breakpoint address, if enabled, is checked against the current instruction address and if equal, the free running simulation is stoped by setting the clock mode to manual.  

It should be noted that the production machine did not have all these debug switches.  There was however a test prototype that had this type of capability within a lab at MIT.  