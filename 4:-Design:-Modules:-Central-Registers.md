The **Central Registers (CRG)** module consist of the Accumulator (A) register, the Lower Accumulator (L) register, the Program Counter (Z) register and the Return Address (Q) register.  These registers are controlled by two control pulses each; a read and a write pulse.  The A and L registers have special write control pulses that can shift bits right by one.  Block II added a feature where the A register data can be written directly to the X register, bypassing the write bus.  The L register data can also be exchanged with the G register directly. 
 
This module also contains a portion of the channel implementation since data is read from and written to the A register.  The channel portion implemented here is the AND, OR and XOR of the A register with the data.  

The central registers are physical registers that have addresses in the erasable memory address range.  There are an additional three Special registers that relate to memory management and are discussed below.  These are the EB, FB and BB registers.  The seventh register is all zeros as many computer functions require a zero constant.  Together these seven registers make up the “Central Registers”.  
The following are the registers and their addresses.

00 = A register  : Accumulator

01 = L register  : Lower Accumulator

02 = Q register  : Return Address 

03 = EB register : Erasable Bank 

04 = FB register : Fixed Bank 

05 = Z register  : Program Counter

06 = BB register : Both Banks

07 = Zeros       : All zeros

The control pulses are relatively straight forward.  For example, data is written to the A register using the WA control pulse and read using the RA control pulse.  There is a special WALS control pulse that writes to the A register, shifting right two bits.  Bits 1 and 2 are written to bits 13 and 14 of the L register.  The results are shown below where B1-B14 are the bits as read from the write bus, D0 means set the bit to zero, SG means the sign bit, US means the uncorrected sign bit.

A reg: SG,SG,SG,US,B14,B13,B12,B11,B10,B9,B8,B7,B6,B5,B4,B3

L reg: D0,D0,B2,B1,D0,D0,D0,D0,D0,D0,D0,D0,D0,D0,D0,D0

The other special control pulse is the WLP control pulse that shifts the bits from the write bus right by one bit and places the results into the L register.  D0 means force the bit to a zero value.

L reg: B1,B1,D0,B14,B13,B12,B11,B10,B9,B8,B7,B6,B5,B4,B3,B2 
