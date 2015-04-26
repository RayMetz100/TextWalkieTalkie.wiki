OpenSDA is one way to save microcontroller programs and make a debug connection to Freedom development boards like the KL25Z.  If you buy the Freedom KL25Z microcontroller chip only, or any other brand and not on the Freedom development board, then you wouldn't get OpenSDA.  OpenSDA is a cheap way to save your developed apps to the microcontroller during development, but you have to find a different method to save your program after development.  Other brand development boards or external use CMSIS-DAP

## OpenSDA Software
I've found three flavors of OpenSDA
### CMSIS-DAP OpenSDA
[CMSIS-DAP OpenSDA](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=OPENSDA)
Base Freescale OpenSDA firmware app.
### [Segger OpenSDA](https://www.segger.com/opensda.html)
### [P&E OpenSDA](http://www.pemicro.com/opensda/)

## Debug Probes
Hardware debug probes are a faster, easier, and more expensive alternative to OpenSDA.  With these, you don't need OpenSDA at all, and they are compatible with non-Freedom, non-ARM microcontrollers.
* CMSIS-DAP to SWD programmer.
* Segger [J-Link EDU](https://www.segger.com/j-link-edu.html), $60
* Segger [J-Link BASE](https://www.segger.com/jlink_base.html), $300
* [EBay China clone](http://www.ebay.com/sch/i.html&_nkw=j-link+jtag), $15
* P&E [USB Multilink Universal](http://www.pemicro.com/products/product_viewDetails.cfm?product_id=15320137), $200
