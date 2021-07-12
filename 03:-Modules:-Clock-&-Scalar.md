The **Clock (CLK)** module is simply a 2 MHz crystal that provides the heartbeat of the system. This module divides the 2 mHz pulse in half and produces four non-overlapping 1 MHz clock signals. The clock signals are used to trigger various internal operations. The reason for more than one clock signal is that if you simultaneously assert the RA and WB control pulses to move data from the A to B registers you will not get consistent results. The data must be on the write bus before the WB pulse latches the data. Both control pulses are asserted simultaneously, however you must first assert the RA control pulse to place the data onto the write bus, then a short time later assert the WB control pulse. This is accomplished by ANDing the RA pulse with the first control signal and ANDing the WB pulse with a second control signal that follows a short time later.

-----

The **Scaler (SCL)** module divides the clock in half 17 times to give progressively slower clock pulses.  This provides hardware driven periodic timers that drive various elements of the system.  First the clock is divided by two to produce a Master Frequency of 512 kHz.  This value is divided by 5 to produce a 102.4 kHz frequency, then by 2 successively 17 times. The available scaler values are as follows.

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

System time is generated using a pair of counters fed by the 10 milli-second clock pulse.  The pair of counters that make up system time are named Time1 and Time2, the same as in Block I.  The Time1 counter is fed by the 10 mSec clock pulse.  This counter counts up to 163.84 seconds and the overflow feeds the Time2 counter which counts up to 30 days.  Thirty days was more than enough time for an Apollo mission to the moon. 

There was also a more accurate timer introduced in Block II that consists of a pair of channel registers.  The more accurate timer consists of Channel 4 which is fed by the F5 3.2KHz clock pulse that counts up to 5.12 seconds.  The overflow of Channel 4 feeds Channel 3 which counts up to 23 hours.  
 