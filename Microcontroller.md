## Arm Cortex M0+
[Freescale Freedom Development Platform](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=FRDM-KL05Z)

This is my target platform for now.  I like the low power, cost, and tiny 4KB RAM memory footprint.  It doesn't run Linux.  The chips sell for around $2 and are more powerful than Arduino.  M0+ goes up to 32KB SRAM.  M3s and M4s can handle much more memory if needed.

## Raspberry Pi
Raspberry Pi has a built in screen buffer and interface, built in keyboard interface, built in storage(Linux file system) and built in Serial Interface for the antenna board.

Raspberry Pi 1 Model A+ costs $27.50 shipped with tax on eBay

A newer ARM Cortex A5 processor costs about $20 each.

## Arduino
Arduino Uno, ATmega328 only has 1KB of EEPROM storage.  A higher end ATmega2560 has 4KB of storage.  128KB of EEPROM memory can be added externally with something like AT24CM01 for around $3 each.

Coding a storage database, screen buffer, and keyboard input on Arduino will take a lot of time and maintenance.  For now I'm going to abandon Arduino as a platform.  I may come back to it later because the ATmega328 chips are only $4 each.