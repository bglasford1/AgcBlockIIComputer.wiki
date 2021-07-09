The **Clock (CLK)** module is simply a 2 MHz crystal that provides the heartbeat of the system. This module divides the 2 mHz pulse in half to produce four non-overlapping 1 MHz clock signals. The clock signals are used to trigger various internal operations. The reason for more than one clock signal is that if you simultaneously assert the RA and WB control pulses to move data from the A to B registers you will not get consistent results. The data must be on the write bus before the WB pulse latches the data. Both control pulses are asserted simultaneously, however you must first assert the RA control pulse to place the data onto the write bus, then a short time later assert the WB control pulse. This is accomplished by ANDing the RA pulse with the first control signal and ANDing the WB pulse with a second control signal that follows a short time later.

-----

The **Scaler (SCL)** module divides the clock in half 17 times to give progressively slower clock pulses.  This provides hardware driven periodic timers that drive various elements of the system.  First the clock is divided by two to produce a Master Frequency of 512 kHz.  This value is then divided by 5 to produce a 102.4 kHz frequency, then by 2 successively 17 times. The available scaler values are as follows.

Scalar | Seconds | Hertz
-------|---------|--------
Clock | 0.000001 | 1,024,000
MFreq | 0.000002 | 512,000
.     | 0.0000098 | 102,400
F1 | 0.0000195 | 51,200
F2 | 0.000039 | 25,600
F3 | 0.000078 | 12,800
F4 | 0.000156 | 6,400
F5 | 0.000315 | 3,200
F6 | 0.000625 | 1,600
F7 | 0.00125 | 800
F8 | 0.0025 | 400
F9 | 0.005 | 200
F10 | 0.01 | 100
F11 | 0.02 | 50
F12 | 0.04 | 25
F13 | 0.08 | 12.5
F14 | 0.16 | 6.25
F15 | 0.32 | 3.125
F16 | 0.64 | 1.5625
F17 | 1.28 | 0.78125

The 1.024 MHz clock signal is fed into a /10 ring counter that produces a 102.4 KHz signal that feeds the scaler.  The scaler provides various timing pulses by subsequent divisions of the input time.  There are two counters of differing resolution.  They both consist of a pair of 14 bit registers.  Channel 4 is fed by the F5 3.2KHz signal that counts up to 5.12 seconds.  The overflow of Channel 4 feeds Channel 3 which counts up to 23 hours.  The other pair are the program counters in erasable memory named Time1 and Time2, the same as in Block I.  The Time1 register is fed by a 10 mSec clock tick.  The output of this register counts up to 163.84 seconds and the overflow of Time1 feeds the Time2 register which counts up to 30 days.  This pair is used as the overall time since the computer was turned on.  Thirty days was more than enough for an Apollo mission to the moon. 

In the real AGC the various timing pulses are used to control various external equipment that does not exist in this implementation.  I will use two of the timing pulses to drive the timing pulse generator.  The timing pulse generator defines a memory cycle time (MCT) composed of 12 timing pulses.  Each timing pulse is 0.977 uSec long for a total of 11.7 uSec MCT.  