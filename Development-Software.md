# Microcontroller development software.
[C](http://en.wikipedia.org/wiki/C_(programming_language)) development

## Open source

### Eclipse
[Eclipse](https://eclipse.org/) is an open source IDE for [C](http://en.wikipedia.org/wiki/C_(programming_language)) and other languages.  KDS and CodeWarrior are both based on Eclipse.

If you want to install separately, look for [Eclipse IDE for C/C++ Developers](https://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/lunasr2) in the download section.

### GCC
[GCC](https://gcc.gnu.org/) is a free C compiler that will be used to compile the [C](http://en.wikipedia.org/wiki/C_(programming_language)) source code into [machine code](http://en.wikipedia.org/wiki/Machine_code) compatible with the [[microcontroller]].  KDS and Eclipse are both based on this.

## Freescale Software
I'm using a [Freescale](http://www.freescale.com/) brand [[microcontroller]] and development board.  These are their dev tools.

You can search any of these terms on [YouTube](http://www.youtube.com) to get an idea of what they look like.

### Kinetis Design Studio IDE, KDS
[Freescale Kinetis Design Studio](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=KDS_IDE) IDE
includes Eclipse, GCC, and Processor Expert.  It's a free, basic development tool with no code-size limitations as opposed to CodeWarrior.  This tool is [newer than CodeWarrior](http://mcuoneclipse.com/2014/09/28/comparing-codewarrior-with-kinetis-design-studio/) so I recommend using it over CodeWarrior.  The community forum is [here](https://community.freescale.com/community/kinetis/kinetis-design-studio).

Installing KDS was straight forward.  Learning C and C++ is moving along.  So far I'm familiar with how to build/compile and add Processor Expert components to my project.  I don't have a simple test blinking LED program working yet, but I'm getting closer.  See Microcontroller programming and debugging below.

### Processor Expert
[Processor Expert](http://www.freescale.com/webapp/sps/site/homepage.jsp?code=BEAN_STORE_MAIN&tid=SWnT) is a free C source code template with pre-written settings for the specific microcontroller you're writing for.  It comes as a Kinetis Design Studio(Eclipse) plugin or CodeWarrior plug-in.  It enables visual dropdown settings and templates to start your projects rather than editing/cutting/pasting config values manually.  It looks like each processor and build type has about 100 of config settings to choose from.  This is a big value-add and why designers choose Freescale over other ARM platforms.

### Kinetis SDK
[Kinetis SDK](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=KINETIS_SDK) is a free collection of Processor Expert, Drivers, Examples, etc.

### CodeWarrior
[CodeWarrior](http://www.freescale.com/webapp/sps/site/homepage.jsp?code=CW_HOME) is Freescale's deluxe development IDE.  It supports Kinetis and other Freescale chips.  The Basic Suite is $400 per year.  Special Edition with 64KB C source source code size limitation is free. See [comparison with KDS](http://mcuoneclipse.com/2014/09/28/comparing-codewarrior-with-kinetis-design-studio/). I installed "Special Edition: CodeWarrior for Microcontrollers 10.6 (Eclipse, Online) (REV 10.6)" but haven't used it yet.  I'm using KDS instead.

# Microcontroller programming and debugging

Small microcontrollers with 1K or 2K of RAM don't have USB ports.  You can't hook your PC directly to them for programming.  Instead, they come with a SWD Debug Interface 
The biggest hurdle now is getting debug software going that connects KDS to my KL25Z board for programming.

Source Code to Microcontroller Stack:
<table>
<tr>
<td>KDS editor, based on Eclipse</td>
<td></td>
</tr>
<tr>
<td>C/C++ Source code that you modify</td>
<td></td>
</tr>
<tr>
<td>GCC</td>
<td>Project menu, Build All command in KDS calls GCC behind the scenes.  Produces a .elf file</td>
</tr>
<tr>
<td>.elf file</td>
<td>The compiled code we're trying to have written to the microcontroller.  Wikipedia link below</td>
</tr>
<tr>
<td>GDB</td>
<td></td>
</tr>
<tr>
<td>OpenOCD</td>
<td>Open On-Chip Debugger is the protocol that hooks GDB to the OpenSDA CMSIS-DAP drivers</td>
</tr>
<tr>
<td>CMSIS-DAP or OpenSDA drivers</td>
<td>This software talks to your PC or laptop's USB port.  CMSIS-DAP is the standard, OpenSDA is Freescale's implementation of it.  PEmicro wrote and sold OpenSDA to Freescale</td>
</tr>
<tr>
<td>USB</td>
<td>Your PC/laptop USB port and cable is the physical interface that CMSIS-DAP or OpenSDA protocol flows over</td>
</tr>
<tr>
<td>CMSIS-DAP or OpenSDA hardware</td>
<td>CMSIS-DAP is the standard, OpenSDA is Freescale's implementation of it</td>
</tr>
<tr>
<td>SWD</td>
<td>SWD, Serial Wire Debug, is the lowest level physical interface used for programming a microcontroller.  It consists of two pins on the microcontroller, SWD_CLK the clock, and SWD_DIO data input/out.  The two pins work similar to but are for communication with the microcontroller itself instead of external devices</td>
</tr>
<tr>
<td>microcontroller</td>
<td>The thing we're trying to save our program to.  Program is write anf forget.  Debug means the programming software stays attached and monitors and controls what's running on the microcontroller.</td>
</tr>
</table>

I can't figure out how to put links in the table above so here they are ordered:
* [GCC](https://gcc.gnu.org/)
* [.elf file](http://en.wikipedia.org/wiki/Executable_and_Linkable_Format)
* [GDB](http://www.gnu.org/software/gdb/)
* [OpenOCD](http://openocd.org/)
* [OpenSDA](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=OPENSDA)
* [OpenSDA](https://community.freescale.com/docs/DOC-100720) 
* [PEmicro OpenSDA](http://www.pemicro.com/opensda/)  One of the Debug options available in KDS
* [CMSIS-DAP](http://www.keil.com/support/man/docs/dapdebug/dapdebug_introduction.htm)
* [SWD](http://en.wikipedia.org/wiki/Joint_Test_Action_Group#Serial_Wire_Debug)
* [ARM link](http://arm.com/products/system-ip/debug-trace/coresight-soc-components/serial-wire-debug.php)
* [ARM mbed Windows serial port driver](http://developer.mbed.org/handbook/Windows-serial-configuration) I don't think I need this, but saving the link, just in case
* [[SPI|Serial Peripheral Interface, SPI]]


# Laptop development
C# code running on the laptop can be used in place of a [[microcontroller]] for development and testing or actual laptop to laptop transceiver use.

### Visual Studio
Free.  [Microsoft Visual Studio Community 2015](https://www.visualstudio.com/) can be used instead of a [[microcontroller]] to send and receive messages to the [[transceiver]].

The Windows 8 laptop is connected to the transceiver through a [[USB SPI|Serial-Peripheral-Interface,-SPI]] interface.

I plan to develop software to interface with SPI to the transceiver and check it in as open source here.


