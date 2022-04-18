The backplane is used to route all LED and switch lines between the logic boards and the display board.  There are 338 connectors (169 * 2). If a NOT gate is required for the LED to show positive logic, then that is placed on the logic board. 
  
The lines are laid out so that each of the three logic boards (CTL, MEM, PROC) do not have doubled up or overlapping pins.  This way only one row of wire wrap terminals are required.  It also strengthens the connection as more pins are anchoring the boards.  The schematics use global labels to identify connections to the backplane due to the limitations of drawing real estate.  The backplane connectors are shown on the interface drawings as single row connectors.  The largest connector is 40 pins so multiple 40 pin connectors are required.  The global labels on the hardware diagrams are numbered as per the list below.  

The pin layouts identify two rows; A & B.  The purpose column identifies the subsystem-module purpose with the number of connections in parenthesis.  Note: The register and memory switch LSBs are the lower number, the higher number is the MSB.  There are two unused pins every 25 pins due to the space required for the backplane ribbon cable connectors.  The following tables shows the pin assignments.

**Row A:**

Pin # | Purpose	
-----|-----				
1-16 | MEM-EFM: Memory Bus (1-16)
17-25 | MEM-ADR: S Monitor Bus (1-9)
26-27 | Unusable
28-30 | MEM-ADR: S Monitor Bus (10-12)
31-39 | MEM-ADR: Bank Monitor (9)
40-52 | MEM-ADR: Address Bus (1-13)
53-54 | Unusable
55-57 | MEM-ADR: Address Bus (14-16)
58 | MEM-MBF: EQU3
59 | MEM-MBF: EQU4
60 | MEM-MBF: EQU6
61 | MEM-ADR: EQU17
62 | MEM-ADR: GTR7
63 | MEM-ADR: GTR1777
64 | MEM-MBF: GMZ
65 | MEM-CTR: INC TIME1 (1)
66 | MEM-CTR: INC TIME2 (1)
67 | MEM-CTR: INC TIME3 (1)
68 | MEM-CTR: INC TIME4 (1)
69 | MEM-ADR: Examine Memory Pushbutton (1)
70 | MEM-ADR: Examine Next Pushbutton (1)
71 | MEM-EFM: Read/Write Switch (1)
72 | MEM-ADR: AGC/Manual Switch (1)
73 | MEM-ADR: Clear Parity Pushbutton (1)
74 | MEM-EFM: Load Memory Pushbutton (1)
75 | MEM-INT: RUPT3 Switch (1)
76 | MEM-INT: RUPT4 Switch (1)
77 | MEM-INT: RUPT5 Switch (1)
78 | MEM-PAR: PR_1-15 (1)
79 | CTL-MON: SA (1)
80-81 | Unusable
82-97 | MEM-MBF: G Monitor Bus (1-16)
98-106 | MEM-ADR: Memory Switches (1-9)
107-108 | Unusable
109-115 | MEM-ADR: Memory Switches (10-16)
116 | CTL-MON: BPEN (1)
117 | CTL-CLK: Clock Control: 1 MHz / Slow (1)
118 | CTL-TPG: IBPEN (1)
119 | CTL-CLK: CLK1 (1)
120 | CTL-TPG: CBPEN (1)
121 | CTL-MON: RUN – Exec. Mode (Run/Step) (1)
122 | CTL-MON: INST – Exec. Control (Instruction/Sequence) (1)
123 | CTL-MON: FLCK – Clock Mode (Run/Step) (1)
124 | CTL-MON: Master Reset Switch (1)
125 | CTL-MON: STEP – Exec. Step (1)
126 | CTL-MON: MCLK – Clock Step (1)
127 | CTL-MON: GENRST - Master Reset (1)
128 | CTL-MON: Scalar Enable (1)
129-133 | CTL-SEQ-SEQB: SQ(0-5) (1-5)
134-135 | Unusable
136 | CTL-SEQ-SEQB: SQ(0-5) (6)
137 | CTL-SEQ-SEQB: SNI (1)
138-140 | CTL-SEQ-SEQA: PRE-STG(1-3) (3)
141-143 | CTL-SEQ-SEQA: STG(1-3) (3)
144 | CTL-SEQ-SEQA: BR1 (1)
145 | CTL-SEQ-SEQA: BR2 (1)
146-151 | CTL-SEQ_DCD: Sub-Sequence Bus (6)
152-160 | CTL-TPG: TPG Decoded State (1-9)
161-162 | Unusable
163-169 | CTL-TPG: TPG Decoded State (10-16)

**Row B:**

Pin # | Purpose
-----|-----
1-16 | PROC-ALU: X Monitor Bus (16)
17-25 | PROC-ALU: Y Monitor Bus (1-9)
26-27 | Unusable
28-34 | PROC-ALU: Y Monitor Bus (10-16)
35-50 | PROC-ALU: B Monitor Bus (16)
51-52 | PROC-ALU: U Monitor Bus (1-2)
53-54 | Unusable
55-68 | PROC-ALU: U Monitor Bus (3-16)
69-79 | PROC-CRG: A Monitor Bus (1-11)
80-81 | Unusable
82-86 | PROC-CRG: A Monitor Bus (12-16)
87-102 | PROC-CRG: L Monitor Bus (16)
103 | PROC-ALU: CI (1)
104 | CTL-SCL: F10x Switch (1)
105 | CTL-SCL: F13x Switch (1)
106 | CTL-SCL: F17x Switch (1)
107-108 | Unusable
109 | CTL-CPMC: PINC (1)
110 | CTL-CLK: Clock Rate (1)
111 | CTL-SCL: F10x (1)
112 | CTL-SCL: F13x (1)
113 | CTL-SCL: F17x (1)
114-129 | PROC-CRG: Q Mon Bus (1-16)
130-133 | PROC-CRG: Z Mon Bus (1-4) – Used by MEM-ADR-ATS
134-135 | Unusable
136-147 | PROC-CRG: Z Mon Bus (5-16) – Used by MEM-ADR-ATS		
148 | MEM-PAR: PARALM (1)
149-151 | MEM-INT: Selected RUPT (3)
152-154 | MEM-INT: RUPT Latch (3)
155 | MEM-INT: IRQ (1)
156-159 | MEM-CNT: Plus In (4)
160 | MEM-CNT: Plus In Sync (1)
161-162 | Unusable
163-165 | MEM-CNT: Plus In Sync (2-4)
166-168 | MEM-CNT: Selected Counter (3)
169 | MEM-INT: INH (1)

The backplane has enough room in case another chip board is required.  No reason to "cut" myself or the ribbon cables short.  Here are pictures of the front and back of the board.

![Backplane Front](BackplaneTop.jpg)

![Backplane Rear](BackplaneBottom.jpg)
