The **Arithmetic Logic Unit (ALU)** module consists of the general purpose B register, X and Y registers that are added together and the results placed in the U register.  The ALU also performs a 1’s compliment on the B register (referred to as the C register) or can add the U register to the B register.  The B register has a number of purposes, however its main purpose is to store the next instruction.  
The ALU can set frequently used constants onto the write bus.  The constants include the following control pulses and the resulting octal value that is OR'ed onto the write bus.

R15:   000015 

R1C:   177776 (-1)

R6:    000006 

RB1:   000001 

RB1F:  000001 if BR1=1

RB2:   000002 

RSTRT: 004000 (start program address)

There is a direct connection between the A register and the X register controlled by the A2X control pulse.  There is also a direct connection between the G register and the L register controlled by the L2GD and G2LS control pulses.  These links did not exist in Block I.  

The WX and WY control pulses write data from the write bus into the corresponding registers.  The RU control pulse reads the output of the resulting U register.  There is a CI control pulse that forces a carry-in bit and therefore adds one to the result.  Data can be written to the B register with the WB control pulse.  The resulting data can be read using the RB control pulse or the 1's complement of the B register is read using the RC control pulse.  

The Block I design performed multiplies by adding and shifting 14 times, once for each bit of the multiplier operand.  Two additions occurred per memory cycle, resulting in 8 memory cycles plus the 2 memory cycles for the extend operation for a total of 10 memory cycles to perform a multiply.  

In Block II  the design was modified to increase the speed of a multiply.  This was accomplished using a carry skip, using two multiply bits at once and dedicated wire word transfers.  The result is a total of 3 memory cycles, a reduction of 7 memory cycles.

The first logic change is the carry skip which decreases the worst case propagation delay by anticipating a carry out of the next four successive stages.  “Carry-prone means that one or both operand bits are 1.  When a group of successive stages are carry-prone and a carry enters the lowest order of the group, there is necessarily a carry out of the highest order stage of the group.”  This means that the sum can be read at the pulse time following the addition.  

The second logic change is dealing with two multiply bits at once.  The multiplicand is added 0, 1, 2, or 3 times to the partial product.  The 0 and 1 cases are obtained by either suppressing or allowing the addition of the multiplicand.  The 2 case is obtained by adding the multiplicand shifted left one position.  This requires a special write gate on the Y register.  The 3 case is more complicated.  The multiplicand is subtracted and you have to remember to add a 1-greater multiple during the next addition cycle.  This addition during the next cycle is a four times multiple since there is a 2 bit shift.  Therefore you are basically adding four times and subtracting once giving a multiply by 3.  Subtraction is handled by storing the multiplicand in the B register, giving the 1's compliment in the C register.  

The third logic change is dedicated wiring that was added between the A and X registers and between the L and G registers to allow simultaneously loading of the X and Y registers and simultaneously shifting of the A and L registers.  

The divide instruction was reduced from 18 to 8 memory cycles due to the faster adder and dedicated transfers.  Block II removed the carry prolongations in the adder.  The carry anticipation circuit suppresses every fourth existing carry resulting in carry propagation within one pulse time.  

Multiplication multiplies the multiplier and the multiplicand to get the product.  The AGC multiplies the single precision value in the A register with the value defined by “K” (the operand).  The resulting double precision product is placed in the A,L register pair (A is the more significant word).  The sign of the product is positive if the signs of the multiplier and multiplicand are the same.  The sign is negative if the two have different signs.  

Division divides a dividend by a divisor to get a quotient.  The AGC places a double precision dividend into the A,L register pair (A is the more significant word).  The divisor is defined by “K” (the operand).  The resulting quotient is deposited in the A register and the remainder is in the L register.  The sign of the quotient (A) is positive if the signs of the dividend and divisor are the same, negative if different.  The sign of the remainder (L) is the sign of the dividend.  
