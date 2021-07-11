The **Monitor (MON)** module is added for debugging purposes. This corresponds to the AGC simulator GUI interface.  This module contains lots of LEDs that are connected to various registers and buses. There are also many switches that allow you to debug the system by single stepping through instructions and sub-sequences as well as stepping the clock. This functionality is not part of the original system and almost doubles the chip count, but makes debugging hardware much easier and who doesn’t like computers with flashing lights? 

The switches are heavily based on John's design. I added the ability to set breakpoints on interrupts, counter overflow and specific addresses. I also modified and upgraded the LEDs and switches from Block I to a Block II configuration.

--------

The **channel** implementation is implemented in various modules, but discussed here as one consistent concept.  The registers are contained within the module most closely related to their functionality.  For example, channel 10 which is used to output data to the display is contained within the Display module.  The common portions of the channel implementation are contained within the Central Registers module because many of the commands combine the channel data with the A register.  

In the Block I design, the input and output registers were located in the erasable memory address space.  This is a method known as memory mapped I/O.  In Block II the channels were moved to their own address space.  The L and Q registers have addresses in both address spaces.  This is so that they are able to take advantage of the OR and XOR I/O instructions.  The channels have the following octal addresses.  Note that these definitions, especially the bit definitions, are defined for Luminary 099 and Comanche 055.  The bit definitions can be expected to change from version to version.

Address | # bits | Purpose 
--------|--------|--------
1 | 16 | The L register 
2 | 16 | The Q register 
3 | 14 | High order time scaler (not implemented)
4 | 14 | Low order time scaler (not implemented)
5 | 8 | OUTPUT: PYJets: pitch and yaw RCS jets (not implemented)
6 | 8 | OUTPUT: RollJets: roll RCS jets (not implemented)
7 | 3 | Fixed memory extension bits
10 | 15 | OUTPUT: OUT0: DSKY display command
11 | 15 | OUTPUT: DSALMOUT: DSKY status lights
12 | 15 | OUTPUT: GN&C/LM radar control & LM gimbal (not implemented)
13 | 15 | OUTPUT: LM radar select, I/F mode control (not implemented)
14 | 15 | OUTPUT: counters, LM thrust & alt. meter (not implemented)
15 | 5 | INPUT: Main DSKY keyboard
16 | 7 | INPUT: CM Nav DSKY keyboard(not implemented)
30 | 15 | INPUT: GN&C and Spacecraft mode (not implemented)
31 | 15 | INPUT: Hand controllers & Spacecraft mode (not implemented)
32 | 15 | INPUT: Contains PRO key press and other unimplemented bits
33 | 15 | INPUT: CM optics, LM radar & failure mode (not implemented)
34 | 16 | OUTPUT: downlink first word (not implemented)
35 | 16 | OUTPUT: downlink second word (not implemented)
77 | 9 | INPUT: restart monitor bits (not implemented)

Only seven of the channels are implemented; two DSKY output channels (10 & 11), two DSKY input channels (15 & 32), the extension bit channel (7) and the L & Q registers (1 & 2).  Within this document, only the channels and bits that are implemented are described.  The channel bus is 15-bits in length.

The input channels 15 and 16 contain five bits that can handle up to 32 key press values.  Channel 15 is the Main DSKY and channel 16 is the Navigation DSKY.  Channel 16 for the LM has bits used for other purposes.  The following table lists the key codes, in octal, for key presses along with the purpose for some keys.  

Key Name | Value | Purpose
---------|-------|-------
No key | 00 | 
1 | 01 | 
2 | 02 | 
3 | 03 | 
4 | 04 | 
5 | 05 | 
6 | 06 | 
7 | 07 | 
8 | 10 | 
9 | 11 | 
0 | 20 | 
Verb | 21 | Used to enter a verb value.
Reset | 22 | Acknowledge and turn off error lights.
Key Rel | 31 | If Key Release light is on, computer wants control of DSKY to display important data.  Press this key to give up control.
"+" | 32 | 
"-" | 33 | 
Enter | 34 | Accept entered or supplied Noun/Verb command.
Clear | 36 | Clear command entered so far if error is made.
Noun | 37 | Used to enter a noun value.
PRO(STBY) | | Go into/out of standby mode.

Input channel 32, bit 14 indicates the PRO(STBY) key is pressed.  The logic is inverted.  0 indicates the key is pressed, 1 indicates the key is released.  The other bits are not implemented as they relate to engine control.

Output channel 11 is named DSALMOUT and drives the indicator lamps using the following bits. 
     
Bit | Purpose
----|--------
1 | Not implemented
2 | Computer Activity Lamp
3 | Uplink Activity Lamp
4 | Temp Caution Lamp
5 | Key Release Lamp
6 | Flash Verb/Noun Lamps
7 | Operator Error Lamp
8- 15 | Not implemented

Output channel 13 drives an indicator lamp and performs light and alarm test using the following bits.   
   
Bit | Purpose
----|--------
1-9 | Not implemented
10 | Test alarms and DSKY lights
11 | Enable Standby 
12-15 | Not implemented

Output channel 10 is used to drive the 7-segment displays as pairs of numbers.  Each output of the OUT0 register can drive two 7-segment numbers.  The format of the register is bits 1-5 hold the right hand digit value (DSPL), bits 6-10 hold the left hand digit value (DSPH), bit 11 indicates the verb and noun digits should be flashing (DSPC)  and bits 12-15 contain the relay word (RLYWD).  

RRRRFHHHHHLLLLL

The relay word tells the system which two digits this is describing.  The following table shows the relay word values and which two digits to update.  For R1-R3 the digits are labeled RxS for sign digit followed by RxD1, RxD2, RxD3, RxD4 and RxD5.

RLYWD | # | DSPC | DSPH | DSPL
------|---|------|------|-----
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
0000 | 0 | (inactive state) |  | 
1100 | 12 | Lights various lights (see below) |  | 

Relay word 12:

  Bit 1 - PRIO DISP indicator (not used)

  Bit 2 – NO DAP indicator (not used)

  Bit 3 – VEL indicator 

  Bit 4 – NO ATT indicator 

  Bit 5 – ALT indicator 

  Bit 6 – GIMBAL LOCK indicator 

  Bit 8 – TRACKER indicator 

  Bit 9 – PROG indicator 

The following table lists the values fr the two 5-bit digit values.  The values stored in memory are 1's compliment values.

Digit | MSB – LSB | 1's comp
------|-----------|---------
Blank | 00000 | 11111
0 | 10101 | 01010
1 | 00011 | 11100
2 | 11001 | 00110
3 | 11011 | 00100
4 | 01111 | 10000
5 | 11110 | 00001
6 | 11100 | 00011
7 | 10011 | 01100
8 | 11101 | 00010
9 | 11111 | 00000

The remaining channels are not implemented in this implementation.
