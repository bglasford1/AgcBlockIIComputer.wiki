The Interrupt (INT) module processing occurs when a high priority event occurs and the normal instruction execution must be suspended for this high priority event to be handled.  This is key to a realtime system.  There are two distinct types of interrupts; counter interrupts and program interrupts.  Counter interrupts occur between any two instructions and consume one memory cycle.  In this implementation only the PINC interrupt is implemented.  The PINC sub-sequence increments a counter by one.  Program interrupts also occur between any two instructions, but transfer control to an interrupt service routine.  This module deals with the program interrupts.  The counter interrupts are handled by the counter module.  

These high priority events are handled when a RUPT signal occurs.  Each RUPT signal causes the processing to save off certain registers that are later restored and depending on the RUPT signal, processing is transferred to a specific RUPT handler routine.  The saved registers include the A, B, Q and L registers.  If more registers need to be modified during an interrupt handling routine, the routine must handle the saving and restore of the given register.  In general, interrupt routines should be as minimal as possible and should not occur too frequently.  The AGC code places a job on the job list so upon return the job can be executed to process the actual event.  

The normal instruction sequence can inhibit interrupts for a brief period of time if it is in a critical section of code that cannot be interrupted.  Interrupt routines themselves cannot be interrupted, therefore the system needs to remember which interrupts have signaled and work off the list of interrupts until all are satisfied.  The INHINT and RELINT statements inhibit and restore interrupts in normal code execution.  

Four of the original eleven interrupts are implemented in this implementation.  They are T3RUPT which is an internal interrupt triggered by the counter module when the TIME3 counter overflows.  T4RUPT is triggered when the TIME4 counter overflows.  KEYRUPT1 is triggered when the user presses a key on the keyboard.  GOPROG is triggered by various hardware that causes a hardware reset. 
 
At address 04000, the start of fixed memory, is a vector interrupt table containing 11 interrupts.  The  Block II computer defines the following interrupts.  

Address	Interrupt		Purpose

04000		GOPROG 		Hardware Reset

04004		T6RUPT		Overflow of TIME6 (DAP Autopilot – not implemented)

04010		T5RUPT		Overflow of TIME5 (Autopilot – not implemented)

04014		T3RUPT		Overflow of TIME3 (WAITLIST)

04020		T4RUPT		Overflow of TIME4 (Update Display)

04024		KEYRUPT1	DSKY1 key press

04030		KEYRUPT2	DSKY2 key press (not implemented)

04034		UPRUPT		Uplink data received (not implemented)

04040		DLKRPT		Downlink Data (not implemented)

04044		RADAR		Radar Data (not implemented)

04050		HAND CONTROL	LEM hand control (not implemented)
