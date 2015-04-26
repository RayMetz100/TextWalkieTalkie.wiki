OpenSDA is Freescale's built-in USB debug probe.  Through software, it emulates more expensive P&E, J-Link, or CMSIS-DAP interfaces.  It's only available on Freedom dev boards like the FRDM-KL25Z.

OpenSDA BOOTLOADER is the first thing you want to install/upgrade.  My board came with v1.09 and I upgraded to v1.11.

Next, you want to pick an OpenSDA application.  You can only run one at a time.  There are three Apps that I know of:
* [Segger OpenSDA](https://www.segger.com/opensda.html) lets you use [J-Link GDB Server](https://www.segger.com/jlink-gdb-server.html) instead of OpenOCD.
* [P&E OpenSDA](http://www.pemicro.com/opensda/) v1.14 is an app that lets you use [P&E GDB Server](http://www.pemicro.com/products/product_viewDetails.cfm?product_id=15320151) instead of OpenOCD to connect to GDB.
* The CMSIS-DAP app emulates normal CMSIS-DAP.  I think the board comes with this out of box and when you check the software version, it doesn't even show this app or software version.  It's the default (no)app app. [CMSIS-DAP OpenSDA](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=OPENSDA)  You use it with [OpenOCD](http://openocd.org/) software to connect to GDB.  This seems to be the most difficult connection, but some prefer open source.

## Hardware Debug Probes
These are a faster, easier, and more expensive alternative to OpenSDA.  With these, you don't need OpenSDA at all, and they are compatible with non-Freedom, non-ARM microcontrollers.  Rather than using USB on the dev board, you solder to JTAG/SWD pins.  If you buy a raw Freescale Kinetis ARM chip for $3 or another brand, you have to use a hardware programmer because OpenSDA is only for Freedom dev boards.
* CMSIS-DAP to SWD programmer.  You can find these on eBay or build your own.
* Segger [J-Link EDU](https://www.segger.com/j-link-edu.html), $60, for non-commercial use. Latest software is [here](https://www.segger.com/jlink-software.html)
* Segger [J-Link BASE](https://www.segger.com/jlink_base.html), $300, licensed for commercial use 
* [EBay China clone](http://www.ebay.com/sch/i.html&_nkw=j-link+jtag), $15, not sure if this works.  [SEGGER J-Link software may only be used with original SEGGER products and authorized OEM products. The use of the licensed software to operate SEGGER product clones is prohibited and illegal.](https://www.segger.com/terms-of-use.html)
* P&E [USB Multilink Universal](http://www.pemicro.com/products/product_viewDetails.cfm?product_id=15320137), $200
