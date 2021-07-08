The Keyboard (KBD) module implements the user keyboard of the DSKY.  There are 19 keys; the 10 numeric keys, a plus and minus key, a verb and noun key, an enter/execute key, an error reset key, a key release key, a proceed key and a clear key.  The proceed key was added for Block II.   The key codes are defined in the Channels module below.

It is interesting to note that user interfaces were in their infancy at this time.  The DSKY interface feels like a calculator.  Most of the astronauts did not like the interface.  As test pilots, they wanted gauges and dials like an airplane.  

The LEM had one DKSY and the Command Module had two; one that was accessible from the chairs and one below to input navigation measurements.  For this reason I am targeting the LEM software since it only supported one DSKY.  

The keyboard and display are described in the document E-1574 - “Keyboard and Display System Program for AGC (Program Sunrise)”.  Of particular interest are the flow diagrams at the end of the document describing the actual code.
The keyboard keys and their use are as follows.

STBY : Places the computer in standby.

RESET : Turns off the indicator lamps.

KEY REL : Releases DSKY to computer control so the program can display data.

CLR : Clears the current display.

VERB/NOUN/ENTER : Enter a command.

0-9/+/- : Self explanatory.
