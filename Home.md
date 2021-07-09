The purpose of this project is to create a replica of the Apollo Guidance Computer (AGC) Block II using TTL chips.  This project leans heavily on the work of Ronald Burkey and John Plutorak.  John built a Block I version of the AGC using TTL chips and his own assembler and code that was loosely based on the original code.  Ronald has an impressive collection of original NASA documents, original source code along with a version of the original YUL assembler written in C and a software based simulator.  By software based I mean that his simulator does not take into the account the intricacies of the actual hardware such as the control pulse matrix that asserts control pulses for each timing pulse of a sub-sequence.  I will get more into that later in this Wiki.  From what I can deduce, no one has build an AGC Block II computer using TTL chips.  I found versions that use VHDL and 3-input XOR chips.  The VHDL version is too far removed from the original design and the XOR chip version, while faithfully following the original design, gets too far in the weeds for me to wrap my head around the hardware design.  

Note that throughout this Wiki:

1) Numbers are represented as octal unless otherwise specified.
2) 1's compliment arithmetic is used unless otherwise specified.


