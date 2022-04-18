**Interrupts:** This module implements three of the interrupts; the keyboard interrupt along with TIME3 and TIME4.  The inhibit interrupts is also implemented in this module.  A RPCell register maintains which interrupt has occurred.  When an interrupt is processed, this module converts the specific interrupt into the memory address of the code's interrupt jump table.  The address equals 04000 + RUPT # << 2.  The addresses are (in octal).

> 4014 = RUPT3(TIME3)

> 4020 = RUPT4 (TIME4)

> 4024 = RUPT5 (KBD)

-----

**Counters:** This module implements four of the counters.  The implemented counters and their octal addresses are as follows.

> TIME2 = 24

> TIME1 = 25

> TIME3 = 26

> TIME4 = 27

When counters TIME3 and TIME4 overflow, they generate an interrupt.  When counter TIME1 overflows, it increments the TIME2 counter.  The TIME2 counter should never overflow.

A counter address is generated when asked for by the RSCT control pulse.  This is the address of the counter to increment (shown above). 

-----

**Memory Address:** This module contains the S register, the bank registers, Channel 7, address decoding logic and a bank of address switches.  The design defines three bank registers; the erasable bank, the fixed bank and a both banks register that combines both.  I chose to implement only the both banks register.  If a portion of the computer requires one of the other registers, they can be derived from the single register. 

This module contains the bank of manual data entry switches along with the Examine and Memory Authority switches.  This is for debugging purposes.  There are four 4-bit up/down counters used when you want to simply increment the switch addresses to the next value without having to manipulate switches.  

To load data into the ram, first the address is set into the memory switches and the Examine button is pressed to load the address into the up/down counters.  The memory address is then latched onto the address bus by moving the Memory Authority switch from AGC to Manual.  The memory switches are then set to the data to be loaded.  With the direction switch set to Write (this latches the data onto the Memory bus), the Load button is then pressed which loads the data into the RAM.  The switch control details are described in the Switch-Overview data flow diagram.

Part of the functionality of this module is to create logic signals that are used by other modules to aid processing.  These signals indicate if the address is greater than or equal to certain values.  The following is a list of the signals and their purpose.

> GTR17	  This address is in memory. (i.e. not one of the low order registers)

> GTR27	  This address is not one of the “special” registers.

> GTR3777 This is a fixed memory address. 

> EQU3    Indicates a resume interrupts command.

> EQU4    Indicates a disable interrupts command.

> EQU6    Indicates an extend command.

> EQU17	  Indicates a resume command.

This module calculates the memory address and compares it to the data entry switches if a breakpoint has been set.  If the addresses are the same then the ISBP pulse is set.  There is also logic that determines address ranges that are used by other logic circuits within the computer.  These internal pulses include GTR7, GTR1777 and EQU17.  The equations for these are defined in the following table.  The GTR1777 is used to differentiate between erasable and fixed memory.  The GTR7 is used to identify the memory mapped central registers.  The equals 17 is used to identify the RESUME command.  In the following table, 'x' means don't care and 'a' means one of these bits needs to be a 1. 
 
Equation | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1
-----|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:
GTR7 | a | a | a | a | a | a | a | a | a | a | a | x | x | x
GTR1777 | a | a | a | a | x | x | x | x | x | x | x | x | x | x
EQU17 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1

The address decoding determines if  the address is a straight up address from the S register or is a combination of either the E-Bank register or F-Bank register and the S register.  The addresses shown are octal.  The decoding is based on values of the S register as defined in the table below.  The address is a 16 bit quantity with the high order bit the extend bit or super-bank bit.  The ID is used to identify the equations required.  Note: y = one or both are 0.  x = don't care.  Note: The ext bit is only used if F bank bits 14 & 15 = 1.

Address Range | ID | 12 | 11 | 10 | 9 | Decode 
----------|:-:|:-:|:-:|:-:|:-:|-------
0 - 01400 | A | 0 | 0 | y | y | Erasable banks: Use straight up S Register address 
01400 - 02000 | B | 0 | 0 | 1 | 1 | Switched Erasable banks: Use E bank as bits 9, 10 & 11
02000 - 04000 | C | 0 | 1 | x | x | Fixed banks:  S reg. 10 bits & F bank &  ext bit 
04000 - 06000 | D | 1 | 0 | x | x | Fixed bank 2: S reg. 10 bits & F bank value of 2
06000 - max | E | 1 | 1 | x | x | Fixed bank 3: S reg. 10 bits & F bank value of 3

These address ranges activate bus drivers, therefore the output signal should be low to activate.  The following equations are used to determine which bus driver to activate.  

> A = (12 + 11) + (9 + 10)

> B = (12 + 11) + 10 + 9

> C = 12 + 11 

> D = 12 + 11

> E = 12 + 11

All addresses use the S register's bits 1-8 as is.  Equation A uses the S register's contents as is.  Equation B uses the E-Bank register as Address bits 9-11.  These will use their own logic.
  
The three Fixed bank equations; C, D & E have additional complexity due to equation C.  To limit the chip count, equations D & E will be combined with the only logic required is to set bit 11.  The complexity of equation C is in setting bits 16, 15 and 14.  The following table shows bits 11-16 for the fixed bank bits.  Bits 1-10 in all cases are taken from the S register. 

ID | 16 | 15 | 14 | 13 | 12 | 11
---|:-:|:-:|:-:|:-:|:-:|:-:
D | 0 | 0 | 0 | 0 | 1 | 0
E | 0 | 0 | 0 | 0 | 1 | 1
C (16) | 0 | FB5 | FB4 | FB3 | FB2 | FB1
C (16) | 1 | 0 | 0 | FB3 | FB2 | FB1

The bit equations for D & E are the same for all bits except bit 11.  Bit 11 should be set to E.  If D is set then E is 0.  
The bit equations for C are complicated depending if the super-bit is set.  If the super-bit is set then bits 14 and 15 are zeroed.  Bits 11-13 are always the F-Bank bits 1-3.  Bit 16 is simply the super-bit value.  Bits 14 and 15 have the same logic.  If super-bit = 0 then use FB4/5 else use 0.  