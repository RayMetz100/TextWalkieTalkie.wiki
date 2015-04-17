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
</tr>
<tr>
<td>C/C++ Source code that you modify</td>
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
</tr>
<tr>
<td>OpenOCD</td>
</tr>
<tr>
<td>CMSIS-DAP or OpenSDA drivers</td>
</tr>
<tr>
<td>PC/laptop USB port</td>
</tr>
<tr>
<td>USB cable</td>
</tr>
<tr>
<td>CMSIS-DAP or OpenSDA hardware</td>
</tr>
<tr>
<td>SWD, Serial Wire Debug</td><td>SWD is the lowest level physical interface used for programming a microcontroller.  It consists of two pins on the microcontroller, SWD_CLK the clock, and SWD_DIO data input/out.  The two pins work similar to but are for communication with the microcontroller itself instead of external devices</td>
</tr>
<tr>
<td>microcontroller</td>
</tr>
</table>

SWD, Serial Wire Debug, is .  The problem is you can't hook your PCs USB port directly to any wires on a microcontroller to program it.  For that, you need a physical USB to SWD converter like CMSIS-DAP or OpenSDA below.  These also come with PC software USB drivers.  Finally, we use GDB and OpenOCD to connect and write the program or debug the microcontroller.

[[SPI|Serial Peripheral Interface, SPI]]


* [Wikipedia link](http://en.wikipedia.org/wiki/Joint_Test_Action_Group#Serial_Wire_Debug)
* [ARM link](http://arm.com/products/system-ip/debug-trace/coresight-soc-components/serial-wire-debug.php)

* [OpenOCD](http://openocd.org/), Open On-Chip Debugger, is the protocol that hooks [GCC](https://gcc.gnu.org/) [GDB](http://www.gnu.org/software/gdb/) to SWD

Physical adapters and drivers.
* [CMSIS-DAP](http://www.keil.com/support/man/docs/dapdebug/dapdebug_introduction.htm) Allows a PC's USB port to connect to the microcontroller's SWD or JTAG pins.
* [PEmicro OpenSDA](http://www.pemicro.com/opensda/)  One of the Debug options available in KDS
* [OpenSDA](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=OPENSDA) [detail link](https://community.freescale.com/docs/DOC-100720) is a serial and debug adapter that is built into several Freescale evaluation boards.  It's Freescale's version of CMSIS-DAP and uses CMSIS-DAP drivers similar to KDS being Freescale's build of open source Eclipse.
* [ARM mbed Windows serial port driver](http://developer.mbed.org/handbook/Windows-serial-configuration) Not sure if I need this, but giving it a try.
* [.elf file](http://en.wikipedia.org/wiki/Executable_and_Linkable_Format)


# Laptop development
C# code running on the laptop can be used in place of a [[microcontroller]] for development and testing or actual laptop to laptop transceiver use.

### Visual Studio
Free.  [Microsoft Visual Studio Community 2015](https://www.visualstudio.com/) can be used instead of a [[microcontroller]] to send and receive messages to the [[transceiver]].

The Windows 8 laptop is connected to the transceiver through a [[USB SPI|Serial-Peripheral-Interface,-SPI]] interface.

I plan to develop software to interface with SPI to the transceiver and check it in as open source here.


