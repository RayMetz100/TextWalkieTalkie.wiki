Right now I have 1x FT232R UART USB serial interface plugged into my laptop and the other end wired to a breadboard.  
Tasks:
* I'm not sure if I have the 5V or 3.3V version.  I need to learn how to find out.
* I see COM4 in Windows 8 device manager when I plug it in.  Need to learn how to test it.

## Reference
* 6 pins total
* Black pin 1 is Ground
* Red pin 3 is +5V on both 5V and 3.3V versions, 75mA max
* CTS Clear to send control input
* TXD Transmit Async data 4.1V(5V), 2.8V(3.3V)
* RXD Receive Async data 1.2V
* RTS Request to send control output
