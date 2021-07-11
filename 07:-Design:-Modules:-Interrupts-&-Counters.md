The **Interrupt (INT)** module processing occurs when a high priority event causes the normal instruction execution to be suspended for the high priority event to be handled.  This is key to a realtime system.  There are two distinct types of interrupts; counter interrupts and program interrupts.  Counter interrupts occur between any two instructions and consume one memory cycle.  In this implementation only the PINC interrupt is implemented.  The PINC sub-sequence increments a counter by one.  Program interrupts also occur between any two instructions, but transfer control to an interrupt service routine.  This module deals with the program interrupts.  The counter interrupts are handled by the counter module.  

These high priority events are handled when a RUPT signal occurs.  Each RUPT signal causes the processing to save off certain registers that are later restored and depending on the RUPT signal, processing is transferred to a specific RUPT handler routine.  The saved registers include the A, B, Q and L registers.  If more registers need to be modified during an interrupt handling routine, the routine must handle the saving and restore of the given register.  In general, interrupt routines should be as minimal as possible and should not occur too frequently.  The AGC code places a job on the job list so upon return the job can be executed to process the actual event.  

The normal instruction sequence can inhibit interrupts for a brief period of time if it is in a critical section of code that cannot be interrupted.  Interrupt routines themselves cannot be interrupted, therefore the system needs to remember which interrupts have signaled and work off the list of interrupts until all are satisfied.  The INHINT and RELINT statements inhibit and restore interrupts in normal code execution.  

Four of the original eleven interrupts are implemented in this implementation.  They are T3RUPT, T4RUPT, KEYRUPT1 and GOPROG.  T3RUPT is an internal interrupt triggered by the counter module when the TIME3 counter overflows.  T4RUPT is triggered when the TIME4 counter overflows.  KEYRUPT1 is triggered when the user presses a key on the keyboard.  GOPROG is triggered by various hardware that causes a hardware reset. 
 
Address 04000, the start of fixed memory, contains a vector interrupt table consisting of 11 interrupts.  The  Block II computer defines the following interrupts.  

Address | Interrupt | Purpose
--------|-----------|---------
04000 | GOPROG | Hardware Reset
04004 | T6RUPT | Overflow of TIME6 (DAP Autopilot – not implemented)
04010 | T5RUPT | Overflow of TIME5 (Autopilot – not implemented)
04014 | T3RUPT | Overflow of TIME3 (WAITLIST)
04020 | T4RUPT | Overflow of TIME4 (Update Display)
04024 | KEYRUPT1 | DSKY1 key press
04030 | KEYRUPT2 | DSKY2 key press (not implemented)
04034 | UPRUPT | Uplink data received (not implemented)
04040 | DLKRPT | Downlink Data (not implemented)
04044 | RADAR | Radar Data (not implemented)
04050 | HAND CONTROL | LEM hand control (not implemented)

-------

The **Counters (CTR)** module consists of addressable up/down counters that are controlled by various signals including Load, Read, Diminish, Shift 1, Shift 0, + increment and - increment. Priority of the counter is based on the address where address 024 is the highest priority and 060 is the lowest priority. The counters are contained in erasable memory. These subsequences occur between other instruction subsequences using “cycle stealing”.

The Block II AGC has 29 counters. Four counters are implemented in this version, the first four TIME counters. These only use the PINC sub-instruction, therefore the remaining involuntary instructions will not be implemented. The counters, their address and purpose are as follows:

Address | Counter | Instruction 
--------|---------|-----------
024 | TIME2 | PINC 
025 | TIME1 | PINC 
026 | TIME3 | PINC 
027 | TIME4 | PINC 
030 | TIME5 | PINC
031 | TIME6 | DINC 
032 | CUDX | PCDU, MCDU 
033 | CUDY | PCDU, MCDU 
034 | CUDZ | PCDU, MCDU 
035 | CDUT | PCDU, MCDU 
036 | CDUS | PCDU, MCDU 
037 | PIPAX | PINC, MINC 
040 | PIPAY | PINC, MINC 
041 | PIPAZ | PINC, MINC 
042 | Q-RHCCTR | PINC, MINC 
043 | P-RHCCTR | PINC, MINC 
044 | R-RHCCTR | PINC, MINC 
045 | INLINK | SHINC, SHANC 
046 | RNRAD | SHINC, SHANC 
047 | GYROCMD | DINC 
050 | CDUXCMD | DINC 
051 | CDUYCMD | DINC 
052 | CDUZCMD | DINC 
053 | CDUTCMD | DINC 
054 | CDUSCMD | DINC 
055 | THRUST | DINC 
056 | EMS | DINC 
057 | OUTLINK | SHINC 
060 | ALTM | SHINC

TIME1: The low order bits of the AGC clock. Incremented by the F10 (100 Hz) signal from the scalar. Represents 0 to 163.84 seconds. Upon overflow, it increments the TIME2 counter.

TIME2: The high order bits of the AGC clock. Incremented by the overflow of TIME1. Represents 168.84 to just over 31 days, plenty of time for an Apollo mission.

TIME3: The task timer used to manage the waitlist. When it overflows, the T3RUPT interrupt signal occurs.

TIME4: A special purpose timer used by software to update the DSKY display. When it overflows, the T4RUPT interrupt signal occurs.

TIME5 and TIME6 are not implemented along with the remainder of the counters.