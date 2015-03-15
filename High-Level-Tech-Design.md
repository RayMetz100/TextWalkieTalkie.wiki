# Diagram
[Technical Diagram](https://raw.githubusercontent.com/RayMetz100/TextWalkieTalkie/master/TextRadioDiagram.JPG)

## Keyboard
### Keyboard hardware
* So far I haven't found a micro keyboard for less than $5.  Need help or more time.
* Could use multi press like the old cell phone texting from the number pad.  Want to avoid that.
* Maybe I can reuse keyboards from old cell phones?
* Need to consider international keyboard availability or remapping by printing on keys.

## Transmitter computer board
### Keyboard input interface
* physical connections to board
* data structures to store single message input
* Software event model to receive and store input
* Event model to receive and process Send button press
* (later add features to display input as it's typed)
* (later add features to queue up multiple messages without sending immediately)

### Computer board, Serial output
* Design and prototype physical serial connection
* Design simple serial message. 8N1?
* Create software method that reads from input data structures and creates serial message
* Test that calling method puts correct serial message on wire.

## Transmitter radio board
### Serial Input
* Design and prototype physical serial connection

### serial to analog converter?

### transmitter radio circuit

### antenna

## Receiver radio board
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
To Start, the Linux filesystem will be the database.  Outgoing texts will be stored as .txt files in an Outbox folder.  An Incoming folder will store messages received by the antenna board.

In the future, a database may be used rather than the file system for multiple columns, indexing, filtering, sorting, timestamps.

## user interface
To start, user will create .txt files with echo Hello World>Outbox/TextMessage1.txt

User will type Linux batch script to send.  File will be sent out serial port to antenna board.  Antenna board will power on transmitter, send, and power off.

Need to think up a Event system to receive messages.  Antenna board through serial port could notify Linux it has a message to write.  Need real-time text message receive mode.

Need way for user to wait for messages while they are composing.  Likely two Windows.


## screen
* End goal is portable cell phone style texting.
* 1.8 inch 160x128 pixel display is easily available for less than $5 <href>http://www.ebay.com/sch/i.html?_nkw=1.8+128+160</href>
* Prototype with standard HDMI monitor from Raspberry Pi.





## battery
* Provide power
* TODO: Estimate run time

## case
* How big will this thing be?
* What would it take to make it hand held?

