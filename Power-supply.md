The portable version will run on a battery power supply with 3.3V output.  When transmitting for less than 5 seconds per send, it could draw up to 150mA.  When receiving it would draw around 40mA.  Both of these are without screen power.  Need to estimate screen power.

For now, i'm using my laptop as cpu, screen, and keyboard.  Buck Converters convert 5V to 3.3V for [$2 on eBay](http://www.ebay.com/sch/i.html?_nkw=buck%20converter%203.3V%20-12V%20-AC&rt=nc&_mPrRngCbx=1&_udlo&_udhi=3&_fpos) I found the same buck converter with a USB connector for $1.25ea.  Now my laptop can output 3.3V 800mA directly.  This will easily power the [[Transceiver]] drawing 110mA.

## Battery Life Planning
<table>
<tr><td>Component</td><td>Volts</td><td>Tx w/Screen on</td>
                                         <td>Rx w/Screen on</td><td>Rx w/Screen off</td></tr>
<tr><td>[[Display]]        </td><td>3.3V</td><td> 40mA</td><td>40mA</td><td> 3mA</td></tr>
<tr><td>[[Transceiver]]    </td><td>3.3V</td><td>108mA</td><td>20mA</td><td>20mA</td></tr>
<tr><td>[[Microcontroller]]</td><td>3.3V</td><td>  7mA</td><td> 7mA</td><td> 7mA</td></tr>
</table>

AA batteries give about 2000mAh.  Three AA batteries will last around 2 days with the receiver on and screen off or longer with cheap rechargeable batteries.

Need to research the voltage regulator that steps batteries down to 3.3V efficiently.
