The J connectors contain the computer connections related to bus data and control pulses.  They are designed in such a way that the three rear sub-system boards are interchangeable.  This is due to the fact that the “board under test” is in the rear and is easily accessible.  This is accomplished by having a connector for each of the slot's ribbon cables on the backplane even though they may not be used by that specific board.  These connectors are located on the top of the boards.  Only two of the ribbon cables extend to the DISP board.  These are located on the side of the boards.  

The following table is as summary of the connectors, how many pins, the purpose, the boards requiring the connection and the spares.

Label | Pins | Purpose | Boards | Spare Pins
------|:-:|-----|-----|:-:
J100 | 40 | Control Pulses | CTL, PROC, MEM  | 0
J101 | 16 | Write Bus | CTL, PROC, MEM, DISP  | 0
J102 | 20 | Control Pulses | CTL, PROC  | 0
J103 | 16 | Control Pulses | I/O, CTL  | 8
J104 | 20 | Channel Bus, Control Pulses | I/O, PROC, MEM, DISP, CTL  | 2
J105 | 20 | LG Bus, Control Pulses | PROC, MEM  | 2
J106 | 40 | Control Pulses | CTL, MEM  | 1
J107 | 16 | Address, Control Pulses | CTL, MEM  | 5

The following lists each ribbon cable and its pin assignments.    

J100: (40 pins) CTL, PROC, MEM 

Pin | Signal | Full Name
:-:|----|----	
1 | WCH | Write Channel bus
2 | RCH | Read Channel bus
3 | F10X | F10 Scaler Oneshot timeout (1 = active)
4 | L2GD | Direct write L to G
5 | G2LS | Direct write G to L
6 | WQC | Write Q to Channel bus
7 | RQC | Read Channel bus to Q
8 | A2X | Direct  write A to X
9 | WZ | Write to Z Reg.
10 | WYD | Write Y Reg to Write Bus shifted right 1 bit
11 | WY | Write to Y Reg.
12 | WY12 | Write 12 bits to Y Reg.
13 | WQ | Write to Q Reg.
14 | CLXC | Clear X reg if BR1 = 0
15 | WLC | Write L to Channel bus
16 | RLC | Read L to Channel bus
17 | WL | Write to L Reg.
18 | WB | Write to B Reg.
19 | WALS | Write to A & L Reg.
20 | WA | Write to A Reg.
21 | L16 | Write Octal 100000 to L
22 | B15X | Set bit 15 of X reg to 1
23 | R15 | Octal 15 to Write Bus
24 | RB1 | Octal 1 to Write Bus
25 | R6 | Octal 6 to Write Bus
26 | R1C | Octal 1 (1's Comp) to Write Bus
27 | RB2 | Octal 2 to Write Bus
28 | RZ | Read Z Reg.
29 | RU | Read U Reg.
30 | Z16 | Set bit 16 of Z register
31 | NEACON | Inhibit end-around carry
32 | Z15 | Set bit 15 of Z register
33 | RQ | Read Q Reg.
34 | RL | Read L Reg.
35 | RC | Read C Reg.
36 | GENRST | Reset the system
37 | RB | Read B Reg.
38 | RA | Read A Reg.
39 | RSTRT | Octal 4000 to Write Bus
40 | CI | Set Carry In 

J101: (16 pins) Write Bus  

