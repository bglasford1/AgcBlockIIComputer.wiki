**Timing Pulse Generator:** This module is a state machine used to sequence through the timing pulses that make up a memory cycle.  There are 12 timing pulses plus two additional pulses to perform startup and two pulses to perform debugging.  These 16 timing pulses are cycled via a 4-bit counter.  Most state changes occur via the clock 1 pulse unless the system is being debugged.  In this case there are state change equations that drive the state machine.

The timing pulse generator is driven by CLK1 which is delayed so the write bus can be written to before the TPG changes state. 

There are a number of state changes that are numbered and listed below.  Note that moving from TP1 through TP12 is performed via the counter which free runs if the CET input is 1.  

From State | To State | Number | Equation
----|----|----|----
STBY | PWRON | TPG_0 | !RESET * (!FCLK + F17)
PWRON | TP1 | TPG_1 | !FCLK + F13
TP12 | TP1 | TPG_2 | (RUN * !BPHIT) + (!SNI * INST)
TP12 | STBY | TPG_3 | SNI + SA 
TP12 | SRLSE | TPG_4 | BPHIT = (BPEN * ISBP) + (IBPEN * ISRUPT) + (CBPEN * PINC)
SRLSE | WAIT | TPG_5 | !STEP
WAIT | TP1 | TPG_6 | STEP + RUN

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

> NPE = (WAIT * TPG_6) + (TP12 * TPG_3) + (TP12 * TPG_2 * (!TPG_3 + !TPG_4))

> CET = (STBY * !TPG_0) + (PWON * !TPG_1) + (SRLSE * !TPG_5) + (WAIT * !TPG_6)

------

**Control Pulse Matrix:** This module is divided into three sections; CPM-A, CPM-B and CPM-C.  CPM-A uses  nine EPROMs to house 72 of the original control pulses defined in the original NASA documentation.  I created a 16-bit address to define each of the sub-sequence timing pulse control pulses.  There can be up to five control pulses defined for each timing pulse.  It should be noted that there were minor mistakes in the CPM definition in the original documentation. 
 
The address for the EPROMs are as follows: 

Bit | Purpose
----|----
1 | BR2
2 | BR1
3-6 | Timing Pulse
7-9 | Stage
10 | Channel Bit
11-12 | Quarter Code
13-15 | Op Code
16 | Extend Bit

Bits 10-16 are identical to what is defined above except for one sub-sequence, PINC.  Instead of extending the address, PINC uses an unused code where bits 10-16 are all 1's.   The bits are stored and passed around the system as negative logic, i.e. 0 = asserted.  

The EPROMs are laid out as a matrix of individual bits, 72 bits per unique address.  These bits are inverted, i.e. 1’s complement negative logic.  Eight control pulses are defined per EPROM.  The first EPROM defines control pulses 1 through 8, the second defines 9-16 and so on until the last EPROM which defines 65-72 control pulses.  

Bits | EPROM Name
-----|-----
1-8 | CPM1_8.hex
9-16 | CPM9_16.hex
17-24 | CPM17_24.hex
25-32 | CPM25_32.hex
33-40 | CPM33_40.hex
41-48 | CPM41_48.hex
49-56 | CPM49_56.hex
57-64 | CPM57_64.hex
65-72 | CPM65_72.hex

It should be noted that the DINC sub-instruction is not implemented.  The MOUT, POUT and ZOUT control pulses are only used by DINC, therefore these have been removed from the list and the control pulses have been re-numbered.  This gets the count down to 72, which takes the EPROM chip count down by one.  

CPM-B takes a few of the control pulses and asserts other, mostly internal control pulses based on the instruction address.  These include RSC, WSC, WG, RCH, WCH, RAD and ZIP.  The ZIP processing generates WY, RB, RC, WYD, CI and MCRO as follows.

L15 | L2 | L1 | Addr | READ | WRITE | CARRY | REMAINDER
----|----|----|------|------|-------|-------|------
 0 | 0 | 0 | 0 | – | WY | – | –
 0 | 0 | 1 | 1 | RB | WY | – | –	
 0 | 1 | 0 | 2 | RB | WYD | – | –	
 0 | 1 | 1 | 3 | RC | WY | CI | MCRO
 1 | 0 | 0 | 4 | RB | WY | – | –	
 1 | 0 | 1 | 5 | RB | WYD | – | –	
 1 | 1 | 0 | 6 | RC | WY | CI | MCRO
 1 | 1 | 1 | 7 | – | WY | – | MCRO

CPM-C asserts control pulses based on the timing pulse of the memory cycle.  This drives such things as reading and writing memory values.  The state of the TPG cycle drives what control pulses are asserted.  The following table is a summary of the control pulses that are asserted for each state and any logic required to assert that pulse.  This logic can also be found in the CPM.java code.  Some of the more complicated “if” statements are summarized into their own control pulses defined after the table.

State | Control Pulses Asserted and Logic
-----|-----
STBY | assert GENRST
PWRON | assert NISQ, RSTRT, WZ
TP1 | if DOTP1 then set CLREXT reg bit, if WS then assert WTS
TP3 | if STAGE is asserted then assert DCDSUB
TP4 | if DOTP4 then assert SBWG
TP6 | if DOTP6 then assert SBWG
TP7 | if DOTP7 then assert WE
TP10 | if DOTP10 then assert WE
TP11 | assert WTS, WPCTR.  If sub-sequence = RSM3 then assert CLRP
TP12 | (see TP12 below)

TP12:

	if SNI register bit is 1 then 

		if IRQ asserted then assert INTR, RPT, INHINT

		else assert RB, WSQ

		assert CLISQ

	 if DOTP12 then assert RSTSTG, DCDSUB

	 if (runPINC & PreStage reg = 0 & EXT reg = 0) then assert PINC

	 if CLREXT register = 1 then clear EXT reg bit & clear CLREXT reg bit

DOTP1 is set if (EXT reg bit = 1 & Stage reg != 2 & 
			subseq != (NDX0/NDX1/NDXX0/NDXX1/DCA0/DCS0/DV0/DV1/DV3/DV7/MP0/MP1/RUPT0))

DOTP4 is set if (GTR7 is asserted & GTR1777 is not asserted &
			subseq != (DV3/DV7/DV6/DV4))

DOTP6 is set if (GTR1777 is asserted & subseq != (DV3/DV7/DV6/DV4))

DOTP7 is set if (WG/GTR7 are asserted & GTR177 is not asserted & 
			WE is not asserted & subseq != TCF0 or subseq == ADS0/TS0/DAS1)

DOTP10 is set if (GTR7 is asserted & GTR1777 is not asserted & Stage reg != 2 &
		     subseq != TCF0/TC0/BZF0/NDX1/MP1/MP3/RSM3/DV0/DV1/DV3/DV4/DV6/DV7/
				READ0/WRITE0/RAND0/WAND0/ROR0/WOR0/RXOR0/DXCH0/DXCH1/NDXX1)

DOTP12 is set if (subseq != DV0/DV1/DV3/DV7/DV6)

Notice that some of the signals have a suffix of “a” or “b” or “c”.  This designates that more than one chip is asserting that signal.  These need to to be ORed together so that there is only one source of the signal.   
