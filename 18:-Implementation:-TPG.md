**Timing Pulse Generator:** This module is a state machine used to sequence through the timing pulses that make up a memory cycle.  There are 12 timing pulses plus two additional pulses to perform startup and two pulses to perform debugging.  These 16 timing pulses are cycled via a 4-bit counter.  Most state changes occur via the clock 1 pulse unless the system is being debugged.  In this case there are state change equations that drive the state machine.

There are a number of state changes that are numbered and listed below.  Note that moving from TP1 through TP12 is performed via the counter which free runs if the CET input is 1.  

From State | To State | Number | Equation
----|----|----|----
STBY | PWRON | TPG_0 | RESET * (FCLK + F17)
PWRON | TP1 | TPG_1 | FCLK + F13
TP12 | TP1 | TPG_2 | RUN + (SNI * INST)
TP12 | STBY | TPG_3 | SNI + PROG 
TP12 | SRLSE | TPG_4 | BPEN * ISBP
TP12 | SRLSE | TPG_5 | CBPEN * PINC
TP12 | SRLSE | TPG_6 | IBPEN * ISRUPT
SRLSE | WAIT | TPG_7 | !STEP
WAIT | TP1 | TPG_8 | STEP + RUN

The logic driving this implementation depends heavily on the 74LS161 counter chip.  There are two inputs that drive the logic.  The first one is the PE or NPE pin.  When set low, data is loaded from D0-D3.  This data sets the next state to TP1.  When NPE is set high, the logic is controlled by the CET pin.  The CET pin, when set low operations are put on hold.  When high, the chip counts once per clock pulse.  The following table shows each state and what these pins need to be to move to the next state.
	
State | Current DCBA | Next DCBA | 012345678 | NPE | CET | Comment
------|------|------|-----------|:-:|:-:|------
STBY | 0 0 0 0 | 0 0 0 0 | 0xxxxxxxx | 1 | 0 | Goto STBY
. | . | 0 0 0 1 | 1xxxxxxxx | 1 | 1 | Goto PWON
PWON | 0 0 0 1 | 0 0 0 1 | x0xxxxxxx | 1 | 0 | Goto PWON
. | . | 0 0 1 0 | x1xxxxxxx | 1 | 1 | Goto TP1
TP1 | 0 0 1 0 | 0 0 1 1 | xxxxxxxxx | 1 | 1 | Goto TP2
TP2 | 0 0 1 1 | 0 1 0 0 | xxxxxxxxx | 1 | 1 | Goto TP3
TP3 | 0 1 0 0 | 0 1 0 1 | xxxxxxxxx | 1 | 1 | Goto TP4
TP4 | 0 1 0 1 | 0 1 1 0 | xxxxxxxxx | 1 | 1 | Goto TP5
TP5 | 0 1 1 0 | 0 1 1 1 | xxxxxxxxx | 1 | 1 | Goto TP6
TP6 | 0 1 1 1 | 1 0 0 0 | xxxxxxxxx | 1 | 1 | Goto TP7
TP7 | 1 0 0 0 | 1 0 0 1 | xxxxxxxxx | 1 | 1 | Goto TP8
TP8 | 1 0 0 1 | 1 0 1 0 | xxxxxxxxx | 1 | 1 | Goto TP9
TP9 | 1 0 1 0 | 1 0 1 1 | xxxxxxxxx | 1 | 1 | Goto TP10
TP10 | 1 0 1 1 | 1 1 0 0 | xxxxxxxxx | 1 | 1 | Goto TP11
TP11 | 1 1 0 0 | 1 1 0 1 | xxxxxxxxx | 1 | 1 | Goto TP12
TP12 | 1 1 0 1 | 1 1 0 1 | xxx1xxxxx | 0 | x | Goto STBY
. | . | 0 0 1 0 | xx10xxxxx | 0 | x | Goto TP1
. | . | 1 1 1 0 | xx00xxxxx | 1 | 1 | Goto SRLSE
. | . | 1 1 1 0 | xx101xxxx | 1 | 1 | Goto SRLSE (Address Breakpoint)
. | . | 1 1 1 0 | xx10x1xxx | 1 | 1 | Goto SRLSE (Counter Breakpoint)
. | . | 1 1 1 0 | xx10xx1xx | 1 | 1 | Goto SRLSE (Interrupt Breakpoint)
SRLSE | 1 1 1 0	 |  1 1 0 | xxxxxxx0x | 1 | 0 | Goto SRLSE
. | . | 1 1 1 1 | xxxxxxx1x | 1 | 1 | Goto WAIT
WAIT | 1 1 1 1 | 0 0 1 0 | xxxxxxxx1 | 0 | x | Goto TP1
. | . | 1 1 1 1 | xxxxxxxx0 | 1 | 0 | Goto WAIT

The equations that need to be implemented to drive the NPE and CET pins is as follows.  Note that the equations derive the negative because the zeros are the simplest to implement.

> NPE = (WAIT * TPG_8) + (TP12 * TPG_3) + (TP12 * TPG_2 * (TPG_4 + TPG_5 + TPG_6))

> CET = (STBY * TPG_0) + (PWON * TPG_1) + (SRLSE * TPG_7) + (WAIT * TPG_8)
