I thought this would work for interfacing to the [[Transceiver]], but it uses 4 wire [SPI|Serial Peripheral Interface, SPI](http://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus) instead, not this type of serial connection.  Maybe I will need this laptop USB RS232/TTL serial interface for something else.

I have one [FT232RL UART USB serial interface](http://www.ftdichip.com/Products/Cables/USBTTLSerial.htm) plugged into my laptop and the other end wired to a breadboard.  I have another coming in the mail.  They cost about $7 on eBay

Tasks:
* I'm not sure if I have the 5V or 3.3V version.  I need to learn how to find out.
* I see COM4 in Windows 8 device manager when I plug it in.  Need to learn how to test it.

## Reference
* 6 pins total
* Black pin 1 is Ground
* Red pin 3 is +5V, 75mA max. (on both 5V and 3.3V versions)
* CTS Clear to send control input
* TXD Transmit Async data 4.1V(5V), 2.8V(3.3V)
* RXD Receive Async data 1.2V
* RTS Request to send control output
