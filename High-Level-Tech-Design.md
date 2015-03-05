## database
To Start, the Linux filesystem will be the database.  Outgoing texts will be stored as .txt files in an Outbox folder.  An Incoming folder will store messages received by the antenna board.

In the future, a database may be used rather than the file system for multiple columns, indexing, filtering, sorting, timestamps.

## user interface
To start, user will create .txt files with echo Hello World>Outbox/TextMessage1.txt

User will type Linux batch script to send.  File will be sent out serial port to antenna board.  Antenna board will power on transmitter, send, and power off.

Need to think up a Event system to receive messages.  Antenna board through serial port could notify Linux it has a message to write.  Need real-time text message receive mode.

Need way for user to wait for messages while they are composing.  Likely two Windows.

## screen
Need to catalog cheap mini raspberry Pi display options.  Minimum suitable for cell phone style texting.

## keyboard
* Need to catalog cheap Raspberry Pi keyboard suitable for cell phone style texting.  Touch may be too expensive.  Is USB the only practical interface?

Need to consider international keyboard availability or remapping by printing on keys.

## transmitter
* Need radio module and antenna
* Needs to support send and receive
* Is serial the correct interface?
* Would Arduino help here?

## battery
* Provide power
* TODO: Estimate run time

## case
* How big will this thing be?
* What would it take to make it hand held?

