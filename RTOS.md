## Real Time Operating System, RTOS
The RTOS is the operating system that runs on the [[microcontroller]].

### Memory Size
The smallest reference I could find to Linux requires 4MB ram.  That's small, but RTOS can run in 4KB of ram.  It's common to see RTOS taking [less than 2KB of RAM](http://www.freertos.org/FAQMem.html#RAMUse) and installing on 10KB of ROM (ROM/EEPROM/Flash memory on a mircocontroller is equivalent to hard drive space on a PC)

### FreeRTOS
* [freertos.org](http://www.freertos.org/)
* [Wikipedia](http://en.wikipedia.org/wiki/FreeRTOS)
* I'll try this one first since the concepts can be ported to non-Freescale microcontrollers.

### Freescale MQX
* Looks to be free with Freescale chips and come with support for many of the chip features.  I want to avoid this one because it locks me into Freescale, but the ease of use is tempting.  I may evaluate it after I'm more familiar with FreeRTOS.
* [Freescale MQX](http://www.freescale.com/webapp/sps/site/homepage.jsp?code=MQX_HOME)
* [Product Summary](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=MQX)
* [Wikipedia](http://en.wikipedia.org/wiki/MQX)

### Micrium RTOS, μC/OS-III
* Around $5000 for Avation certified quality.  No Thanks.
* [micrium.com](http://micrium.com/) 
