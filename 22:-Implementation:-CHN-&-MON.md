There is no specific channel module.  Channel logic is spread throughout the design.  The Block II design provides seven specific instructions to read/write to/from channel registers.  Each channel is implemented in the module for which it is most associated.  An example is the Channel 15 register, used to receive keyboard input, is implemented in the Keyboard module. 

The channels can be ANDed, ORed and XORed when being read and written.  Part of this is to perform those functions on the L and Q registers since they map to channels.  This functionality uses the capabilities of the 74LS181 ALU chip to reduce chip count.

-----

**Monitor:** This module contains various switches that control the debugging functionality.  This implementation would be far simpler if the debugging logic were to be removed, however since this a one-off build, the debugging logic is critical to getting the computer working.  All of the LEDs and switches are brought out to a front facing board.  Most of these signals are sent from the other boards through a double row backplane.  The switches are debounced using simple J-K flip-flops.

The internal items that are displayed via LEDs are as follows.

Processing LEDs:

> A register (16-bits)

> L register (16-bits)

> Q register (16-bits)

> Z register (16-bits)

> B register (16-bits)

> X register (16-bits)

> Y register (16-bits)

> U register (16-bits)

> Channel Bus (15-bits)

Memory LEDs:

> EB register (3-bits)

> FB register (5-bits)

> G register (16-bits)

> S register (12-bits)

> Write Bus (16-bits)

> Memory Bus (16-bits)

> Address Bus (14-bits)

> RUPT Select (3-bits)

> RUPT Latch (3-bits)

> Plus in Sync (5-bits)

> Plus In (4-bits)

> Select Ctr (3-bits)

Control LEDs:

> TPG state (16-bits)

> Current subsequence (TC0 through PINC0) (6-bits which translate into 54 LEDs)

> STAGE & preStage registers (6-bits)

> SQ register & Superbank bit (6-bits)

> BR register (2-bits)

> CI register (1-bit)

> SNI register (1-bit)

> Various Control pulses: F10, F13, F17, CLK1, CLK2, PARALM, PR-1_15, GTR1777, GTR7, EQU17, EQU3, EQU4, EQU6, INH, IRQ, BPEN, IBPEN, CBPEN (19 bits)

The switches allow you to debug, i.e. control the executional flow of data through the system.  The switches along with their functionality are as follows.

Control Switches:

> Reset - A momentary switch that moves the system to a standby state.

> F10 - A momentary switch that triggers an F10 pulse.

> F13 - A momentary switch that triggers an F13 pulse.

> F17 - A momentary switch that triggers an F17 pulse.

> Rate - A rotary dial that sets a slower clock speed.

> 1 MHz/Slow - Switch between free running clock and slow clock.

> Run/Step Clock – Either free run or step one clock pulse at a time.

> Step Clock – A momentary switch that steps one clock pulse.

> Scalar – Enable/disable scalar

> Run/Step Instruction – Either free run or step one sub-instruction at a time.

> Inst/Seq – Step either one instruction or one sub-sequence at a time.

> Step Instruction - A momentary switch that steps one sub-sequence or instruction.

> Breakpoint Enabled – A momentary switch that enables the breakpoint identified by the data input switches.

> Counter Breakpoint Enabled – A momentary switch that enables the counter breakpoint, stopping the running system at a PINC instruction.

> Interrupt Breakpoint Enabled – A momentary switch that enables the interrupt breakpoint, stopping the running system when an interrupt fires.

Processing Switches:

> RUPT3 – A momentary switch that simulates TIME3 overflow.

> RUPT4 – A momentary switch that simulates TIME4 overflow.

> RUPT5 – A momentary switch that simulates a DKSY keypress.

> TIME1 - A momentary switch that increments the low order word of the real-time clock.

> TIME2 – A momentary switch that increments the high order word of the real-time clock.

> TIME3 - A momentary switch that increments the general purpose timer.

> TIME4 - A momentary switch that increments the display update timer.

Memory Switches:

> AGC/MAN – When in Manual, the AGC is halted and memory can be examined.

> EXAM – A momentary switch that loads the address with the contents of the switch register.

> NEXT – A momentary switch that increments the address.

> Read/Write – Read displays memory contents, Write displays switch register contents.

> LOAD – Loads memory with data entered into switch register.  To work Clock Control set to Step, AGC/MAN to Manual, Read/Write to Write. 

> Switch Register – 16 switches that can be set to either 0 or 1. 
