# Diagram
[Technical Diagram](https://raw.githubusercontent.com/RayMetz100/TextWalkieTalkie/master/TextRadioDiagram.JPG)

## Keyboard
### Keyboard hardware
* So far I haven't found a micro keyboard for less than $5.  Need help or more time.
* Maybe I can reuse keyboards from old cell phones?
* Need to consider international keyboard availability or remapping by printing on keys.
* Need to research cell phone size keyboard interfaces.

## Computer board, transmitter side
### Keyboard input interface
* physical connections to board
* data structures to store single message input
* Software event model to receive and store input
* Event model to receive and process Send button press
* (later add features to display input as it's typed)
* (later add features to queue up multiple messages without sending immediately)

### basic user interface
If using Raspberry Pi or Win8 laptop, a basic user interface could be creating .txt files with echo Hello World>Outbox/TextMessage1.txt

### Serial output
* Will use 4 wire [[SPI|Serial Peripheral Interface, SPI]] interface
* Design and prototype physical serial connection
* Design simple serial message. 8N1?
* Create software method that reads from input data structures and creates serial message
* Test that calling method puts correct serial message on wire.

## Transmitter radio board
[[Technical Detail / Design|Transceiver]]

### Serial Input
* Design and prototype physical serial connection
* Antenna board will power on transmitter, send, and power off in a second or two.

### serial to analog converter?

### transmitter radio circuit

### antenna

## Receiver radio board
[[Technical Detail / Design|Transceiver]]
### antenna
### receiver radio circuit
### power supply
### analog to serial converter?
### Serial output
* Design and prototype physical serial connection

## Receiver computer board
### Serial input
* Design and prototype physical serial connection
* Design simple serial message. 8N1?
* Design Data structures to hold received message
* Create software method that reads from input data structures and creates serial message
* Test that calling method puts correct serial message on wire.

### database
For now it's undefined where it will store the texts received for display.

If Raspberry Pi based, the Linux filesystem could be a temporary database.  An Incoming folder could store messages received by the antenna board and displayed with ls, dir, and type commands.

In the future, a database may be used rather than the file system for multiple columns, indexing, filtering, sorting, timestamps.

If Arduino based, a serial EEPROM memory chip like [AT24CM01](http://www.atmel.com/devices/AT24CM01.aspx) could be used to increase memory to 128kB, over 1000x 50 character messages.

### event logic and methods
As serial input is received from the receiver antenna board, events need to be called to parse and store the messages into the database and update the screen.

### display buffer
* If using Raspberry Pi, this is built in.
* If using Arduino, may need dedicated memory for display.  RAM not EEPROM here.

### display interface
* If using Raspberry Pi, can use HDMI or built in ribbon interface
* If using Arduino, serial interface is most likely.

### screen
* End goal is portable cell phone style texting.
* 1.8 inch 160x128 pixel display is easily available for less than $5 <href>http://www.ebay.com/sch/i.html?_nkw=1.8+128+160</href>
* Prototype with standard HDMI monitor from Raspberry Pi.

## Future Phases
### battery
* Provide power
* TODO: Estimate run time

### case
* How big will this thing be?
* What would it take to make it hand held?

### Future phases
* combine computer and receiver transmitter boards.
* combine user interface to see received texts at same time as composing new ones.

