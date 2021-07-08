The Counters (CTR) module consists of addressable up/down counters that are controlled by various signals including Load, Read, Diminish, Shift 1, Shift 0, + increment and - increment.  Priority of the counter is based on the address where address 024 is the highest priority and 060 is the lowest priority.  The counters are contained in erasable memory.  These subsequences occur between other instruction subsequences using “cycle stealing”.  

The Block II AGC has 29 counters.  Four counters are implemented in this version, the first four TIME counters.  These only use the PINC sub-instruction, therefore the remaining involuntary instructions will not be implemented.
The counters, their address and purpose are as follows:

Address 	Counter	Instruction 
024		TIME2		PINC
025		TIME1		PINC
026		TIME3		PINC
027		TIME4		PINC
030		TIME5		PINC
031		TIME6		DINC
032		CUDX		PCDU, MCDU
033		CUDY		PCDU, MCDU
034		CUDZ		PCDU, MCDU
035		CDUT		PCDU, MCDU
036		CDUS		PCDU, MCDU
037		PIPAX		PINC, MINC
040		PIPAY		PINC, MINC
041		PIPAZ		PINC, MINC
042		Q-RHCCTR	PINC, MINC
043		P-RHCCTR	PINC, MINC
044		R-RHCCTR	PINC, MINC
045		INLINK	SHINC, SHANC
046		RNRAD		SHINC, SHANC
047		GYROCMD	DINC
050		CDUXCMD	DINC
051		CDUYCMD	DINC
052		CDUZCMD	DINC
053		CDUTCMD	DINC
054		CDUSCMD	DINC
055		THRUST	DINC
056		EMS		DINC
057		OUTLINK	SHINC
060		ALTM		SHINC

TIME1: The low order bits of the AGC clock.  Incremented by the F10 (100 Hz) signal from the scalar.  Represents 0 to 163.84 seconds.  Upon overflow, it increments the TIME2 counter. 

TIME2: The high order bits of the AGC clock.  Incremented by the overflow of TIME1.  Represents 168.84 to just over 31 days, plenty of time for an Apollo mission.  

TIME3: The task timer used to manage the waitlist.  When it overflows, the T3RUPT interrupt signal occurs.

TIME4: A special purpose timer used by software to update the DSKY display.  When it overflows, the T4RUPT interrupt signal occurs.

TIME5 and TIME6 are not implemented along with the remainder of the counters.
