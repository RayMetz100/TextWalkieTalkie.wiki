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

You can search any of these terms on [YouTube](http://www.youtube.com) to get an idea of what they look like.

### Kinetis Design Studio IDE
[Freescale Kinetis Design Studio](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=KDS_IDE) IDE
includes Eclipse, GCC, and Processor Expert.  It's a free, basic development tool with no code-size limitations as opposed to CodeWarrior. 

### Processor Expert
[Processor Expert](http://www.freescale.com/webapp/sps/site/homepage.jsp?code=BEAN_STORE_MAIN&tid=SWnT) is a free C source code template with pre-written settings for the specific microcontroller you're writing for.  It comes as a Kinetis Design Studio(Eclipse) plugin or CodeWarrior plug-in.

### Kinetis SDK
[Kinetis SDK](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=KINETIS_SDK) is a free collection of Processor Expert, Drivers, Examples, etc.

### CodeWarrior
[CodeWarrior](http://www.freescale.com/webapp/sps/site/homepage.jsp?code=CW_HOME) is Freescale's deluxe development IDE with visual settings to start your projects rather than editing/cutting/pasting config values.  The Basic Suite is $400 per year.  Special Edition with 64KB C source source code size limitation is free.  I downloaded "Special Edition: CodeWarrior for Microcontrollers 10.6 (Eclipse, Online) (REV 10.6)"


