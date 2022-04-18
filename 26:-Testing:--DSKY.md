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
