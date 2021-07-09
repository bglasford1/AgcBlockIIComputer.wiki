The **Parity Generator (PAR)** module generates and tests the memory parity bit. This is not enough to correct memory errors, but is enough to indicate an error occurred. The 16th bit of every word in memory is the odd parity bit. Data written to memory is made odd by the 16th bit. If a word read from memory does not have odd parity, then a parity alarm is generated. The word to be checked is written to the P register.

In Block I there were control pulses to generate and to test parity. For Block II there are no parity pulses because every time memory is written, the parity bit needs to be generated. Every time erasable memory is read, the parity bit needs to be checked. The fixed memory values read from the EPROMs do not contain parity bits in this implementation.

--------

The **Memory Address (ADR)** module determines the memory address based on the S register and the Bank registers.  Block I had a simple 4-bit bank register.  Block II replaces the single bank register with the 3-bit erasable bank (EB) register, the 5-bit fixed bank (FB) register and the fixed extension (FEB or Superbank) bit which resides in output channel 7.  There is also a 16-bit both banks (BB) register that contains the same information as in the EB and FB registers.  

The erasable memory in Block II was doubled from 1,024 words to 2,048 words.  They are accessed using the 10 least significant bits of the S register and the 3-bit EB register.  The first 1,024 words can be accessed using the lower 10 bits of the S register. If bits 9 and 10 of S are both 1, then the EB register is used.  The EB register can always be used if desired.  This implementation needs to take both into consideration as sometimes the EB register is not set correctly.  
 
The fixed memory words are addressed by using all 12 bits of the S register and the five bits of the FB register along with the fixed extension bit.  If  bit 12 is set to 1 then bits 1-11 are used to define first block of 2048 words of fixed memory.  If bits 12-11 are set to 01 then the FB register is used to address the next 37 blocks of 1027 words.  The FEB bit is used to to address the next blocks of memory.  
Most if not all computers store programs on tape or disk and move the program to RAM for execution.  Disk drives were not available at the time and the developers actually considered using an on-board tape drive.  It was decided to “burn” the program code into fixed memory.  This made the system much more durable and reliable.  

There are banks of memory that require 10 bits to address each word within the bank.  The first two banks are erasable memory with the remainder of the banks being fixed memory.  The erasable memory address space is divided into eight erasable banks of 0400 words each.  This is smaller than the fixed memory banks in that four erasable memory banks fit into one fixed memory bank. 
 
The bank's CPU address, the address used by the code, overlap and when they overlap, the bank address must be used.  There are a few banks that can be directly addressed using the full 12 bit address.  The hardware address is the address used to access the code in the EPROM.  To determine the hardware address, you start with the CPU address.  

A CPU address of 0000-0377 represents the first bank of erasable memory named E0.  The first three erasable memory banks represent un-switched erasable memory.  The remaining five erasable memory banks are called switched erasable memory.  These switched erasable banks all have a CPU address of 1400-1777.  

A CPU address of 02000-03777 represent common fixed memory addresses.  All fixed memory banks have this CPU address range except the two fixed-fixed memory banks.  These map to F2 and F3 fixed memory banks.  F2 has a CPU address range of 04000-05777 and F3 has a CPU address range of 06000-07777.  Notice that the F0 and F1 banks overlap the addresses of erasable memory.  This is OK because they are only used to access the EPROMs.

The following table maps out the memory.  

CPU Addr. Range | H/W Addr. Range | Designation
----------------|-----------------|-------------
Erasable Memory:
00000–00377 | 00000-00377 | E0
00400–00777 | 00400-00777 | E1
01000–01377 | 01000-01377 | E2
01400-01777 | 01400-01777 | E3
01400-01777 | 02000-02377 | E4
01400-01777 | 02400-02777 | E5
01400-01777 | 03000-03377 | E6
01400-01777 | 03400–03777 | E7
Fixed Memory:
02000–03777 | 02000-03777 | F4..F43
04000-05777 | 04000-05777 | F2
06000-07777 | 06000-07777 | F3
02000-03777 | 10000-11777 | F4
02000-03777 | 12000-13777 | F5
02000-03777 | 14000-15777 | F6
. . .
02000-03777 | 66000-67777 | F33
02000-03777 | 70000-71777 | F34
. . .
02000-03777 | 106000-107777 | F43

The EB register is 3 bits.  The FB register is 5 bits.  The FEB register is one bit.  When the bank number is written into either the EB or FB registers, the values are available in the Both Banks (BB) register such that the BB register contains FFF FF0 000 000 EEE.  Bit 7 of Channel 07 contains the FEB bit.  

The erasable memory banks E3 - E7 are identified because bits 12-9 of the address are always “0011”.  The EB register is then used to determine the bank.  The first bank of fixed memory is defined by bit 12 being set.  The remainder of the fixed banks are defined by bits 12-11 having a value of “01”.  The FB register defines the next 32 banks.  Additional banks are defined by setting the fixed extension bit.  These are the superbanks. 
