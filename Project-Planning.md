## Resources
Team Members: Ray Metz, an hour before work a few days a week.
<br />Cash: ~$100 per month.  Balance $50
###Hardware:
* 6x ARM microcontroller development boards, ~$12 ea.  2x ST Nucleo L053R8, 2x FRDM-KL25Z, and 2x TI EK-TM4C123GXL
* 1x mini breadboard with male and female wires, LEDs and resistors (mostly from Arduino accessory kit)
* 2x 16(4x4) button/switch boards
* 3x Si4463 transceiver on board with antenna, $4 ea.
* 1x 1.8 inch color LCD display, $3 ea.
* I can't find a tiny blackberry sized keyboard for any price yet.  Bigger touch screen may be cheaper.

## Favorite books and web sites
* Introduction to ARM Cortex-M Microcontrollers, Embedded Systems, by Jonathan W. Valvano.
* Practical UML Statecharts in C/C++, Second Edition: Event-Driven Programming for Embedded Systems, Miro M. Samek
* http://www.state-machine.com

## Project Backlog
1. Practice blinking multiple LEDs on breadboard from ARM development board microcontroller GPIO pins.
1. Practice using button and switch input from microcontroller GPIO pins.
1. Study QP/C and state computing.  Practice coding and changing to different software states using multiple LEDs and buttons.
1. Design timer/wait functions for SPI Interface to 4463 testing.
1. Practice using SPI interface from ARM microcontroller to 4463 transceiver boards.  Read status, set configuration bits.
1. Write "hello world" message with 4463 packet wrapper to memory in ARM microcontroller.
1. Send test message into thin air.  Set to repeat each second and then with button.
1. Program second board to receive message and blink an LED when it gets it.  Requires interrupt state coding/processing.
1. Start working on keyboard text input and display output.
1. Design user interface and list of functions like power on/off, receive and display message list, compose textbox, send button.
1. Portable prototype and radio tuning.<br />-Have a text conversation outdoors or through walls on battery.<br />-Iterate and redesign down to cell phone size package and cheap components.<br />-
1. Filtering, repeat functions.
1. Packaging and Costing.<br />-Standardize instructions and components so it can be built in the field from readily available parts.<br />-Standardize case or case instructions.<br />-Consider reliability for non-Geek users.
1. Production.<br />-Time someone buying components and making one.

## Timeline
None.  Maybe another great hardware/software developer will take interest in the project and finish it in a night.  I, Ray Metz, will be lucky to finish at all, even if I work at it weekly for a year.

## Completed Tasks
* 2015 May, Installed Kiel Workbench Lite and love it.  No more Eclipse+GCC for me.  Bought TI and ST brand ARM development boards.  Merged QP/C code from www.state-machine.com into my Kiel workbench project.  Merged the qpc blink demo program onto ST board config files and got it blinking with qpc.  Ordered old 2002 Practical Statecharts book for $6 shipped.
* 2015 April, Have debug/programming interface from laptop to Freescale Development board working, wrote and ran first program from the board, lighting colored LEDs.
* 2015 April, install Freescale KDS C development environment to laptop.  USB programming interface
* 2015 March, Purchase Si4463 transceiver on board with antennas, LCD display, Freescale ARM Development boards.
* 2015 February, Formed Idea, Created GitHub site and Wiki for documentation.