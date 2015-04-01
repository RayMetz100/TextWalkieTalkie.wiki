# Laptop development
C# code running on the laptop can be used in place of a [[microcontroller]] for development and testing or actual laptop to laptop transceiver use.

### Visual Studio
Free.  [Microsoft Visual Studio Community 2015](https://www.visualstudio.com/) can be used instead of a [[microcontroller]] to send and receive messages to the [[transceiver]].

The Windows 8 laptop is connected to the transceiver through a [[USB SPI|Serial-Peripheral-Interface,-SPI]] interface.

I plan to develop software to interface with SPI to the transceiver and check it in as open source here.

# Microcontroller development software.
[C](http://en.wikipedia.org/wiki/C_(programming_language)) development

## Open source

### Eclipse
[Eclipse](https://eclipse.org/) is an open source IDE for [C](http://en.wikipedia.org/wiki/C_(programming_language)) and other languages.  Look for [Eclipse IDE for C/C++ Developers](https://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/lunasr2) in the download section.

### GCC
[GCC](https://gcc.gnu.org/) is a free C compiler that will be used to compile the [C](http://en.wikipedia.org/wiki/C_(programming_language)) source code into [machine code](http://en.wikipedia.org/wiki/Machine_code) compatible with the [[microcontroller]]

## Freescale Software
I'm using a [Freescale](http://www.freescale.com/) brand [[microcontroller]] and development board.  These are their dev tools.

### Kinetis Design Studio IDE
[Freescale Kinetis Design Studio](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=KDS_IDE) IDE
includes Eclipse, GCC, and Processor Expert.  It's free as opposed to CodeWarrior.

### Processor Expert
[Processor Expert](http://www.freescale.com/webapp/sps/site/homepage.jsp?code=BEAN_STORE_MAIN&tid=SWnT) is a C source code template with pre-written settings for the specific microcontroller you're writing for.  It's an Kinetis Design Studio(Eclipse) or CodeWarrior plug-in.

### Kinetis SDK
http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=KINETIS_SDK

### CodeWarrior
http://www.freescale.com/webapp/sps/site/homepage.jsp?code=CW_HOME


