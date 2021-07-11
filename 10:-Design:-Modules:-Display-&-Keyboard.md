These modules make up the DSKY, the user interface to the AGC.  Here is a picture of the real device.

![DSKY](DSKY.png)

The **Display (DSP)** module is part of the DSKY that includes the 7-segment displays along with the thirteen indicator lamps.  The indicators include computer activity, uplink activity, temperature, no attitude, gimbal lock, standby, program alarm, key release, restart, operator error, tracker, altitude and velocity.  The 7-segment displays include three 2-digit numbers for the program, verb and noun.  There are  three 5-digit general purpose numbers named R1, R2 and R3.  These had a leading +/- sign.  Since a 7-segment LED can produce a minus but not a plus and the sign indicated the number being displayed is decimal versus octal, a new indication is required.  For decimal numbers, a leading minus sign will be utilized, however for a positive number, a far left decimal point will be shown.  This means each of the three “register” displays will consist of six 7-segment displays.  The display therefore consists of 24 7-segment displays.  
The Noun and Verb digits flash to indicate the operator needs to perform some action.  
The indicator lamps are lit for the following reasons.

COMP ACTY : The computer is busy.

UPLINK ACTY : Data is being received from ground control.

TEMP : The IMU temperature is out of tolerance.

NO ATT : The inertial subsystem could not provide an attitude reference.

GIMBAL LOCK : The middle gimbal angle is greater than 70 degrees.

STBY : The computer is in standby.

PROG : The computer is waiting for operator input.

KEY REL : The computer wants to display data but the astronaut is inputting data.

RESTART : The computer is restarting.

OPR ERR : There was a data entry error.

TRACKER : One of the optical coupling units failed.

ALT : The altitude is out of range.

VEL : The velocity is out of range.

The RESTART light is not directly connected to a channel, but is lit based on a number of possibilities.  Per R-700, figure 3-14 there are seven possible reasons to light this light.  I have implemented two of the possibilities; a parity failure and going to standby mode.  Here are a list of the possibilities.  All of these would cause a restart.  

Parity Fail – Memory parity upon read is not odd.

Night Watchman – Computer software fails to access address 067 at least every 0.64 seconds.

RUPT Lock – If interrupt has not occurred in the last 140 milliseconds or lasts longer than 140 milliseconds.

TC Trap – If a TC or TCF instruction has not occurred in the last 5 milliseconds or continuously for 5 msecs.

OSC Failure – The oscillator stops running.

Voltage Failure – The 4, 14 or 28 volt power supplies go outside the limits.

Standby – The computer is commanded to go to standby.  

-------

The **Keyboard (KBD)** module implements the user keyboard of the DSKY. There are 19 keys; the 10 numeric keys, a plus and minus key, a verb and noun key, an enter/execute key, an error reset key, a key release key, a proceed key and a clear key. The proceed key was added for Block II. The key codes are defined in the Channels module below.

It is interesting to note that user interfaces were in their infancy at this time. The DSKY interface feels like a calculator. Most of the astronauts did not like the interface. As test pilots, they wanted gauges and dials like an airplane.

The LEM had one DKSY and the Command Module had two; one that was accessible from the chairs and one below to input navigation measurements. For this reason I am targeting the LEM software since it only supported one DSKY.

The keyboard and display are described in the document E-1574 - “Keyboard and Display System Program for AGC (Program Sunrise)”. Of particular interest are the flow diagrams at the end of the document describing the actual code. The keyboard keys and their use are as follows.

STBY : Places the computer in standby.

RESET : Turns off the indicator lamps.

KEY REL : Releases DSKY to computer control so the program can display data.

CLR : Clears the current display.

VERB/NOUN/ENTER : Enter a command.

0-9/+/- : Self explanatory.