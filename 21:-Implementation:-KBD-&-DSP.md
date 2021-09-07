**Keyboard:** This module implements 19 switches.  These switches are converted into a keyboard code using gate logic that is stored in the Channel 15 register.  The keyboard codes, their meaning are defined in the following table.

Key | A | B | C | D | E | ID
----|:-:|:-:|:-:|:-:|:-:|:-:
1 | 0 | 0 | 0 | 0 | 1 | 1
2 | 0 | 0 | 0 | 1 | 0 | 2
3 | 0 | 0 | 0 | 1 | 1 | 3
4 | 0 | 0 | 1 | 0 | 0 | 4
5 | 0 | 0 | 1 | 0 | 1 | 5
6 | 0 | 0 | 1 | 1 | 0 | 6
7 | 0 | 0 | 1 | 1 | 1 | 7
8 | 0 | 1 | 0 | 0 | 0 | 8
9 | 0 | 1 | 0 | 0 | 1 | 9
0 | 1 | 0 | 0 | 0 | 0 | 0
Verb | 1 | 0 | 0 | 0 | 1 | a
Reset | 1 | 0 | 0 | 1 | 0 | b
Key Rel | 1 | 1 | 0 | 0 | 1 | c
"+" | 1 | 1 | 0 | 1 | 0 | d
"-" | 1 | 1 | 0 | 1 | 1 | e
Enter | 1 | 1 | 1 | 0 | 0 | f
Clear | 1 | 1 | 1 | 1 | 0 | g
Noun | 1 | 1 | 1 | 1 | 1 | h

The keys are pushbuttons that are normally high.  A keypress presents a zero to the logic equations.  Negative logic presents the easiest solution.  All the lines of interest are normally 1.  The logic for each of the five code bits is looking for a key to go low.  The logic equations utilize 3 and 4 input NAND gates along with 2 and 3 input NOR gates.  The results is NOTed.  The equations are as follows.

> A = (a * b * c * d) + (e * 0) + (f * g * h) 

> B = (8 * 9 * c * d) + e + (f * g * h)

> C = (4 * 5 * 6 * 7) + (f * g * h)

> D = (2 * 3 * 6 * 7) + (b * d * e * g) + h

> E = (1 * 3 * 5 * 7) + (9 * a * c * e) + h

Notice that some of the portions of the equations are the same.  For instance, A, B and C both have the (f * g * h) portion. 

**Display:** This module implements the Channel 10 and 11 registers.  Channel 10 is used to write data to the 7-segment LEDs two LEDs at a time.  Channel 11 is used to light various indicators.  Eight indicator are controlled using Channel 11.  Another eight are controlled using Channel 10 with a specific relay word.  Most of the display logic decodes the Channel 10 value which is defined in the design section above.
  
RLYWD | DSPC | DSPH | DSPL
-----|-----|-----|-----
1011 | 11 | n/a | Prog1 | Prog2
1010 | 10 | Flash | Verb1 | Verb2
1001 | 9 | n/a | Noun1 | Noun2
1000 | 8 | UPACT | n/a | R1D1
0111 | 7 | +R1S | R1D2 | R1D3
0110 | 6 | -R1S | R1D4 | R1D5
0101 | 5 | +R2S | R2D1 | R2D2
0100 | 4 | -R2S | R2D3 | R2D4
0011 | 3 | n/a | R2D5 | R3D1
0010 | 2 | +R3S | R3D2 | R3D3
0001 | 1 | -R3S | R3D4 | R3D5
0000 | 0 | (inactive state)
1100 | 12 | Lights various | indicator lights

To reduce the chip count, a LED display driver decoder will be used, the ICM7228 chip.  The ICM7228CIPIZ version is being used because it can access its internal RAM randomly whereas the other versions use serial access.  This is a common anode driver chip.  Note that there are two modes, Hexadecimal and Code B.  Code B is being used because this includes the '-' and blank characters.  To set the chip to Code B, the Mode pin (9) should float.  

The ICM7228 chip can drive 8 LEDs, therefore 3 chips are required.  For each relay word shown below, one of the driver chips needs to drive each of the three display LEDs.  In other words, a single driver chip cannot simultaneously drive two LEDs, therefore the assignments need to be carefully assigned.  The table below shows the assignments.  An 'X' shows which chip the LED is assigned to and the address is the address for that chip.  The assignments were carefully chosen so that chip #2 always displays a high order word and chip #3 always displays a low order word.  This simplifies the circuitry.  The table also shows the relay word number (R#) and the LED assignment (DPSC, DSPH or DSPL).  

LED | Word | R# | C1 | C2 | C3 | Addr
----|:-:|:-:|:-:|:-:|:-:|----
+R1S | C | 7 | X |  |  | 0
-R1S | C | 6 | X |  |  | 0
R1D1 | L | 8 | X |  |  | 1
R1D2 | H | 7 |  | X |  | 0
R1D3 | L | 7 |  |  | X | 0
R1D4 | H | 6 |  | X |  | 1
R1D5 | L | 6 |  |  | X | 1
+R2S | C | 5 | X |  |  | 2
-R2S | C | 4 | X |  |  | 2
R2D1 | H | 5 |  | X |  | 2
R2D2 | L | 5 |  |  | X | 2
R2D3 | H | 4 |  | X |  | 3
R2D4 | L | 4 |  |  | X | 3
R2D5 | H | 3 | X |  |  | 3
+R3S | C | 2 | X |  |  | 4
-R3S | C | 1 | X |  |  | 4
R3D1 | L | 3 |  |  | X | 4
R3D2 | H | 2 |  | X |  | 4
R3D3 | L | 2 |  |  | X | 5
R3D4 | H | 1 |  | X |  | 5
R3D5 | L | 1 |  |  | X | 6
MD1 | H | 11 | X |  |  | 5
MD2 | L | 11 |  |  | X | 7
VD1 | H | 10 |  | X |  | 6
VD2 | L | 10 | X |  |  | 6
ND1 | H | 9 |  | X |  | 7
ND2 | L | 9 | X |  |  | 7

The 7-segment LEDs and their names are laid out as follows on the DSKY.

. | . | . | . | . | .
----|----|----|----|----|----
 | | | | | MD1  | MD2
VD1 | VD2 | | | ND1 | ND2
R1S | R1D1 | R1D2 | R1D3 | R1D4 | R1D5
R2S | R2D1 | R2D2 | R2D3 | R2D4 | R2D5
R3S | R3D1 | R3D2 | R3D3 | R3D4 | R3D5

The 5 digit AGC value needs to be converted to a three digit address, a three digit value and whether or not the plus/minus sign should be lit.  Note that a plus sign cannot be displayed so the decimal point is used.  The following table lists the 5 digit values contained within the Channel 10 register, defining what value is to be displayed.

Digit | MSB – LSB
----|----
Blank | 00000	
0 | 10101	
1 | 00011	
2 | 11001	
3 | 11011	
4 | 01111	
5 | 11110	
6 | 11100	
7 | 10011	
8 | 11101	
9 | 11111	 

The following table shows the conversion required between the relay word and the decode chip address.  Chip 2 and 3 are straight forward.  Chip 1 is complicated.  Then address is shown as a "CBA" value with the equations for each bit shown below the table.  

Chip #1 address conversion:

LED | RWD | R# | CBA
----|----|----|----
+R1S | 0111 | 7 | 000
-R1S | 0110 | 6 | 000
R1D1 | 1000 | 8 | 001
+R2S | 0101 | 5 | 010
-R2S | 0100 | 4 | 010
R2D5 | 0100 | 3 | 011
+R3S | 0010 | 2 | 100
-R3S | 0001 | 1 | 100
R3D4 | 1011 | 1 | 101
VD2 | 1010 | 10 | 110
ND2 | 1001 | 9 | 111

Decimal Point (+):

> A = 0

> B = 5

> C = 2

Minus Sign (-):

> A = 0

> B = 4

> C = 1

Blank:

> A = 1 + 3 + 8 + 9

> B = 3 + 4 + 5 + (9 + 10)

> C = 1 + 2 + (9 + 10)

Low Digit:

> A = 8 + 9

> B = (9 + 10)

> C = (9 + 10)

High Digit:

> A = 1 + 3

> B = 3

> C = 1

Chip #2 address conversion (high addresses):

LED | RWD | R# | CBA
----|----|----|----
R1D2 | 0111 | 7 | 000
R1D4 | 0110 | 6 | 001
R2D1 | 0101 | 5 | 010
R2D3 | 0100 | 4 | 011
R3D2 | 0010 | 2 | 100
MD1 | 1011 | 11 | 101
VD1 | 1010 | 10 | 110
ND1 | 1001 | 9 | 111

High Digit:

> A = 4 + 6 + 9 + 11

> B = 4 + 5 + 10 + 11

> C = 2 + 9 + 10 + 11

Blank:

> A = 4 + 6 + 9 + 11

> B = 4 + 5 + 9 + 10

> C = 2 + 9 + 10 + 11

Chip #3 address conversion (low addresses):

LED | RWD | R# | CBA
----|----|----|----
R1D3 | 0111 | 7 | 000
R1D5 | 0110 | 6 | 001
R2D2 | 0101 | 5 | 010
R2D4 | 0100 | 4 | 011
R3D1 | 0011 | 3 | 100
R3D3 | 0010 | 2 | 101
R3D5 | 0001 | 1 | 110
MD2 | 1011 | 11 | 111

Low Digit:

> A = 2 + 4 + 6 + 11

> B = 1 + 4 + 5 + 11

> C = 1 + 2 + 3 + 11

Blank:

> A = 2 + 4 + 6

> B = 1 + 5

> C = 1 + 2 + 3

A decoder is required to convert from the 5-bit AGC code to a 4-bit hexadecimal number.  The following table shows the two formats side-by-side.

Num | AGC | Hex 
--|-----|----
0 | 10101 | 0000 
1 | 00011 | 0001
2 | 11001 | 0010
3 | 11011 | 0011
4 | 01111 | 0100 
5 | 11110 | 0101
6 | 11100 | 0110
7 | 10011 | 0111
8 | 11101 | 1000
9 | 11111 | 1001
' ' | 00000 | 1111 