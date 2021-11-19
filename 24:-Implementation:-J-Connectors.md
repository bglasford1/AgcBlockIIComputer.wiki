**CPU Connectors:** The J connectors contain the computer connections related to bus data and control pulses.  They are designed in such a way that the three rear sub-system boards are interchangeable.  This is due to the fact that the “board under test” is in the rear and is easily accessible.  This is accomplished by having a connector for each of the slot's ribbon cables on the backplane even though they may not be used by that specific board.  These connectors are located on the top of the boards.  Only two of the ribbon cables extend to the DISP board.  These are located on the side of the boards.  

The following table is as summary of the connectors, how many pins, the purpose, the boards requiring the connection and the spares.

Label | Pins | Purpose | Boards | Spare Pins
------|:-:|-----|-----|:-:
J100 | 40 | Control Pulses | CTL, PROC, MEM  | 0
J101 | 16 | Write Bus | CTL, PROC, MEM, DISP  | 0
J102 | 20 | Control Pulses | CTL, PROC  | 0
J103 | 16 | Control Pulses | DSKY, CTL  | 8
J104 | 20 | Channel Bus, Control Pulses | DSKY, PROC, MEM, DISP, CTL  | 2
J105 | 20 | LG Bus, Control Pulses | PROC, MEM  | 2
J106 | 40 | Control Pulses | CTL, MEM  | 1
J107 | 16 | Address, Control Pulses | CTL, MEM  | 5

The following lists each ribbon cable and its pin assignments.    

**J100:** (40 pins) CTL, PROC, MEM 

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

**J101:** (16 pins) Write Bus  

Pin | Signal | Full Name
:-:|----|----		
1 | W1 | Write Bus bit 1
2 | W2 | Write Bus bit 2
3 | W3 | Write Bus bit 3
4 | W4 | Write Bus bit 4
5 | W5 | Write Bus bit 5
6 | W6 | Write Bus bit 6
7 | W7 | Write Bus bit 7
8 | W8 | Write Bus bit 8
9 | W9 | Write Bus bit 9
10 | W10 | Write Bus bit 10
11 | W11 | Write Bus bit 11
12 | W12 | Write Bus bit 12
13 | W13 | Write Bus bit 13
14 | W14 | Write Bus bit 14
15 | W15 | Write Bus bit 15
16 | W16 | Write Bus bit 16

**J102:** (20 pins) CTL, PROC

Pin | Signal | Full Name
:-:|----|----		
1 | RUS | Read U reg with sign bit
2 | PONEX | Clear X reg and set bit 0 to one
3 | PTWOX | Clear X reg and set bit 1 to two
4 | MONEX | Set X reg to minus 1
5 | PIFL | Prevent end-around carry on X reg if L bit 1 is set
6 | NEACOF | Clear prohibit end-around carry
7 | READ0 | Read channel bus
8 | RAND0 | Read channel bus, AND with A reg 
9 | ROR0 | Read channel bus, OR with A reg 
10 | RXOR0 | Read channel bus, XOR with A reg 
11 | WRITE0 | Write to channel bus
12 | WAND0 | Write to channel bus, AND with A reg 
13 | WOR0 | Write to channel bus, OR with A reg 
14 | RL10BB | Read ten bits of L
15 | U16 | U reg bit 16 value
16 | L15 | L reg bit 15 value
17 | CLK1 | Clock 1 (normally low)
18 | CLK2 | Clock 2 (normally low)
19 | L1 | L reg bit 1 value
20 | runPINC | The PINC sub-sequence should run

**J103:** (16 pins) CTL, DSKY     
 
Pin | Signal | Full Name
:-:|----|----		
1 | CLK1 | Clock 1 Pulse
2 | CLK2 | Clock 2 Pulse
3 | GENRST | General Reset
4 | STBY | Standby (0 = AGC in STBY state)
5 | KBD1 | Read from Channel 15 (Keyboard)
6 | DISP | Write to Channel 10 (Display)
7 | INDC | Write to Channel 11 (Indicators)
8 | PROG | Standby Allowed (PRO Key)
9 | RPRO | Read PRO Key
10 | CLK3 | Clock 3 Pulse
11-16 | Spare

**J104:** (20 pins) PROC, DSKY, MEM, DISP, CTL  
  
Pin | Signal | Full Name
:-:|----|----		
1 | CH1 | Channel Bus bit 1
2 | CH2 | Channel Bus bit 2
3 | CH3 | Channel Bus bit 3
4 | CH4 | Channel Bus bit 4
5 | CH5 | Channel Bus bit 5
6 | CH6 | Channel Bus bit 6
7 | CH7 | Channel Bus bit 7
8 | CH8 | Channel Bus bit 8
9 | CH9 | Channel Bus bit 9
10 | CH10 | Channel Bus bit 10
11 | CH11 | Channel Bus bit 11
12 | CH12 | Channel Bus bit 12
13 | CH13 | Channel Bus bit 13
14 | CH14 | Channel Bus bit 14
15 | CH15 | Channel Bus bit 15
16 | KB_STR | Keyboard Strobe (Key pressed) (to KEYRUPT)
17 | PARALM | Parity Alarm	Routed from MEM via J105
18 | L2 | L reg bit 2 value
19-20 | Spare

**J105:** (20 pins) MEM, PROC  
     
Pin | Signal | Full Name
:-:|----|----		
1 | LG1 | L to G Bus bit 1
2 | LG2 | L to G Bus bit 2
3 | LG3 | L to G Bus bit 3
4 | LG4 | L to G Bus bit 4
5 | LG5 | L to G Bus bit 5
6 | LG6 | L to G Bus bit 6
7 | LG7 | L to G Bus bit 7
8 | LG8 | L to G Bus bit 8
9 | LG9 | L to G Bus bit 9
10 | LG10 | L to G Bus bit 10
11 | LG11 | L to G Bus bit 11
12 | LG12 | L to G Bus bit 12
13 | LG13 | L to G Bus bit 13
14 | LG14 | L to G Bus bit 14
15 | LG15 | L to G Bus bit 15
16 | LG16 | L to G Bus bit 16
17 | G1 | G Reg bit 1
18 | G16 | G Reg bit 16
19-20 | Spare

**J106:** (40 pins) CTL, MEM   

Pin | Signal | Full Name
:-:|----|----		
1 | WE | Write to Memory 
2 | SBWG | Write Memory to G Reg.
3 | GENRST | General Reset
4 | W23 | Write to SL 
5 | W22 | Write to CYL
6 | W21 | Write to SR
7 | W20 | Write to CYR
8 | RSB | Read Super-bit
9 | RRPA | Read RUPT Address		
10 | WS | Write to S Reg.
11 | REB | Read Erasable Bank 
12 | RFB | Read Fixed Bank
13 | WG | Write to G Reg, no reset
14 | RG | Read G Reg.
15 | CLK1 | Clock 1 Pulse
16 | MCRO | Special Multiply pulse
17 | Spare
18 | RPT | Read RUPT Opcode		
19 | KRPT | Knockdown RUPT Priority		
20 | CLK2 | Clock 2 Pulse
21 | RBBK | Read Both Banks
22 | WEB | Write to Erasable Bank
23 | WFB | Write to Fixed Bank
24 | WBB | Write to Both Banks
25 | WTS | Move data from pre-S to S registers.
26 | WSB | Write the Super-bank bit
27 | CLRP | Clear RPCell		
28 | IRQ | Interrupt Request		
29 | INHINT | Set INHINT	
30 | RELINT | Clear INHINT		
31 | WPCTR | Write Priority Counter Sequence		
32 | RSCT | Read Counter Address		
33 | WOVR | Write Overflow 		
34 | EQU3 | Address is Octal 3
35 | EQU4 | Address is Octal 4
36 | EQU6 | Address is Octal 6
37 | GMZ | G Reg is all zeros25-31	Spare
38 | GTR1777 | Address > 01777M
39 | GTR7 | Address > 07
40 | EQU17 | Address = 017 

**J107:** (16 pins) MEM, CTL

Pin | Signal | Full Name
:-:|----|----		
1 | AD1 | Address bit 1
2 | AD2 | Address bit 2
3 | AD3 | Address bit 3
4 | AD4 | Address bit 4
5 | AD5 | Address bit 5
6 | AD6 | Address bit 6
7 | AD7 | Address bit 7
8-12 | Spare (5)
13 | ISBP | The breakpoint address been reached
14 | GETBP | Determine if breakpoint has been reached
15 | ISRUPT | Is an interrupt pending?
16 | runPINC | Run the PINC sub-sequence

**DSKY Connectors:** The three DSKY boards require interconnections.  Given the number of pins required, this board set requires two 40-pin connectors, two 16-pin connectors and one 10-pin connector.  The board rows are 47 pins wide so there is plenty of room for the two 40-pin connectors edge mounted across the top.  The first connector (J300) contains pins 1-40.  The second connector (J301) contains pins 41-80.  The third connector (J302) contains pins 81-96.  The fourth connector (J303) contains pins 100-115.  The fifth connector (J304) contains pins 116-125. There is also a need for power connectors between the boards so they can be separated.  

The boards are numbered to ease the decoding.  Board #1 is the front board with the keys and display.  Board #2 is the middle board with all the display transistors.  Board #3 is the main chip board.  To better understand this, the first table is a summary of what connectors go between which boards.  This is followed by the detailed pin assignments.

Connector | From | To | Pins | Spares | Pin Range | Purpose
-----|----|----|-----|-----|-----|-----
J300 | Board #1 | Board #3 | 40 | 2 | 0-40 | Keyboard/Indicators/Sign Drivers
J301 | Board #1 | Board #2 | 40 | 0 | 41-80 | LED Bank Digits/LED Digit Activate
J302 | Board #1 | Board #2 | 10 | 1 | 81-90 | LED Digit Activate
J303 | Board #2 | Board #3 | 16 | 0 | 100-115 | Transistor Drivers 
J304 | Board #2 | Board #3 | 10 | 3 | 116-125 | Digit Enables


Pin | Group | Signal
:-:|----|----		
1 | Keyboard | 0 Key
2 | Keyboard | 1 Key
3 | Keyboard | 2 Key
4 | Keyboard | 3 Key
5 | Keyboard | 4 Key
6 | Keyboard | 5 Key 
7 | Keyboard | 6 Key 
8 | Keyboard | 7 Key 
9 | Keyboard | 8 Key 
10 | Keyboard | 9 Key 
11 | Keyboard | VERB Key 
12 | Keyboard | ERR RST Key 
13 | Keyboard | KEY RLSE Key 
14 | Keyboard | PLUS Key 
15 | Keyboard | MINUS Key 
16 | Keyboard | ENTER Key 
17 | Keyboard | CLEAR Key 
18 | Keyboard | NOUN Key 
19 | Keyboard | PROC Key 
20 | Spare
21 | Indicators | Restart   
22 | Indicators | Computer Activity
23 | Indicators | KEY REL 
24 | Indicators | OPR ERR
25 | Indicators | STBY
26 | Indicators | Uplink Activity
27 | Indicators | TEMP 
28 | Indicators | VEL
29 | Indicators | NO ATT
30 | Indicators | ALT
31 | Indicators | Gimbal Lock
32 | Indicators | Tracker
33 | Indicators | Prog
34 | Spare
35 | Sign Signals | +R3S
36 | Sign Signals | -R3S
37 | Sign Signals | +R2S
38 | Sign Signals | -R2S
39 | Sign Signals | +R1S
40 | Sign Signals | -R1S
41 | LED Bank Digits | BAH1
42 | LED Bank Digits | BAH2
43 | LED Bank Digits | BAH3
44 | LED Bank Digits | BAH4
45 | LED Bank Digits | BAH5
46 | LED Bank Digits | BAH6
47 | LED Bank Digits | BAH7
48 | LED Bank Digits | BAL1
49 | LED Bank Digits | BAL2
50 | LED Bank Digits | BAL3
51 | LED Bank Digits | BAL4
52 | LED Bank Digits | BAL5
53 | LED Bank Digits | BAL6
54 | LED Bank Digits | BAL7
55 | LED Bank Digits | BBH1
56 | LED Bank Digits | BBH2
57 | LED Bank Digits | BBH3
58 | LED Bank Digits | BBH4
59 | LED Bank Digits | BBH5
60 | LED Bank Digits | BBH6
61 | LED Bank Digits | BBH7
62 | LED Bank Digits | BBL1
63 | LED Bank Digits | BBL2
64 | LED Bank Digits | BBL3
65 | LED Bank Digits | BBL4
66 | LED Bank Digits | BBL5
67 | LED Bank Digits | BBL6
68 | LED Bank Digits | BBL7
69 | LED Digit Activate | DDA1
70 | LED Digit Activate | DDA11
71 | LED Digit Activate | DDA2
72 | LED Digit Activate | DDA12
73 | LED Digit Activate | DDA3
74 | LED Digit Activate | DDA13
75 | LED Digit Activate | DDA14
76 | LED Digit Activate | DDA5
77 | LED Digit Activate | DDA15
78 | LED Digit Activate | DDA6
79 | LED Digit Activate | DDA16
80 | LED Digit Activate | DDB1
81 | LED Digit Activate | DDB11
82 | LED Digit Activate | DDB2
83 | LED Digit Activate | DDB12
84 | LED Digit Activate | DDB3
85 | LED Digit Activate | DDB13
86 | LED Digit Activate | DDB4
87 | LED Digit Activate | DDB14
88 | LED Digit Activate | DDB5
89 | LED Digit Activate | DDB15
90 | Spare
100 | Transistor Driver | OUTA1
101 | Transistor Driver | OUTA2
102 | Transistor Driver | OUTA3
103 | Transistor Driver | OUTA4
104 | Transistor Driver | OUTA5
105 | Transistor Driver | OUTA6
106 | Transistor Driver | OUTA7
107 | Transistor Driver | OUTA8
108 | Transistor Driver | OUTB1
109 | Transistor Driver | OUTB2
110 | Transistor Driver | OUTB3
111 | Transistor Driver | OUTB4
112 | Transistor Driver | OUTB5
113 | Transistor Driver | OUTB6
114 | Transistor Driver | OUTB7
115 | Transistor Driver | OUTB8
116 | Digital Enable | DE1
117 | Digital Enable | DE2
118 | Digital Enable | DE3
119 | Digital Enable | DE4
120 | Digital Enable | DE5
121 | Digital Enable | DE6
122 | Digital Enable | FLASH
123-125 | Spare
