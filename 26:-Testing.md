**DSKY:** The DSKY is tested one board at a time and then a combination of boards.  

Front Board:  This test involves applying appropriate voltage to pins to light each LED segment and indicator.  The keyboard is tested using a voltage meter.

Middle Board:  This board is tested driving the input from an Arduino and then using a logic analyzer to analyze the results.  The ICM7218 chips require a specific sequence of pulses.  

Front/Middle Boards:  The two boards are now tested together using the same Arduino program.  The output is verified on the display.  

Back Board: This is the most complicated board. 

Combined Test:  There are three sections to test: keyboard input, indicator output and display output.  All three are tested using the Raspberry Pi as this configuration has a 26 pin configuration.  One program is used to execute all the various tests.

* Keyboard Input:  Set program to read input and press buttons.  Verify program code.

* Indicator Output: Run program to test indicators.  Verify each indicator lights.

* Display Output: Run display test and then operational test.  Verify display patterns.

The DSKY was initially tested using hand manipulated wires.  Then a more sophisticated way to test was developed using both a Raspberry Pi and Arduino.  The Raspberry Pi requires a simple board to convert the CMOS voltage level (3.3 volts) of the Raspberry Pi to the 5 volts required by the TTL chips.  The schematic for this board is in the DSKY schematics and the code is located under DSKY Test.

![DSKY Test Setup 1](DskyTestSetup.jpg)

![DSKY Test Setup 2](DskyTestSetup2.jpg)

![DSKY Test](DSKYUnderTest.jpg)

------

**Main Computer:** The testing of the main computer is the same as the testing of the software simulator.  You start with the first instruction and get it to work at the timing pulse level.  As each new instruction is encountered, a few more control pulses are encountered.  

When testing the simulator I started right in with the Luminary 099 program.  For the hardware a basic program needs to be written to start testing instructions of my choosing.  For the following commands, as commands are added, only new control pulses are shown.  This way as instructions are added, they become easier to test.  Notice that I included the CPM-C control pulses which are the memory cycle pulses that can occur with each sub-sequence.

1. CPM-C: Memory Cycle Pulses: GENRST, NISQ, RSTRT, WZ, WTS, DCDSUB, SBWG, WE, WPCTR, RB, WSQ, CLISQ
2. CA K: Clear and Add K: Place c(K) into A:  RSC, WG, RG, WB, RZ, WS, ST2, WA
3. STD2: Second sub-sequence of many instructions: WY12, CI, RU, RAD
4. TS E: Transfer to Storage E: Place c(A) into E: RL10BB, RA, TOV, RB1, R1C, WSC
5. TC K: Transfer Control: WQ
6. TCF K: Transfer Control to F: None
7. XCH E: Exchange A and E: Exchange c(A) with c(E): None

Once these are implemented, the following instructions need to be implemented.  These are broken into sub-categories; basic, branching, channel, internal and complex.  Notice that DCS, SU, MSU, AUG, DIM, MP and DV along with CYL, CYR, SR & EDOP are tested using the test program.  The other instructions need to be tested by expanding the basic test program mentioned above.  

Basic:

1. CS K: Clear and Subtract K: Store complimented c(K) into A: RC
2. LXCH E: Exchange L and E: Exchange c(L) with c(E): RL, WL
3. QXCH E: Exchange Q and E: Exchange c(Q) with c(E): RQ
4. DXCH E: Double Exchange A and E: Exchange c(A, L) with c(E, E+1): MONEX, ST1
5. AD K: Add: Adds c(K) to c(A), results in A: WY, A2X
6. ADS E: Add to Storage E: Adds c(A) to c(E), results in E: TMZ
7. INCR E: Increment E: Add 1 to c(E), results in c(E): TSGN, TPZG, PONEX, WOVR
8. MASK K: Mask with K: AND c(A) with c(K), results in A: None
9. DCA K: Double Clear and Add K: Enter c(K, K+1) into A and L: None
10. DAS E: Double Add to Storage E: Adds c(A, L) to c(E, E+1), results in E, E+1: None

Branch:

11. CCS E: Count, Compare and Skip on E: Branch according to c(E) and store c(E) – 1 into A: PTWOX
12. NDX E: Index next basic instruction with E: Add c(E) to c(I+1) and take sum as next instruction: TRSM
13. NDXX K: Index next extra-code instruction with K: Add c(K) to c(I+2) and take sum as next instruction: EXT 
14. BZF F: Branch on zero to Fixed F: Branch based on c(A) value: None 
15. BZMF F: Branch on zero or minus to Fixed F: Branch based on c(A) value: None

Channel:

16. READ H: Read H: Enter c(H) into A: RCH
17. WRITE H: Write H: Enter c(A) into H: WCH
18. RAND H: Read and AND H: AND c(A) and c(H), results in A: None
19. WAND H: Write and AND H: AND c(A) and c(H), results in A and H: None
20. ROR H: Read and OR H: OR c(A) and c(H), results in A: None
21. WOR H: Write and OR H: OR c(A) and c(H), results in A and H: None
22. RXOR H: Read and XOR H: XOR c(A) and c(H), results in A: None
Internal:
23. RSM: Resume Interrupted Program: R15
24. RUPT: Interrupt Executing Program: IRQ, INTR, RPT, INHINT, RB2, RRPA, KRPT
25. RELINT (TC 3): Release Inhibit Interrupts: Resume interrupts: 
26. INHINT (TC 4): Inhibit Interrupts: Prevent interrupts from occurring: 
27. EXTEND (TC 6): Set SQ-EXT to use extended instructions: 
28. PINC: Plus Increment: Increment: WOVR

Complex:

29. CYL: Cycle Left: Rotate value left one bit and store in 0022:  None
30. CYR: Cycle Right: Rotate value right one bit and store in 0020:  None
31. SR: Shift Right: Shift value rigth one bit and store in 0021:  None
32. EDOP: Edit Operator: Shift 7 places right and store in 0023:  None
33. DCS K: Double Clear and Subtract K: Enters complimented c(K, K+1) into A and L:  None
34. SU E: Subtract E: Subtract c(E) from c(A), results in A:  None
35. MSU E: Modular Subtract E: Subtract 2's compliment in c(E) from 2's compliment in c(A), results stored in A as 1's compliment: RUS
36. AUG E: Augment E: Increase magnitude of E by one: None
37. DIM E: Diminish E: Decrease magnitude of E and store results into E:  None
38. MP K: Multiply K: Multiply c(K) by c(A) results double precision in A and L: TSGN2, NEACON, NEACOF, Z16, ZIP, ZAP, TL15
39. DV E: Divide by E: Divide c(A, L) by c(E), quotient in A and remainder in L: RSTSTG, DVST, STAGE, B15X, L2GD, RB1F, CLXC, PIFL, WYD