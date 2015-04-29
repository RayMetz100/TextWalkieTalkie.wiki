## Resources
Team Members: Ray Metz, an hour before work a few days a week.
<br />Cash: ~$100 per month.  Balance $50
###Hardware:
* 3x Si4463 transceiver on board with antenna, $4 ea.
* 4x Freescale FRSM-KL25Z ARM microcontroller development boards, $13 ea.
* 1x 1.8 inch color LCD display, $3 ea.
* I can't find a tiny blackberry sized keyboard for any price yet.  Bigger touch screen may be cheaper.

## Project Plan
1. Practice blinking LEDs on development board.  Design timer/wait functions.
1. Practice using SPI interface from ARM microcontroller to 4463 transceiver boards.  Read status, set configuration bits.
1. Write "hello world" message to memory in ARM microcontroller.
1. Send test message into thin air.  Set to repeat each second.
1. Program second board to receive message and blink an LED when it gets it.
1. Start working on keyboard text input and display output.
1. Design user interface and list of functions like power on/off, receive and display message list, compose textbox, send button.
1. Filtering, repeat functions.
1. [[Research Tasks]]
1. Portable prototype and radio tuning.<br />-Have a text conversation outdoors or through walls on battery.<br />-Iterate and redesign down to cell phone size package and cheap components.<br />-
1. Packaging and Costing.<br />-Standardize instructions components so it can be built in the field from readily available parts.<br />-Standardize case or case instructions.<br />-Consider reliability for non-Geek users.
1. Production.<br />-Time someone buying components and making one.

## Timeline
None.  Hopefully a great hardware/software developer will take interest in the project and finish it in a night.  Ray Metz would be lucky to finish at all, even if he works it weekly for a year.

## Completed Tasks
* 2015 April, Have debug/programming interface from laptop to Freescale Development board working, wrote and ran first program from the board, lighting colored LEDs.
* 2015 April, install Freescale KDS C development environment to laptop.  USB programming interface
* 2015 March, Purchase Si4463 transceiver on board with antennas, LCD display, Freescale ARM Development boards.
* 2015 February, Formed Idea, Created GitHub site and Wiki for documentation.