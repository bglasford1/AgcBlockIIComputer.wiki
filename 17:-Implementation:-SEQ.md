**Sequence Generator:** This module contains the staging logic, branching logic, SNI register and Sequence register.  In Block I the stage register is two bits.  In Block II the stage register was extended to three bits due to the divide instruction.  I also needed to add a pre-Stage register to facilitate pre-staging of the divide instruction.  I refer to the two registers as the Stage and preStage registers.  The next sub-sequence stage is set up using the ST1, ST2 and DVST control pulses.  These pulses set the preStage register and during TP12 the preStage register is moved the Stage register using the RSTSTG pulse.  

The divide is unique in that it uses the STAGE pulse to increment to the next stage after TP3.  The sequence of stages for the divide instruction is not sequentially numeric.  It uses a simple routine that implements an inverted end-around carry.  The best way to show this is visually.  To increment the stage number the bits are shifted left one bit with the end around carry being inverted.  This is ingenious because it avoids stage #2 which is reserved for the STD2 sub-sequence, it provides the required 6 sub-sequences and it is easy to implement.

Stage # | Bit Pattern
:-:|:-:
0 | 000
1 | 001 
3 | 011
7 | 111
6 | 110
4 | 100

The other interesting aspect of this is that it would normally take six memory cycles to implement the six stages.  This was modified such that the DV0 sub-sequence only runs for three timing pulses before the DVST control pulse switches to the next sub-sequence.  The next sub-sequence then runs from TP4 through TP12 and then TP1 through TP3.  At the end DV4 only has TP4 through TP12 defined.  This allows the divide instruction to only take five memory cycles. 
 
The branching register consists of two bits that are set by five test control pulses; TSGU, TSGN, TSGN2, TOV and TPZG.  These use simple gate logic to decide if the two branch values should be set.  The following equations show how BR1 and BR2 are set.  The variables U16, L15 and WB15 indicate the values of those register's bits.

> BR1 = (TSGU * U16) + (TL15 * L15) + (TSGN * WB15) + (TOV * WB16)

> BR2 = (TSGN2 * WB15) + (TOV * WB15) + (TPZG * GMZ) + (TMZ * WBMZ)

The Sequence Generator decodes the sub-sequence using the opcode, quarter code, channel bit and stage values.  To simplify the logic, these are stored in a single EPROM.  A number of these sub-sequence values are used throughout the computer to drive logic based on which sub-sequence is running.  Some of these values are combined to determine when other internal control pulses should be asserted.  The 10-bit input “address” to the EPROM is as follows:  EOOOQQCSSS where E = the EXTEND bit, OOO =  the 3 bit opcode, QQ = the 2 bit quarter code, C = the channel bit and SSS = the 3 bit stage.  The output of the EPROM is a 6-bit number representing the subsequence number defined in the design section.   

The instruction decoding address depends on the “don't care” bits of the instruction table shown in the design section being zeroed.  The table below lists the bits based on the opcode groups.  In code this is an if, else if, else if, else construct.

Index | EXT | SQ5 | SQ4 | SQ3 | SQ2 | SQ1 | SQ0 | STG3 | STG2 | STG1
------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:
Stage = 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | STG3 | STG2 | STG1
Order = 010  | EXT | SQ5 | SQ4 | SQ3 | SQ2 | SQ1 | SQ0 | STG3 | STG2 | STG1
Order = 1, 2, 5, 011, 012, 016 | EXT | SQ5 | SQ4 | SQ3 | SQ2 | SQ1 | 0 | STG3 | STG2 | STG1
Else | EXT | SQ5 | SQ4 | SQ3 | 0 | 0 | 0 | STG3 | STG2 | STG1

The resulting logic is as follows:

The three Stage bits are always the stage value.

The EXT, SQ5, SQ4 & SQ3 bits are their normal values unless the Stage value is 2, then the bits are zeroed.

The SQ0 bit is zero unless the Order code is octal 10.

The SQ1 and SQ2 bits are their true values if the Order code is octal 1, 2, 5, 10, 11, 12 or 16.  This last equation is the only one that is not simplistic.  If the bits are placed in a truth table (see below) are the values that produce a true, then the following equation is derived.  As before, the NOT value is shown as an underline versus an over bar.  The NOR is represented as a ||.

Value | A B C D
------|-----
   1 | 0 0 0 1
   2 | 0 0 1 0
   5 | 0 1 0 1
   9 | 1 0 0 1
  10 | 1 0 1 0
  14 | 1 1 1 0

> Result = (!A !C D) + (!B !C D) + (!B C !D) + (A C !D)  =  (!C !D) || (C D) || (!A B !D) || (A B !C)

Sheet CTL_SEQ_CTL has logic that implements the “if” statements of CPM-C.  The naming convention is based on the timing pulse the “if” statement is associated with, such as DOTP1 is the “if” construct for timing pulse 1.  The “if” statements are shown below.

> TP1 = if (EXTEND == 1 & STG != 2 & !NDX0 & !NDX1 & !NDXX0 & !NDXX1 &
                !DCA0 & !DCS0 & !DV0 & !DV1 & !DV3 & !DV7 & !MP0 & !MP1 & !RUPT0)

> TP4 = if (GTR_7 & !GTR_1777 & !DV3 & !DV7 & !DV6 & !DV4)

> TP6 = if (GTR_1777 & !DV3 & !DV7 & !DV6 & !DV4)

> TP7 = if (WG & GTR_7 & !GTR_1777 & !TCF0 & !WE)

> TP10 = if (GTR_7 & !GTR_1777 & !TCF0 & !TC0 & STG != 2 & !BZF0 & !NDX1 & !MP1 &
                  !MP3 & !RSM3 & !DV0 & !DV1 & !DV3 & !DV4 & !DV6 & !DV7 & !READ0 & !WRITE0 &
                  !RAND0 & !WAND0 & !ROR0 & !WOR0 & !RXOR0 & !DXCH0 & !DXCH1 & !NDXX1)

> TP12 = if (!DV0 & !DV1 & !DV3 & !DV7 & !DV6)