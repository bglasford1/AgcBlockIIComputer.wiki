The **Memory Buffer (MBF)** module contains the G register.  All data written into and read out of memory must go through the G register.  The data can be shifted or rotated left or right by writing it to memory locations 020 - 023.  This is accomplished by the W20 - W23 control pulses.    

The WE control pulse writes to memory.  In memory the 16th bit is the parity bit and the 15th bit is the sign bit.  The SBWG control pulse reads data from memory and places it into the G register.  Data is moved from the write bus into the G register with the WG control pulse.  The other four control pulses shift/rotate the bits right or left.  The RG control pulse reads data from the G register onto the read bus.  The parity bit is replaced with a copy of the sign bit. 

The resulting bit pattern is not obvious so there is a bit map showing the results after the shift/rotate.  Data bits are represented by B1-B14.  SG is the sign bit and BX is a don't care.  

WE: BX,SG,B14,B13,B12,B11,B10,B9,B8,B7,B6,B5,B4,B3,B2,B1

SBWG: SG,BX,B14,B13,B12,B11,B10,B9,B8,B7,B6,B5,B4,B3,B2,B1

RG: SG,SG,B14,B13,B12,B11,B10,B9,B8,B7,B6,B5,B4,B3,B2,B1

W20: rotate right one bit: B1,BX,SG,B14,B13,B12,B11,B10,B9,B8,B7,B6,B5,B4,B3,B2

W21: shift right one bit: SG,BX,SG,B14,B13,B12,B11,B10,B9,B8,B7,B6,B5,B4,B3,B2

W22: rotate left one bit: B14,BX,B13,B12,B11,B10,B9,B8,B7,B6,B5,B4,B3,B2,B1,SG

W23: shift right seven bit: BX,BX,BX,BX,BX,BX,BX,BX,BX,B14,B13,B12,B11,B10,B9,B8

----------

The **Erasable/Fixed Memory (EFM)** module contains the fixed (ROM) memory and the erasable (RAM) memory. The erasable memory is divided into banks of 256 16-bit words. The fixed memory is divided into banks of 1024 16-bit words. The fixed memory banks contain the program and they will be placed into an EPROM. The original memory was core memory. The little doughnuts of magnetic material had to be “sewn” together. This was a two person job requiring the help of a computer to get the sequence of 1s and 0s correct.
W21: shift right one bit: SG,BX,SG,B14,B13,B12,B11,B10,B9,B8,B7,B6,B5,B4,B3,B2

W22: rotate left one bit: B14,BX,B13,B12,B11,B10,B9,B8,B7,B6,B5,B4,B3,B2,B1,SG

W23: shift right seven bit: BX,BX,BX,BX,BX,BX,BX,BX,BX,B14,B13,B12,B11,B10,B9,B8