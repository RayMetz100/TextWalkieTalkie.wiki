## Arm Cortex M0+
My target microcontroller has changed from Arduino/Raspberry Pi to a basic ARM chip like what's on this [Freescale Freedom Development Platform](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=FRDM-KL05Z).  I have a ton of learning to do before I can even blink a single LED with a board like this so I want to start with something simple, underpowered, but expandable.  I like the low power, cost, and tiny 4KB RAM memory footprint.  To my knowledge It doesn't run Linux.  The chips sell for around $2 and are more powerful than Arduino.  M0+ goes up to 32KB SRAM.  M3s and M4s can handle much more memory if needed and are still under $5.

With a 4KB RAM chip like this, I'll start by putting "hello world" in memory somewhere and trying to send and receive it over a serial bus to the transceiver chip.  After I get that going, I'll think more about the database, keyboard, and screen which could drive me into a bigger ARM series microcontroller.  I want the user interface to be more like a [Franklin dictionary](https://www.franklin.com/dictionaries) or [this old Blackberry](https://raw.githubusercontent.com/RayMetz100/TextWalkieTalkie/master/Documentation/UserInterface/Blackberry.jpg) and less like an iPhone 6.  Maybe someone else will be interested in creating a fancier user interface later.

## Raspberry Pi
I'm not planning to use the Raspberry Pi for now because it only comes on a circuit board and you can't buy just the chip.  Raspberry Pi has a built in screen buffer and interface, built in keyboard interface, built in storage(Linux file system) and built in Serial Interface for the antenna board.

Raspberry Pi 1 Model A+ costs $27.50 shipped with tax on eBay

A newer ARM Cortex A5 processor costs about $20 each.

## Arduino
Arduino Uno, ATmega328 only has 1KB of EEPROM storage.  A higher end ATmega2560 has 4KB of storage.  128KB of EEPROM memory can be added externally with something like AT24CM01 for around $3 each.

Coding a storage database, screen buffer, and keyboard input on Arduino will take a lot of time and maintenance.  For now I'm going to abandon Arduino as a platform.  I may come back to it later because the ATmega328 chips are only $4 each.