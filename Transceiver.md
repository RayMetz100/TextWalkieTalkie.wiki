<table>
<tr><td>	<b>IC Manufacturer</b>	</td><td>	<b>IC Model(s)</b>	</td><td>	<b>Board Make</b>	</td><td>	<b>Board Model</b>	</td><td>	<b>Notes</b>	</td></tr>
<tr><td>	semtech.com	</td><td>	SX1276, $9	</td><td>	modtronix.com	</td><td>	inAir9B, $16	</td><td>	LoRa, 2-15km range	</td></tr>
<tr><td>	silabs.com	</td><td>	SI4463, $3	</td><td>	eBay	</td><td>	SI4463, $4	</td><td>	great IC.  Unknown quality board	</td></tr>
<tr><td>	ti.com	</td><td>	CC1101, $4	</td><td>	anaren.com	</td><td>	AIR 915MHz, $35	</td><td>	too short range?	</td></tr>
</table>

The Transceiver IC is a tiny 20 pin chip that accepts [SPI](http://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus) serial input/output from our [[microcontroller]] and has a high sensitivity input and high current output to the antenna network.

Rather than buying expensive development boards from the manufacturer, I purchased cheap [$4 dev boards on eBay](http://www.ebay.com/sch/i.html?_nkw=si4463).  I have three SI4463 boards now and I'm not sure how to test if they work yet.  Mine has 10 tiny 0.05" pitch pins and I'm not sure I'm good enough to solder wires to them.  Looking for a converter board or breadboard to plug it into.

## Transceiver IC
I've narrowed it down to two options so far.  I'm not sure if signals from different vendors are compatible with each other.  I need to buy at least two development boards.

Long term, the end person who's building their kit could choose from multiple transceiver options themselves.  Different countries have different regulations or no regulations on frequency and power.

### [Silicon Labs](http://www.silabs.com/products/wireless/Pages/default.aspx)
cheaper, faster, higher power +20dBm

Si4463, $3 each, [IC only buy link](http://www.digikey.com/product-search/en?k=si4463), [Data Sheet](http://www.silabs.com/Support%20Documents/TechnicalDocs/Si4463-61-60-C.pdf)

Official manufacturer dev board, 915MHz, $50 (out of stock, long wait), [buy link](http://www.digikey.com/product-detail/en/4463-PCE20C915-EK/336-2494-ND/4147219). Also need to purchase antenna separately with this dev board. 2 dev boards and antennas would cost almost $200 with tax, shipping.  Going with [$4 dev boards on eBay](http://www.ebay.com/sch/i.html?_nkw=si4463) for now.

### [Texas Instruments](http://www.ti.com/lsds/ti/wireless_connectivity/simplelink/smart_rf_transceivers/overview.page)
TI chips are more expensive and lower power, +12dBm.

CC1101, chip only is $5, [buy link](http://www.digikey.com/product-search/en?k=CC1101)

CC110L, chip only is $4, [buy link](http://www.digikey.com/product-search/en?k=CC110L)

[Anaren](https://www.anaren.com/) 915MHz Development board including 10-50? meter range antenna is $35, [buy link](http://www.digikey.com/product-detail/en/A1101R09A-EM1/1173-1009-ND/3069131)

## Power
The transceiver chip is powered by 3.3V, 20mA Rx, 108mA Tx.  For now I'll usr my laptop USB port power, converted to 3.3V with a $1.25 buck converter.  See [[Power Supply]].

## SI4463 Pins
* 1 GND, ground
* 2 SDN, shutdown pin. normally 0V when TRX is operating. If/while it's held high, the chip shuts down.
* 3 GPIO3
* 4 nSEL, Serial Interface Select Input
* 5 SDI, Serial Data Input
* 6 SDO
* 7 SCLK, Serial Clock Input
* 8 nIRQ, when the 4463 has in interrupt event, this pin goes low so a microcontroller can detect the event.
* 9 GPIO1
* 10 VCC 3.3V, 60-108mA

## [SPI Serial Peripheral Interface](http://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus)
The 4 pins that make up SPI are nSEL, SDI, SDO, and SCLK, the 4-line serial data bus.

## Antenna Network
The transceiver chip outputs a powerful signal and also receives on the same antenna.  You can't just plug the antenna directly into the IC pin.  You need several capacitors and inductors with just the right values to match your selected frequency and antenna.  The manufacturer has a list of recommended part values or you can calculate it yourself.  The dev boards already have these parts on it and often have antennas or adapters too.
