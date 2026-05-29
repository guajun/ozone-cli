# 5.13 Semihosting

Semihosting is the name of a communication protocol which provides a debuggee access to Host-PC resources. Among the possibilities, semihosting enables a target application running under a debugger to output messages to the debugger’s Terminal Window or to obtain text input from the user. 

The focus of this section lies on the configuration and usage of semihosting within Ozone. For a technical background on semihosting, including an overview on how the setup the target application for semihosting, the reader is redirected to the ARM information center and SEGGER’s wiki homepage. 

# 5.13.1 Supported Architectures

Ozone supports semihosting on the following target architectures: 

Cortex-M 

Cortex-A/R 

Legacy-ARM 

RISC-V 

# 5.13.2 Enabling Semihosting

Ozone automatically enables semihosting on the first CPU halt after debug session start. When not required, semihosting can be explicitly disabled by setting ModeBP, ModeBKPT and ModeSVC to No. 

# 5.13.3 Supported Operations

This section lists the possible operation codes that the debuggee can write to the semihosting operation code register when issuing a semihosting request to Ozone. 


Semihosting operations defined by SEGGER:


<table><tr><td>Name</td><td>Code</td><td>Description</td></tr><tr><td>SysIsConnected</td><td>0x0</td><td>Returns the debugger connection status. When the debugger is connected to the target, it writes a value of 1 to the result register. Otherwise, the result register will be left unmodified. This operation has no arguments.</td></tr><tr><td>SysWritef</td><td>0x40</td><td>Outputs a formatted string on the debug terminal. The text formatting is performed by the debugger, i.e. on the host. The argument block for SysWritef (pointed to by a1) consists of two entries: the first entry is the target address of the format string. The second entry is a pointer to a variable argument list (va_list) which contains the format arguments. The format string and arguments must follow the C library rules for printf.</td></tr></table>

# Semihosting operations defined by ARM:


File operations


<table><tr><td>Name</td><td>Code</td><td>Description</td></tr><tr><td>SysOpen</td><td>0x1</td><td>Open a file or stream on the host system</td></tr><tr><td>SysIsTty</td><td>0x9</td><td>Check whether a file handle is associated with a file or a stream/terminal such as stdout</td></tr><tr><td>SysWrite</td><td>0x5</td><td>Write to a file or stream</td></tr><tr><td>SysRead</td><td>0x6</td><td>Read from a file at the current cursor position</td></tr><tr><td>SysClose</td><td>0x2</td><td>Closes a file on the host which has been opened by SysOpen</td></tr><tr><td>SysFlen</td><td>0xC</td><td>Get the byte size of a file</td></tr><tr><td>SysSeek</td><td>0xA</td><td>Set the file cursor to a given position in a file</td></tr><tr><td>SysTmpNam</td><td>0xD</td><td>Get a temporary absolute file path to create a temporary file</td></tr><tr><td>SysRemove</td><td>0xE</td><td>Remove a file on the host system</td></tr><tr><td>SysRename</td><td>0xF</td><td>Rename a file on the host system</td></tr></table>


Terminal I/O operations


<table><tr><td>Name</td><td>Code</td><td>Description</td></tr><tr><td>SysWriteC</td><td>0x3</td><td>Write one character to the debug terminal</td></tr><tr><td>SysWrite0</td><td>0x4</td><td>Write a 0-terminated string to the debug terminal</td></tr><tr><td>SysReadC</td><td>0x7</td><td>Read one character from the debug terminal</td></tr></table>


Time operations


<table><tr><td>Name</td><td>Code</td><td>Description</td></tr><tr><td>SysClock</td><td>0x10</td><td>Returns the system clock counter value</td></tr><tr><td>SysElapsed</td><td>0x30</td><td>Returns the clocks since debug session start</td></tr><tr><td>SysTickFreq</td><td>0x31</td><td>Returns the clocks per seconds</td></tr><tr><td>SysTime</td><td>0x11</td><td>Returns the current time</td></tr></table>


System / Misc operations


<table><tr><td>Name</td><td>Code</td><td>Description</td></tr><tr><td>SysErrno</td><td>0x13</td><td>Returns the value of the C library errno variable that is associated with the semihosting implementation</td></tr><tr><td>SysGetCmdLine</td><td>0x15</td><td>Returns the command line parameters for the target application to run with (argc and argv for main())</td></tr><tr><td>SysExit</td><td>0x18</td><td>An application calls this operation to report an exception to the debugger directly. The most common use is to report that execution has completed.</td></tr></table>

For further information on the legacy operations, including their parameter definitions, refer to the ARM information center. 

# 5.13.4 Input Operations

The debuggee may request user input via the following semihosting operations supported by Ozone: 

• SysReadC and 

SysRead with IsTtyHandle(R1)==1 

Users may serve input requests by: 

entering text into the terminal window’s input field and pressing enter or 

• by entering text into a popup dialog. 

The input mode can be configured via setting InputViaTerminal=0/1, as described in section Semihosting Configuration on page 203. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/19b36311-fda8-4490-a455-2ff2a591ffea/a60ac767413b8a27847561878d559e8ba105bd9cb4672979b7eca4125d819647.jpg)


# 5.13.5 Unsafe Operations

The following group of semihosting operations are classified to be unsafe: 

• SysOpen 

• SysRemove 

SysRename 

These operations can potentially damage the host system. Each time an unsafe operation is requested by the debuggee, Ozone will ask the user for permission to perform the operation via a popup dialog. Individual permission dialogs can be suppressed. As an example, operation SysRename can be suppressed via setting AllowRename=0, as described in section Semihosting Configuration on page 203. 

# 5.13.6 Semihosting Configuration

Ozone’s semihosting functionality can be configured in two ways: 

using command Project.ConfigSemihosting 

using the Semihosting Settings Dialog 

A detailed description of each setting is given by section Project.ConfigSemihosting on page 345. 

# 5.13.7 Starting and Stopping Semihosting

Ozone automatically enables semihosting when the debug session is started. No user interaction is required. However, it is recommended to disable semihosting when it is not needed for performance reasons. To disable semihosting, the settings ModeBP, ModeBKPT and ModeSVC must be set to No, i.e. their highest allowed value 

# 5.13.8 Generic Semihosting

SEGGER has defined the first instruction of function SEGGER_SEMIHOST_DebugHalt to be a universal semihosting trap which is available on all supported target architectures, including RISC-V. In order to catch this trap, Ozone sets a hidden breakpoint on the function whenever it is implemented by the debuggee. In order to perform a semihosting request, the debuggee simply calls this function with the desired operation code as first parameter and the operation argument block pointer as second parameter. 

```c
/******************************************************************************************
*
* SEGGER_SEMIHOST_DebugHalt()
*
* Function description
* Generic semihosting request function.
* The debugger may set a breakpoint on this function, handle the
* semihosting request, and return to the caller.
*
* Parameters
* a0: semihosting operation code
* a1: semihosting operation argument pointer
*
* Return value
* a0 if debugger is not connected.
* Semihosting operation result code if debugger is connected.
*/
int __attribute__(noinline)) SEGGER_SEMIHOST_DebugHalt(int a0, int a1) {
(void)a1; // Avoid unused parameter warning 
```

```txt
return a0;
} 
```

# 5.14 Working With Expressions

In Ozone, an expression is a term that combines symbol identifiers or numbers via arithmetic and non-arithmetic operators and that computes to a single value or symbol. Ozonestyle expressions are for the most part C-language compliant with certain limitations as described below. 

# 5.14.1 Areas of Application

Expressions are used in the following areas: 

As monitorable entities within the Watched Data Window (see Watched Data Window on page 176). 

As monitorable entities within the Quick Watch Dialog (see Quick Watch Dialog on page 94). 

As traceable entities within the Data Sampling Window (see Data Sampling Window on page 114). 

As specifiers for the data locations of data breakpoints (see Data Breakpoints on page 194). 

As specifiers for the trigger conditions of conditional breakpoints (see Advanced Breakpoint Properties on page 192). 

At the command prompt or within Project Scripts (see Elf.GetExprValue on page 378). 

Within RTOS Awareness Plugins (see Debug.evaluate on page 386). 

Within SmartView Plugins (see Debug.evaluate on page 386). 

# 5.14.2 Operands

The following list gives an overview of valid expression operands: 

• Global and local variables (e.g. OS_Global, PixelSizeX) 

• Variable members (e.g. OS_Global.pTask->ID, OS_Global.Time) 

. Numbers (e.g. 0xAE01, 12.4567, 1000) 

• Program defines (e.g. MAX_SPEED) 

Ozone variables & constants (e.g. VAR_ACCESS_WIDTH, FREQ_1_MHZ) 

• User-defined constants (see Script.DefineConst on page 323) 

# 5.14.3 Operators

The following list gives an overview of valid expression operators: 

Number arithmetic $( + , - , + , / , \% )$ 

Bitwise arithmetic $( \sim , \ : \& , \ : | , \ : \wedge )$ 

• Logical comparison (&&, ||) 

Bit-shift $( > > , < < )$ 

Address-of (&) 

Size-of (sizeof) 

• Number comparison $( > , < , \geq , \leq , = = , \ ! = )$ 

• Pointer-operations $( ^ { * } , [ ] , - > )$ 

Integer-operations $( + + , \ -- )$ 

• Type-casts (see Type Casts on page 205) 

The evaluation order of an expression can be controlled by bracketing sub-expressions. 

# 5.14.4 Type Casts

The typecast operator “(<dest>)<src>” supports the following source and destination types: 

# <src>

• Integers (e.g. 0x20000000) 

• Program Variables (e.g. OS_Global) 

• Members (e.g. OS_Global.Time) 

# <dest>

• Pointers and References (e.g. int* / Type& / Type*) 

• Arrays (e.g. char[128] / Type[20]) 

• Base types (e.g. int / double) 

# 5.15 Locating Missing Source Files

This section discusses the handling of source code files that Ozone could not locate on the file system. 

# 5.15.1 Causes for Missing Source Files

When a source code file has been moved from its compile-time location to a different directory on the file system, the debugger is (in most cases) not able to locate the file anymore. Due to performance reasons, Ozone only performs a limited file system search to locate unresolved source code files. 

# Invalid Root Path

A second reason why one or multiple source files might be missing is that the debugger was not able to determine the program’s root path correctly. The program’s root path is defined as the common directory prefix that needs to be prefixed to relative file paths specified within the program file. 

# 5.15.2 Missing File Indicators

A missing source file is indicated by a warning sign within the Source Files Window. Additionally the Source Viewer will display an informative text instead of file contents when the program’s execution point is within a missing source code file. The context menu of missing source files provide an entry that lets users open a file dialog to locate the file (see Unresolved Source Files on page 154. 

# 5.15.3 File Path Resolution Sequence

This section describes Ozone’s automatic file path resolution mechanism that is employed whenever a file path argument is encountered that does not point to a valid file or folder on the file system. 

The file path resolution sequence can be configured via script commands which enables users to correct the file paths of missing source code files. 

File path resolution is employed for all file types and is not restricted to source files. The sequence of operations and its configuration options are described below. For a generic overview about file path argument handling, see File Path Arguments on page 222. 

# Note

The root of relative file paths is the project file directory. If the project file directory is not available, the system’s current working directory is used instead. 

# Step 1 - Source File Name Lookup

Step 1 of file path resolution is only applied to plain source file name input (e.g. "main.c"). A lookup of the source file name is performed within the contents of the source files window. If a source file with the given name is found, resolution is complete. 

# Step 2 - Path Substitution

Step 2 of the file path resolution sequence is applied to source files paths only. Any parts of the unresolved file path that match a user-set path substitute are replaced with the substitute (see Project.AddPathSubstitute on page 351). If the file path obtained from path substitution points to a valid file on the file system, resolution is complete. 

# Step 3 - Alias Name Substitution

If the user has specified an alias for the file path to resolve, the path is replaced with the alias (see Project.AddFileAlias on page 350). If the alias points to a valid file on the file system, resolution is complete. 

# Step 4 - Path Expansion

All directory macros and environment variables contained within the file path are expanded (see Directory Macros on page 281). If the expanded file path points to a valid file on the file system, resolution is complete. 

# Step 5 - Source File Root Paths

Step 5 of file path resolution is only applied to unresolved relative file paths. These are appended successively to each source file root path (see Project.AddRootPath on page 350). If any of the so-obtained file paths points to a valid file on the file system, resolution is complete. 

# Step 6 - Application Directories

Step 6 of file path resolution is only applied to unresolved relative file paths. These are appended successively to each of the application directories listed in Directory Macros on page 281. If any of the so-obtained file paths points to a valid file on the file system, resolution is complete. 

# Step 7 - Search Directories

Step 7 of file path resolution is applied to both absolute and relative file paths. The file name of unresolved file paths is searched within all user-specified search directories (see Project.AddSearchPath on page 351). If any of the search directories contains a file with the sought name, resolution is complete. 

# 5.15.4 Operating System Specifics

File path arguments are case-insensitive on Windows and case sensitive on Linux and macOS. When debugging an application on a system that differs from the build platform, adjustments to the project file’s path resolution settings might be required in order for the debugger to be able to locate all files. 

# 5.16 Setting Up The Instruction Cache

All instruction-level debug features of Ozone require the debugger to perform an initial analysis of the machine code to be debugged. 

In cases where: 

• the debuggee’s machine code is fully accessible from the program file, 

• the debuggee’s machine code is fully accessible from target memory at the Startup Completion Point, 

the debugger will perform this analysis automatically and no user interaction is required. 

In all other cases, e.g. when: 

• a non-ELF program file is specified, 

• a secondary program image is in use, such as a bootloader, 

parts of the instruction cache may need to be initialized manually. For this purpose, Ozone provides the command Debug.ReadIntoInstCache (see Debug.ReadIntoInstCache on page 336). The preferred way to employ this command is to call it from project script function OnStartupComplete. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/19b36311-fda8-4490-a455-2ff2a591ffea/c47e4687024a48b5fb7a1858a2e37565793b6bddddf5518197ffad873497d8fa.jpg)


Instruction-level debug information which is unavailable due to an incompletely initialized instruction cache is indicated by a warning sign. 

When the instruction cache misses data for a particular code address range, Ozone will display a warning sign next to all affected GUI elements as shown above. 

# 5.17 Setting Up Trace

This section describes the configuration of trace within Ozone. For a general overview on trace with J-Link and J-Trace, please refer to the J-Link User Guide and SEGGER’s website . 

# 5.17.1 Trace Features Overview

Ozone’s trace features consist of the following elements: 

• Instruction Trace Window (see Instruction Trace Window on page 128) 

Timeline Window (see Timeline Window on page 165) 

• Code Profile Window (see Code Profile Window on page 106) 

• Execution Counters (see Code Execution Counters on page 55) 

# 5.17.2 Target Requirements

Ozone currently supports trace on the following MCU architectures: 

Cortex-M 

Cortex-A 

ARM’s Cortex MCU architecture principally enables two ways how trace data may be moved from the target to the PC: in a buffered (ETB) and a streaming (ETM) fashion. ETM trace has many advantages over ETB trace but also an extended hardware requirement (see Streaming Trace on page 197). 

# 5.17.2.1 Target Requirements for ETB Trace

Buffered trace requires the target to contain an embedded trace buffer (ETB). The trace buffer must be accessible to J-Link/J-Trace, i.e. accessible via the selected target interface. ETB-Trace otherwise poses no additional requirements on the hardware setup. 

# 5.17.2.2 Target Requirements for ETM Trace

Streaming trace requires the target CPU to contain an embedded trace macrocell (ETM) or a program trace macrocell (PTM). The trace data generated by these units is emitted via dedicated CPU pins. It is target dependent if these trace pins are present and to what type of debug header they are connected, if any. Most commonly, the trace pins are routed to a 19-pin Samtec FTSH “trace” header. 

# 5.17.3 Debug Probe Requirements

• ETB trace is supported by all J-Link and J-Trace models. 

• ETM trace requires a J-Trace PRO model to be employed. 

# 5.17.4 Trace Settings

• ETB trace does not need to be configured in Ozone. 

ETM trace has multiple configuration settings which can be edited via the Trace Settings Dialog (see Trace Settings Dialog on page 84) or via debugger commands as shown below. 

<table><tr><td>Command</td><td>Description</td><td>Default</td></tr><tr><td>Project.SetTraceSource</td><td>Selects the trace source to use. See Trace Sources on page 269 for the list of valid values.</td><td>none</td></tr><tr><td>Project.SetTracePortWidth</td><td>Specifies the number of trace pins provided by the target. Permitted values are 1, 2 and 4.</td><td>4</td></tr><tr><td>Project.SetTraceTiming</td><td>Configures the sampling delay of trace pin n (n=1...4). The valid value range is -5 to +5 nanoseconds at steps of 50 ps. See Project.SetTraceTiming on page 348 for further information.</td><td>2.0ns</td></tr><tr><td>Edit.Sys-Var(VAR_TRACE_MAX_INST_CNT)</td><td>Specifies the maximum number of instructions that Ozone can process and store during a streaming trace session.</td><td>10M</td></tr><tr><td>Edit.SysVar(VAR_TRACE_TIMES-TAMPS_ENABLED)</td><td>Specifies weather the target is to output (and J-Link/Ozone is to process) PC time-stamps multiplexed into the trace data stream.</td><td>1</td></tr><tr><td>Edit.Sys-Var(VAR_TRACE_CORE_CLOCK)</td><td>CPU frequency in Hz. Ozone uses this variable to convert instruction timestamps from CPU cycle count to time format (see VAR_TRACE_TIMESTAMPMS_ENABLED).</td><td>100kHz</td></tr></table>

# Note

When instruction timestamps are not required, the option should be disabled to enhance the overall tracing performance. 

# 5.18 Selective Tracing

# 5.18.1 Overview

Many ARM-Cortex targets allow trace data output to be limited to a set of user-defined program address ranges. When selective tracing is active, the target’s trace buffer is only filled with trace data that matches the configured constraints. This makes selective tracing particularly valuable on hardware setups with limited trace buffer size and no streaming trace capability. 

# 5.18.2 Hardware Requirements

It is to a high degree target dependent if selective tracing is supported and to what extent. A generic requirements overview cannot be given. Instead, refer to your MCU model’s user manual or contact the manufacturer when unsure about the capabilities of your target. 

Upon target connection, J-Link/J-Trace automatically detects if the target supports selective tracing and enables the debugger to use the feature when available. 

# 5.18.3 Tracepoints

Selective tracing is implemented in Ozone using start and stoptype tracepoints. Tracepoints can be toggled on program instructions and source lines just like ordinary breakpoints. Each matching pair of start and stop tracepoints marks an address range whose instructions are included in the target’s trace output. All instruction fetches occurring outside of tracepoint-configured address ranges will not generate trace data. 

# Tracepoint Imprecision

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/19b36311-fda8-4490-a455-2ff2a591ffea/18dd54effd589fa9e8a197dab9c3472b0bc56ba8953b1bb9509640f208d8b634.jpg)


An MCU possibly commands its tracepoints hardware unit asynchronously to its instruction execution unit. This means that trace data capture may be started and stopped a few cycles after the affiliated instruction has been fetched for execution. 

# 5.18.4 Scope

All of the features summarized in Trace Features Overview on page 210 are affected by selective tracing. 

# 5.19 Advanced Program Analysis And Optimization Hints

This section describes use-cases of advanced program analysis using the (streaming) instruction trace and code profiling capabilities of Ozone. For code profiling hardware requirements, see Hardware Requirements on page 212. 

# 5.19.1 Program Performance Optimization

# 5.19.1.1 Scenario

The user wants to optimize the runtime performance of the debuggee. 

To get an overview of the program functions in which most CPU time is spent, it is usually good to start by looking at the Code Profile Window and to sort its functions list according to CPU load: 

<table><tr><td>Function</td><td>Source Coverage</td><td>Inst. Coverage</td><td>Run Count</td><td>Load</td></tr><tr><td>OS_Idle</td><td>100.0% (2/2)</td><td>100.0% (3/3)</td><td>269</td><td>99.73% (1 119 886 169)</td></tr><tr><td>SysTick_Handler</td><td>50.0% (3/6)</td><td>77.6% (52/67)</td><td>13 367</td><td>0.07% (735 453)</td></tr><tr><td>vTraceStoreEvent1</td><td>21.4% (3/14)</td><td>51.1% (45/88)</td><td>14 307</td><td>0.06% (701 041)</td></tr><tr><td>OS_TICK_Handle</td><td>N/A</td><td>52.6% (30/57)</td><td>13 367</td><td>0.04% (428 280)</td></tr></table>

# Filtering Functions

In this example, the program spends 99% of its CPU time in the idle loop, which is not relevant for optimizations. To get a clear picture about where the rest of the CPU time is spent, the idle loop can be filtered from the code profile statistic. This can be done by selecting function OS_Idle and clicking on the context menu entry “Exclude”. 

# Filtering Instructions

A compiler may furthermore emit code alignment instructions (NOP’s) that are likewise not relevant for code optimization. NOP Instructions can be filtered from the code profile statistic by clicking on context menu entry “Exclude NOP Instructions” or via command Coverage.ExcludeNOPs (see Coverage.ExcludeNOPs on page 356). 

<table><tr><td>Function</td><td>Source Coverage</td><td>Inst. Coverage</td><td>Run Count</td><td>Load</td></tr><tr><td>SysTick_Handler</td><td>50.0% (3/6)</td><td>77.6% (52/67)</td><td>13 367</td><td>24.22% (735 453)</td></tr><tr><td>vTraceStoreEvent1</td><td>21.4% (3/14)</td><td>51.1% (45/88)</td><td>14 307</td><td>23.09% (701 041)</td></tr><tr><td>OS_TICK_Handle</td><td>N/A</td><td>52.6% (30/57)</td><td>13 367</td><td>14.11% (428 280)</td></tr><tr><td>JLINKMEM_Process</td><td>36.8% (7/19)</td><td>32.3% (20/62)</td><td>13 367</td><td>7.92% (240 610)</td></tr></table>

After filtering, the Code Profile Window shows where the application spends the remaining CPU time. Other functions which affect the CPU load but cannot be optimized any further can be filtered accordingly in order to find remaining functions worth optimizing. In this example, a quarter of the remaining CPU time is spend in function vTraceStoreEvent1. Let’s now assume the user wants to optimize the runtime of this function. By double-clicking on the function, the function is displayed within the Source Viewer. 

# Evaluating Execution Counters

The Source Viewer’s execution counters indicate that an assertion macro within function vTraceStoreEvent1 has been executed a significant amount of times. The Source Viewer also indicates that the last 3 instructions of the assertion macro have never been executed. This means that the assertion was always true when it was evaluated. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/19b36311-fda8-4490-a455-2ff2a591ffea/c41197a9c034405df4402d4f8560a187c6ac05a712a399d5a3b0d5e8c59fc652.jpg)


# Deriving Improvement Concepts

At this point, the user could think about removing the assertion or ensuring that the assertion is only evaluated when the program is run in debug mode. 

# Impact Estimation

To get an idea of the impact of the optimization, the execution counters may provide a first idea. In general, optimizing source lines which are executed more often can result in higher optimization. If the function code is fully sequential, i.e. if there are no loops or branches in the code, the impact can be estimated exactly. 

# Code Profile Status Information

The status information of the Code Profile Window displays the target’s actual instruction execution frequency. An instructions per second value that is significantly below the target’s core frequency may indicate that the target is thwarted by an excessive hardware IRQ load. 

Code Profile Instruction Count: 136 094 231 in 541.9s (251 142/s) 

Connected @ 2 MHz 

# 5.20 Debug Snapshots

The debug session and affiliated system state can be saved to / restored from a session file called debug snapshot. This includes: 

• RAM 

Flash 

CPU registers 

Selected Peripherals 

. Timeline 

Code Profile (Execution Counters) 

Data Graphs 

• Power Graphs 

Terminal Log 

Console Log 

Snapshots are saved and loaded using the Snapshot Dialog (see Snapshot Dialog on page 79). After loading a snapshot, all debug windows show the same information they did at the time the snapshot has been created. Snapshots can be loaded and observed in target-offline mode. This means that no hardware is required to load a snapshot, not even a J-Link or J-Trace. Snapshots are compressed using SEGGER’s emCompress software library. 

# 5.20.1 Use Cases

Typical use cases of snapshots are: 

• Snapshots allow customers to break away from a debug session with the ability to resume the session at a later point in time. 

• Snapshots allow easier reproduction and analysis of bugs, possibly by multiple parties on different Host-PCs. 

• Snapshots enhance Ozone’s teaching and demonstration capabilities in training sessions and conferences. 

# 5.20.2 Supported Architectures

Snapshots are currently supported on the following target architectures: 

Cortex-M 

# 5.20.3 Default System Restore

When a snapshot is loaded, target CPU registers and memory regions are restored in the order they appear within the snapshot. This order is identical to the order that was displayed by the Snapshot Dialog at the time the snapshot was saved. The default system state saved to snapshots consists of: 

all basic CPU registers, including FP registers. 

• all FLASH and RAM regions of the target as defined by J-Link’s MCU database. 

• all ELF program data sections with the allocatable flag (A) set. 

# 5.20.4 Advanced System Restore

In order to restore advanced system state such as (clocked) peripherals from a snapshot, it is generally necessary for users to program the exact sequence of restore operations. For this reason, any system or peripheral register stored within a snapshot is not automatically written to the target when a snapshot is loaded. Instead, users must program the specific way in which special-purpose registers are saved to and restored from snapshots as explained in section Snapshot Programming on page 255. 

# 5.20.5 The Scope of Snapshots

Snapshot store binary debug session data which cannot be easily or efficiently stored in a user-readable format. Snapshots do not replace any of Ozone’s existing configuration facilities. In particular, snapshots do not store nor replace: 

• Project settings such as Project.SetDevice or Target.PowerOn. 

• User file settings such as breakpoints and open documents. 

• User preferences and GUI settings. 

# 5.21 Remote Debugging

Ozone can connect to a remote J-Link/J-Trace debug probe to debug on a remote target. When debugging remotely, the J-Link/J-Trace debug probe is connected to a remote PC via the Ethernet host interface. 

# 5.21.1 Remote Debugging Over LAN

When the remote PC is on the same LAN as the PC hosting Ozone (host PC), it suffices to start a J-Link Remote Server on the remote PC and supply the IP address of the remote server within Ozone’s Host Interface Dialog (instead of the IP of the J-Link / J-Trace debug probe). The Host Interface Dialog is accessible via Ozone menu path Tools->Debug Settings->Host Interface. Note that J-Link Remote Server V6.53b and later also supports encrypted connections. 

# 5.21.2 Remote Debugging Over The Internet

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/19b36311-fda8-4490-a455-2ff2a591ffea/222e80b58b1cd9fda3bd8a5675897a35f23254e932bb1025478f7c377ab2a5c9.jpg)


When the remote PC is not on the same LAN as the host-PC, an intermediary tunnel server at SEGGER can be used to be mediate a connection for remote debugging. Both Ozone and the J-Link Remote Server then connect to this tunnel server instead of connecting to each other directly. 

For remote debugging via the J-Link Tunnel Server, the IP address field of Ozone’s host interface dialog expects a tunnel server credential of the form: 

tunnel:<Probe>[:<Password>[:<Server>]] 

where: 

<table><tr><td>Argument</td><td>Description</td></tr><tr><td>Probe</td><td>Either the serial number or nickname of the J-Link / J-Trace to connect to.</td></tr><tr><td>Password</td><td>Password that was used when the J-Link / J-Trace debug probe was registered with the Remote Server.</td></tr><tr><td>Server</td><td>Address or hostname of the tunnel server. For use when a tunnel server other than the SEGGER default tunnel server (jlink.segger.com, port 19020) is used.</td></tr></table>

The short credential variant tunnel:<Probe> can be used when the connection is to be established to the default J-Link Tunnel Server and is not password-protected. When debugging via the tunnel server, make sure that port 19020 is not blocked by a firewall. 


Examples


<table><tr><td>Input</td><td>Description</td></tr><tr><td>tunnel:932000:Pass123:jlink.segger.com</td><td>J-Link was registered by S/N, with a password, at jlink.segger.com</td></tr><tr><td>tunnel:MyJLink::jlink2.segger.com</td><td>J-Link was registered by Name, without a password, at jlink2.segger.com</td></tr><tr><td>tunnel:600100000:MyPassword123</td><td>J-Link was registered by S/N, with a password, at the default tunnel server.</td></tr></table>

# 5.22 Debugging via GDB Server

Ozone provides a GDB client that can connect to a GDB server which is attached to the target to be debugged. Both in the new project wizard as well as in the J-Link settings dialog the GDB server is available as an option to connect to the debug probe, alongside “USB” and “IP”. 

The GDB server is specified by means of its IP-address and port number. If the GDB server runs on the same host as Ozone, setting the IP-address to localhost will be sufficient. In that case the default port-number 2331 will be used. Of course, 127.0.0.1:2331 can also be used. 

By adding the command Project.SetHostIF (“GDB_Server”, “localhost:2331”); to the function OnProjectLoad, the setting will be made permanent. 

# 5.22.1 Automatically starting GDB Server

It is possible to automatically start the GDB server on the local machine when the debug session is started. For doing so, the command starting the GDB server must be added to the Ozone project script function BeforeTargetConnect. Here is an example command line starting the J-Link GDB server to debug a target application on the SEGGER trace reference board: 

Process.Exec(“C:/Program Files/SEGGER/JLink/JLinkGDBServer.exe”, “-select USB -device STM32F407VE -endian little -if SWD -speed 4000 -noir -LocalhostOnly -port 2331 -singlerun”, 0); 

This command line tells the J-Link GDB Server how to connect to the J-Link or J-Trace via USB and provides target details such as device name and endianess as well as connection details such as the target interface and the interface speed. For further information on the command line parameters used in this example please refer to the documentation of the J-Link GDB server. 

In this example the GDB server is started such that it automatically closes once the GDB client closes the connection. This will have the effect that the GDB server closes automatically once the debug session is ended. If the GDB server does not automatically close, it needs to be closed manually. Otherwise, with the start of the next debug session, a new instance of the GDB server may be started, which is likely to collide with the existing instance. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/19b36311-fda8-4490-a455-2ff2a591ffea/3cf94e86395041997f8787ebdc0859d8c8948c967f2e6fdde076aeef61ff5bf6.jpg)


# 5.22.2 3rd Party Debug Probe Support

By making use of a GDB server, Ozone can also connect to 3rd party debug probes. Depending on the functionality provided by the GDB server some features Ozone offers may not be supported, thus limiting the end-user experience. 

# 5.22.3 GDB Remote Protocol Log

Ozone communicates with the GDB server using the GDB remote protocol. This communication can be logged into a file. The command Project.SetJLinkLogFile will enable that logging. Due to performance reasons, huge commands and responses will not be written to the file - they are replaced by short placeholder messages. 

Commands sent by Ozone to the GDB server are prepended with a >, responses sent by the GDB server to Ozone are prepended with a <. Hex-encoded messages are visible in clear text as well, they are prepended with >> or <<, respectively. 

# 5.22.4 GDB server types

Some GDB servers add extensions to the GDB remote protocol, thus granting access to functionality otherwise not reachable. Even though the GDB remote protocol specifies how to handle such extensions in case the extension is not supported, not all GDB servers adhere to the spec srictly. To avoid overwhelming GDB servers with such extensions the user can specify which GDB server type is being used. This is controlled via the system variable VAR_GDB_SERVER_TYPE (see GDB Server Type on page 272) which is accessible in the System Variable Editor. 

The system variable is evaluated during the early phase of the debug session, where the connection to the GDB server is established and the mutual capabilities are negotiated. Changing the system variable during an active debug session may not have an immediate effect. The change may become effective only after a new debug session is started. 

# 5.23 Messages And Notifications

This section provides a brief description of Ozone’s application message and user notification system. 

# 5.23.1 Message Format

The format of Ozone application messages is <type>(<code>): <message>, where <type> is either error or warning and <code> is a unique message number. 

# 5.23.2 Message Codes

Section Errors and Warnings on page 283 lists all user-visible error and warning messages by their code and provides an overview of the cause and possible solution to each exception. 

# 5.23.3 Logging Sinks

Application messages are output to any of the following destinations: 

Ozone’s Console Window 

• Debug Console 

Application Logfile 

Application messages printed to the Console Window have the highest priority and become immediately noticeable to the user. 

The allocation of message types to logging sinks is depicted in the table below. 

<table><tr><td>Message Type</td><td>Ozone Console</td><td>Debug Console</td><td>Logfile</td></tr><tr><td>Error</td><td>x</td><td>x</td><td>x</td></tr><tr><td>Warning (important)</td><td>x</td><td>x</td><td>x</td></tr><tr><td>Info (important)</td><td>x</td><td>x</td><td>x</td></tr><tr><td>Warning</td><td></td><td>x</td><td>x</td></tr><tr><td>Info</td><td></td><td>x</td><td>x</td></tr></table>

# 5.23.4 Debug Console

When Ozone is started with command line argument -debug, a debug console will open next to the Main Window. The debug console displays all application messages of lower significance that would otherwise only be visible to the software developer. 

# 5.23.5 Application Logfile

The global logfile storing all application messages is disabled per default. It can be enabled via command line argument -logfile <path> (see Command Line Arguments on page 279). 

# 5.23.6 Other Logfiles

Messages output to the Console Window or Terminal Window can additionally be logged to a separate logfile (see Project.SetConsoleLogFile on page 353 and Project.SetTerminal-LogFile on page 353). 

In case of connecting to a GDB server the command Project.SetJLinkLogFile on page 352 will have the effect that the communication between GDB client and GDB server is written to a log file. 

# 5.24 File Path Arguments

This section explains the rules pertaining to file path input. 

Ozone obtains user file path input via multiple channels, such as: 

export dialogs 

command arguments 

console prompt 

Regardless of the input channel, a file path argument is processed in the following globally consistent way: 

A file path may be specified either as an absolute or as a relative path. In the latter case, the path is relative to the project file directory. If the project file directory does not exist, the path is relative to the system’s current working directory. 

File path arguments may include Ozone directory macros, environment variables and cd-up (..) macros (see Directory Macros on page 281 and Environment Variables on page 281). 

User preference PREF_AUTO_CREATE_DIR_PATHS governs if the output directory path will be automatically created when it does not exist. 

• The letter casing of file paths is only relevant on macOS and Linux. 

• A file path must end with a file name and a file extension. The file extension can be omitted when explicitly indicated within this user guide. 

When Ozone tries to open a file for reading using an invalid path argument that does not point to a file or directory, the debugger tries to resolve the file path as described in File Path Resolution Sequence on page 207. When the path could be successfully resolved, it replaces the user input. 

# 5.25 Other Debugging Activities

This section describes all debugging activities that were not covered by the previous sections. 

# 5.25.1 Finding Text Occurrences

Text patterns within source code documents may be located using the Find In Files Dialog (see Find In Files Dialog on page 71). This dialog supports regular expressions and standard text search options. 

Text patterns within the content of the Instruction Trace Window may be located using the Find In Trace Dialog (see Find In Trace Dialog on page 73). This dialog supports regular expressions and standard text search options. 

When a text pattern is to be found within the active document, users may furthermore resort to the convenient Quick Find Widget (see Quick Find Widget on page 92). The quick find widget can be used alternatively to locate a particular function, global variable or source code file of the debuggee. 

The Find In Trace Dialog is provided to locate text patterns within Instruction Trace Window content. 

# 5.25.2 Saving And Loading Memory

Ozone enables users to store target memory content to a binary data file and vice versa. 

# Memory-To-File

Target memory blocks can be saved (dumped) to a binary data file via command Target.SaveMemory (see Target.SaveMemory on page 361) or via the Save Memory Dialog (see Memory Dialog on page 137). 

# File-To-Memory

File contents can be downloaded to target memory via command Target.LoadMemory (see Target.LoadMemory on page 362) or via the Load Memory Dialog (see Memory Dialog on page 137). 

# 5.25.3 Relocating Symbols

To allow the debugging of runtime-relocated programs such as bootloaders, Ozone provides command Project.RelocateSymbols (see Project.RelocateSymbols on page 352). This command shifts the absolute addresses of a set of program symbols by a constant offset. It can thus be used to realign symbol addresses to a modified program base address. Symbol relocation must be specified before the program file is opened. 

# 5.25.4 Closing the Debug Session

The debug session can be closed via command Debug.Stop (see Debug.Stop on page 331). The action can be executed from the Debug Menu or by pressing the hotkey Shift-F5. 

# 5.25.5 Interworking with External Applications

Ozone can spawn processes and execute external applications. The exit code of the application can be used in Ozone for further processing and textual poutput created by the application on standard output channels (such as stdout and stderr) is captured and displayed in Ozone’s console window. The preferences dialog allows specifying the colors for such messages in the console window. 

A timeout duration can be specified. If the application does not terminate within that time limit, the application is killed by Ozone. 

Applications can be launched in 2 ways: 

Waiting for termination: The application is started and Ozone waits until the application terminates. Ozone supports starting only a single process at a time this way. Another application can be started only after the previous application terminated. 

Fire-and-forget: The application is started without Ozone waiting for its termination. The exit code of the application is not available in Ozone and textual outputis neither captured nor displayed in the console window. Multiple applications can be started this way at the same time. 

For this feature the command Process.Exec (see Process.Exec on page 339) is used. When launching the application, the following information must be provided: 

• The application’s name as it is used to start the application from the OS shell’s command line. The path information may be included. 

The argument list as it would be specified when starting the application from the OS shell. The argument list must be provided in a single string containing all arguments separated by whitespaces. 

• The Timeout. This is the expected execution time in milliseconds after which the process will be killed in case the application did not termiante beforehand. 

Quotes in the file name and/or arguments need to be escaped with a preceeding backslash, i.e. ’\“’ must be used. 

# Chapter 6

# Scripting Interface

This chapter describes Ozone’s scripting interface. The scripting interface enables users to: 

reprogram key debug operations 

incorporate a bootloader into Ozone’s startup sequence 

• extend Ozone’s target application insight via RTOS awareness plugins 

support custom instructions 

among other applications. 

# 6.1 Project Script

Ozone project scripts (*.jdebug) contain user-implemented script functions that the debugger executes upon entry of defined events or debug operations. By implementing script functions, users are able to reprogram key operations within Ozone such as the hardware reset sequence that puts the target into its initial state. 

It is also possible to use functions inside the project script as macros for complex command sequences. For details please refer to User Functions on page 228. 

# 6.1.1 Script Language

Ozone project scripts are written in a simplified C language that supports most C language constructs such as functions and control structures. 

# Types

The following types and type definitions can be used within project scripts: 

<table><tr><td>int</td><td>__int64</td><td>U64</td><td>I64</td></tr><tr><td>short</td><td>__int32</td><td>U32</td><td>I32</td></tr><tr><td>char</td><td>__int16</td><td>U16</td><td>I16</td></tr><tr><td>void</td><td>__int8</td><td>U8</td><td>I8</td></tr></table>

as well as pointers to − and arrays of − the types listed above. 

# Type Modifiers

The following type modifiers can be used within project scripts: 

signed 

unsigned 

static 

const 

# Operators

Ozone project scripts support all binary and unary C operators with the exception of the unary increment and decrement operators. 

# Syntax Constraints

The following syntax constraints apply to project scripts: 

constants must be declared and initialized in the same line. The value of a constant cannot be altered after declaration. 

constants must be declared in the global scope. Declaring a constant in a script function is not supported. 

variables must be declared before they can be initialized. 

• local variable declarations have to be placed on top of the function body before all other code. 

quotes in strings need to be escaped with a preceeding backslash. 

# Note

Escaped quotes are supported only by a selection of commands. In case a command supports escaped quotes there is a note in the respective command’s documentation. 

# 6.1.2 Script Structure

On a top level, there are 3 structural elements within a project script: 

# Global Variable Declarations

```txt
static unsigned int _PC; 
```

# Global Constant Value Definitions

```txt
__constant unsigned int PC_OFFSET = 4; 
```

# Note

Constants are allowed only as global symbols. Local symbols, e.g. in the context of a user function, are not supported 

# Function Definitions

```dart
void AfterTargetReset(void) {
    Target.WriteU32(0x40004002, 0xFF);
} 
```

All other script code must be contained within script functions. In addition, global constants can be defined using command Script.DefineConst (see Script.DefineConst on page 323). 

# 6.1.3 Script Functions Overview

Project file script functions belong to three different categories: event handler functions, process replacement functions and user functions. Each script function may contain C code that configures the debugger in some way or replaces a default operation of the debugging workflow. The different function categories are described below. 

A script function may implement local variables but not local constants. Constants must always be in the global scope. Global constants can be referenced from within script functions. 

# 6.1.4 Event Handler Functions

Ozone defines a set of event handler functions that the debugger executes upon entry of specific debug events. The Table below lists the event handler functions and their associated events. The event handler function OnProjectLoad must be present in a project file. All other functions are optional. 

<table><tr><td>Event Handler Function</td><td>Description</td></tr><tr><td>void OnProjectLoad();</td><td>Executed when the project file is opened.</td></tr><tr><td>void AfterProjectLoad();</td><td>Executed after the project file is opened.</td></tr><tr><td>void OnStartupComplete();</td><td>Executed when the Startup Completion Point was reached.</td></tr><tr><td>void OnDebugStartBreakSymbolReached();</td><td>Executed when the symbol to be stopped at during startup was reached.</td></tr><tr><td>void BeforeTargetReset();</td><td>Executed before the target is reset.</td></tr><tr><td>void AfterTargetReset();</td><td>Executed after the target was reset.</td></tr><tr><td>void BeforeTargetDownload();</td><td>Executed before the program file is downloaded.</td></tr><tr><td>void AfterTargetDownload();</td><td>Executed after the program file was downloaded.</td></tr><tr><td>void BeforeTargetConnect();</td><td>Executed before a connection to the target is established.</td></tr><tr><td>void AfterTargetConnect();</td><td>Executed after a connection to the target was established.</td></tr><tr><td>void BeforeTargetDisconnect();</td><td>Executed before the debugger disconnects from the target.</td></tr><tr><td>void AfterTargetDisconnect();</td><td>Executed after the debugger disconnected from the target.</td></tr><tr><td>void AfterTargetHalt();</td><td>Executed after the target processor was halted.</td></tr><tr><td>void BeforeTargetResume();</td><td>Executed before the target processor is resumed.</td></tr><tr><td>void OnSnapshotLoad();</td><td>Executed when a debug snapshot is loaded.</td></tr><tr><td>void OnSnapshotSave();</td><td>Executed when a debug snapshot is saved.</td></tr><tr><td>void OnError(char* sEr-rorMsg);</td><td>Executed when an error occurred.</td></tr></table>

# 6.1.5 User Functions

Users are free to add custom functions to the project file. These “helper” or user functions are not called by the debugger directly; instead, user functions need to be called from other script functions. 

User functions can also be called via the command Script.Exec (to be entered into the Command Prompt in the Console Window), or via the Custom Toolbar. Thus user functions may serve as macros for complex sequences of steps: The sequence needs to be implemented into a user function so it can be executed each time the respective button in the Custom Toolbar is clicked. 

User functions may also be linked to a break point, so they are invoked each time the breakpoint is taken. This can be used for automation purposes but also for smarter triggering, by evaluating complex conditions inside the function and resuming execution of the target in case they are not met. Details on that topic can be found in the section Breakpoint Callback Functions on page 193. 

# 6.1.6 Debugger API Functions

In the context of project script files, any user action that has a text command is referred to as an API function or API command (see Action Tables on page 43). API functions can be called from project script files to execute specific functions of the debugger and to exchange data with the debugger. In short, API functions resemble the debugger’s programming interface (or API). 

# 6.1.7 Process Replacement Functions

Ozone defines 4 script functions that can be implemented within the project file to replace the default implementations of certain debug operations. The behavior that is expected from process replacement functions is described in this section. 

<table><tr><td>Process Replacement Function</td><td>Description</td></tr><tr><td>void DebugStart( );</td><td>Replaces the default debug session startup routine.</td></tr><tr><td>void TargetReset( );</td><td>Replaces the default target hardware reset routine.</td></tr><tr><td>void TargetConnect( );</td><td>Replaces the default target connection routine.</td></tr><tr><td>void TargetDownload( );</td><td>Replaces the default program download routine.</td></tr></table>

# 6.1.7.1 DebugStart

When script function DebugStart is present in the project file, the default startup sequence of the debug session is replaced with the operation defined by the script function. 

# Startup Sequence

The table below lists the different phases of Ozone’s default debug session startup sequence (see Download & Reset Program on page 184). The last column of the table indicates the process replacement function that can be implemented to replace a particular phase of the startup sequence. The complete startup sequence can be replaced by implementing the script function DebugStart. 

<table><tr><td>Startup Phase</td><td>Description</td><td>Process Replacement Function</td></tr><tr><td>Phase 1: Connect</td><td>A connection to the target is established via J-Link/J-Trace.</td><td>TargetConnect</td></tr><tr><td>Phase 2: Breakpoints</td><td>Pending (data) breakpoints that were set in offline mode are applied.</td><td></td></tr><tr><td>Phase 3: Reset</td><td>A hardware reset of the target is performed.</td><td>TargetReset</td></tr><tr><td>Phase 4: Download</td><td>The debuggee is downloaded to target memory.</td><td>TargetDownload</td></tr><tr><td>Phase 5: Finish</td><td>The initial program operation is performed (see Initial Program Operation on page 184).</td><td></td></tr></table>

# Flow Chart

Appendix Startup Sequence Flow Chart on page 282 provides a graphical flowchart of the startup sequence. Most notably, the flowchart illustrates at what points during the startup sequence certain event handler functions are called (see Event Handler Functions on page 227). 

# Breakpoint Phase

Phase 2 (Breakpoints) of the default startup sequence is always executed implicitly after the connection to the target was established. 

# Writing a Custom Startup Routine

A custom startup routine that performs all phases of the default sequence but the initial program operation is displayed below. 

```txt
void DebugStart (void) {
    Exec.Connect();
    Exec.Reset();
    Exec.Download("C:/examples/keil/stm32f103/blinky.axf");
} 
```

# 6.1.7.2 TargetConnect

When script function TargetConnect is present in the project file, the debugger’s default target connection behavior is replaced with the operation defined by the script function. 

# 6.1.7.3 TargetDownload

When script function TargetDownload is present in the project file, the debugger’s default program download behavior is replaced with the operation defined by the script function. 

# Writing a Multi-Image Download Routine

An application that requires the implementation of a custom download routine is when one or multiple additional program images (or data files) need to be downloaded to target memory along with the debuggee. A corresponding implementation of the script function TargetDownload is illustrated below. 

```txt
/**********************************************************************
*
* TargetDownload
*
* Function description
* Downloads an additional program image to target memory
*
**********************************************************************
*/
void TargetDownload(void) {
    Util.Log("Downloading Program.");
    // 1. Download the debuggee
    Exec.Download();
    // 2. Download the additional program image
    Target.LoadMemory("C:/AdditionalProgramData.hex", 0x20000400);
} 
```

Using command “Exec.Download” to perform the download guarantees that there will be no script function recursion (see Download Behavior Comparison on page 198). 

# 6.1.7.4 TargetReset

When script function TargetReset is defined within the project file, the debugger’s default target hardware reset operation is replaced with the operation defined by the script function. 

# J-Link Reset Routine

Ozone’s default hardware reset routine is based on the J-Link/J-Trace firmware routine “JLINKARM_Reset”. Please refer to the J-Link User Guide for details on this routine and its target-dependent behavior. 

# Writing a Reset Routine for RAM Debug

A typical example where the J-Link/J-Trace hardware reset routine must be replaced with a custom reset routine is when the debuggee is downloaded to a memory address other than zero, for example the RAM base address. 

# Problem

The standard reset routine of the firmware assumes that the debuggee’s vector table is located at address 0 (Cortex-M) or that the initial PC is 0 (Cortex-A/R, Legacy ARM). As this is not true for RAM debug, the reset routine must be replaced with a custom implementation that initializes the PC and SP registers to correct values. 

# Solution

A custom reset routine for RAM debug typically first executes the default J-Link hardware reset routine. This ensures that tasks such as pulling the target’s reset pin and halting the processor are performed. Next, a custom reset routine needs to initialize the PC and SP registers so that the target is ready to execute the first program instruction. 

# Example

The figure below displays the typical implementation of a custom hardware reset routine for RAM debug on a Cortex-M target. This implementation is included in all project files generated by the Project Wizard that are set up for a Cortex-M target device. 

```lisp
/******************************************************************************************
* 
```

```c
* TargetReset
*
* Function description
* Resets a program downloaded to a Cortex-M target's RAM section
*
******************************************************************************************
*/
void TargetReset(void) {
    unsigned int SP;
    unsigned int PC;
    unsigned int ProgramAddr;

    Util.Log("Performing custom hardware reset for RAM debug.");
    ProgramAddr = 0x20000000;

    // 1. Perform default hardware reset operation
    Exec.Reset();

    // 2. Initialize SP
    SP = Target.ReadU32(ProgramAddr);
    Target.SetReg("SP", SP);

    // 3. Initialize PC
    PC = Target.ReadU32(ProgramAddr + 4);
    Target.SetReg("PC", PC);
} 
```

# 6.1.8 Executing Script Functions

Ozone provides the command Script.Exec (see Script.Exec on page 322) that enables users to execute individual project script functions from the Command Prompt (see Command Prompt on page 111). 

# 6.2 Disassembly Plugin

A disassembly plugin adds support for custom instructions to Ozone. It enables users to debug and analyze a program containing custom instructions without limitations. 

In particular, a disassembly plugin: 

enables the disassembly of custom instructions within the Disassembly Window (see Disassembly Window on page 117). 

enables all features of Ozone that rely on numerical instruction information to process custom instructions and output accurate results. 

An example for the latter case is the Call Graph Window. This debug window requires knowledge about the branch destination PC for all branch-type instructions in order to build function call graphs. 

# 6.2.1 Script Language

Disassembly plugins are written in JavaScript. All of JavaScript’s basic language constructs are supported. The following restrictions apply: 

• All script code must be contained within functions. 

• Exception handling (throw, try, catch) is not supported. 

# 6.2.2 Loading the Plugin

Command Project.SetDisassemblyPlugin loads a disassembly plugin. When this command is added to project script function OnProjectLoad, the plugin will be loaded each time the project is opened (see Project.SetDisassemblyPlugin on page 343). 

Users may alternatively execute action Set Script of the disassembly window context menu in order to load a disassembly plugin. When executed, this action will also edit the project file accordingly. 

# 6.2.3 Script Functions Overview

A disassembly plugin consists of 3 predefined functions: 

<table><tr><td>Function</td><td>Description</td><td>Executed When</td></tr><tr><td>init</td><td>performs initialization tasks</td><td>plugin load</td></tr><tr><td>printInstAsm</td><td>Returns the disassembly text of a custom (or overridden) instruction</td><td>on-demand</td></tr><tr><td>getInstInfo</td><td>Returns numeric information about a custom (or overridden) instruction, such as the PC branched to</td><td>program file load</td></tr></table>

The implementation of each function is optional. 

Next to the predefined script functions, users are free to add their own functions to disassembly plugins in order to structure the code. 

# 6.2.4 Debugger API

Ozone defines a set of commands that can be called from disassembly plugins to communicate and exchange data with the debugger. These commands are implemented as methods of Ozone’s JavaScript API classes: 

<table><tr><td>Class</td><td>Description</td></tr><tr><td>Debug</td><td>Provides methods that query information from the debugger.</td></tr><tr><td>TargetInterface</td><td>Provides methods that read or write target memory and registers.</td></tr></table>

The following API commands are of particular importance for the development of disassembly plugins: 

<table><tr><td>Command</td><td>Description</td><td>Typical Application</td></tr><tr><td>Debug.enableOverrideInst</td><td>Overrides a known instruction</td><td>called from function init</td></tr><tr><td>Debug symbolism</td><td>Returns the name of a symbol</td><td>Obtain the label of a branch instruction</td></tr><tr><td>TargetInterface.peekBytes</td><td>Reads target memory data</td><td>Obtain the word at the access location of a load/store instruction</td></tr></table>

An example-based description of the API classes can be found in section Writing the Disassembly Plugin on page 233. A formal description is given by section JavaScript Classes on page 383. 

# 6.2.5 Writing the Disassembly Plugin

This section provides an example implementation which adds support for a custom instruction on a RI5CY RISC-V MCU core. 

# 6.2.5.1 init

A disassembly plugin implementation typically starts with script function init. This function is called when the disassembly plugin is loaded. The main purpose of function init is to provide a place where instruction overrides using command Debug.enableOverrideInst can be defined. An instruction override enables users to alter the disassembly and numerical information of a known instruction. 

```txt
/******************************************************************************************
*
*    init
*
* Function Description
*    Called by Ozone when the script was loaded
*    (i.e. when command "Project.SetDisassemblyPlugin" was executed).
*
*    Typical usage: executes one or multiple "Debug.enableOverrideInst"
*    commands which define the instructions whose default disassembly
*    is to be overridden by this plugin.
*
* Return Value
*    0 on success, -1 on error
*/
function init() {
    var aInst = new Array();
    var aMask = new Array();
    //
    // This plugin overrides instruction "ADDI sp, sp, -16" (0x1141):
    //
    aInst[0] = 0x41;
    aInst[1] = 0x11;
    aMask[0] = 0xFF; // all encoding bits are relevant
    aMask[1] = 0xFF; // all encoding bits are relevant

Debug.enableOverrideInst(aInst, aMask);
return 0;
} 
```

This example implementation of init overrides the instruction with integer encoding 0x1141. 

# 6.2.5.2 printInstAsm

Next, we implement function printInstAsm in order to: 

• provide the disassembly of custom instruction “P.BEQIMM” 

provide the disassembly of overridden instruction 0x1141 

```javascript
/**********************************************************************
*    printInstAsm
*
* Function Description
*    Prints the assembly code of an instruction.
*
* Function Parameters
*    Addr: instruction address (type: U64).
*    aInst: instruction bytes (type: byte array).
*    Flags: basic info about the instruction required for analysis.
*
* Return Value
*    assembly code string of format: <mnemonic>\t< operands>\t;<comment>.
*    undefined if the input instruction is not supported by this plugin.
*/
function printInstAsm(Addr, aInst, Flags) {
    if (aInst.length == 4) {
    //
    // convert byte array "aInst" to integer "Encoding"
    //
    var Encoding = (aInst[3]<<24) | (aInst[2]<<16) | (aInst[1]<<8) | aInst[0];
    if ((Encoding & 0x707F) == 0x2063) { // opcode == "P.BEQIMM" ?
    //
    // "P.BEQIMM" is a PC-relative conditional branch
    //
    // Operation:
    // If (Rs1 == Imm5) branch to Addr + (Imm12 << 1).
    //
    var sInst = "P.BEQIMM\t" + regName(Rs1) + ", " + Imm5 + ", " + Imm12;
    var sSymbol = Debug.getSymbol(Addr + (Imm12 << 1));
    return sInst + "\t; " + sSymbol;
    }
} else if (aInst.length == 2) {
    var Encoding = (aInst[1] << 8) | aInst[0];
    if (Encoding == 0x1141) { // "ADDI sp, sp, -16" ?
    return "ADDI\tsp, sp, -0x10";
    }
}
return undefined;
} 
```

The above example of function printInstAsm executes a single debugger API command with Debug.getSymbol. This command returns the name of the symbol at or preceding the input address. The symbol name is appended as comment to the returned assembly code text. Function regName is a user-defined script function which returns the name of a RISC-V register. The extraction of fields Imm5 and Imm12 from the encoding has been omitted from this example to improve readability. 

# 6.2.5.3 getInstInfo

We also want the disassembly plugin to provide numerical information about custom instruction “P.BEQIMM” to Ozone, such as the branch destination PC. This will allow Ozone to assemble and display correct information in areas that are based on numerical instruction information, such as the Call Graph Window. 


The plugin delivers numerical instruction information to Ozone via script function getInstInfo.


```txt
/**********************************************************************
*    getInstInfo
*
* Function Description
*    Returns numerical information about an instruction.
*
*    Used by Ozone to generate timeline stacks and call-graphs,
*    among other applications.
*
* Function Parameters
*    Addr: instruction address (type: U64)
*    aInst: instruction data bytes (type: byte array)
*    Flags: basic info about the instruction required for analysis.
*
* Return Value
*    undefined if the input instruction is not supported by this plugin.
*    otherwise a javascript object corresponding to C structure INST_INFO:
*
* struct INST_INFO {
*    U32 Mode; // instruction execution mode (for ex. THUMB or ARM)
*    U32 Size; // instruction byte size
*    U64 AccessAddr; // access address (load/store location, branch dest.)
*    int StackAdjust; // Difference of SP before and after inst. execution
*    U32 Flags; // binary instruction information
* }
*/
function getInstInfo(Addr, aInst, Flags) {
    if (aInst.length == 4) {
    //
    // convert byte array "aInst" to integer "Encoding"
    //
    var Encoding = (aInst[3]<<24) | (aInst[2]<<16) | (aInst[1]<<8) | aInst[0];
    if ((Encoding & 0x707F) == 0x2063) { // opcode == "P.BEQIMM" ?
    var InstInfo;
    InstInfo = new Object();
    InstInfo.Size = 4;
    InstInfo.Mode = 0;
    InstInfo.StackAdjust = 0;
    InstInfo.AccessAddr = Addr + Imm12;
    InstInfo.Flags = 0x0888; // IsBranch | IsConditional | IsFixedAddress
    return InstInfo;
    } // if opcode == "P.BEQIMM"
    } // if aInst.length == 4
return undefined;
} 
```

as demonstrated in the example above, numerical instruction information is returned as a JavaScript object containing a predefined set of members. The member names are fixed and must match the example. The 32 bit unsigned Flags member of the object has the following bit field layout: 


InstInfo.Flags


<table><tr><td>Field</td><td>Pos</td><td>Len</td><td>Description</td></tr><tr><td>IsValid</td><td>0</td><td>1</td><td>InstInfo.Flags is not initialized when this field is 0</td></tr><tr><td>IsCtrlTransfer</td><td>1</td><td>1</td><td>Instruction possibly alters the PC</td></tr><tr><td>IsSoftIRQ</td><td>2</td><td>1</td><td>Instruction is a software interrupt request</td></tr><tr><td>IsBranch</td><td>3</td><td>1</td><td>Instruction is a simple branch (B, JMP, ...)</td></tr><tr><td>IsCall</td><td>4</td><td>1</td><td>Instruction is a function call (Branch with Link, BL, CALL, ...)</td></tr><tr><td>IsReturn</td><td>5</td><td>1</td><td>Dedicated return instruction or return-style branch (e.g. POP PC)</td></tr><tr><td>IsMemAccess</td><td>6</td><td>1</td><td>Instruction reads from or writes to memory</td></tr><tr><td>IsFixedAddress</td><td>7</td><td>1</td><td>Branch or access address is fixed (absolute or PC-relative)</td></tr><tr><td>IsBP</td><td>8</td><td>1</td><td>Instruction is a SW breakpoint</td></tr><tr><td>IsSemiHosting</td><td>9</td><td>1</td><td>Instruction could be a semihosting instruction</td></tr><tr><td>IsNOP</td><td>10</td><td>1</td><td>Instruction is a NOP</td></tr><tr><td>IsConditional</td><td>11</td><td>1</td><td>Instruction is conditionally executed</td></tr><tr><td>Condition</td><td>12</td><td>4</td><td>Condition if conditionally executed</td></tr></table>

The field Condition is currently unused. 

This concludes the plugin example. We have seen that from a top-level perspective, a disassembly plugin consists of 3 predefined functions. 

# 6.2.6 The Flags Parameter

The 32 bit unsigned Flags parameter of script functions printInstAsm and getInstInfo provides basic instruction information required for disassembly and analysis. The interpretation of this parameter depends on the target architecture, as explained below. 


6.2.6.1 Flags on ARM


<table><tr><td>Value</td><td>Meaning</td></tr><tr><td>0</td><td>Address is contained within a (code-inline) data segment</td></tr><tr><td>1</td><td>Address is contained within an AArch32 thumb code segment</td></tr><tr><td>2</td><td>Address is contained within an AArch32 ARM code segment</td></tr><tr><td>3</td><td>Address is contained within an AArch64 code segment</td></tr></table>

# 6.2.6.2 Flags on RISC-V

The Flags parameter currently has no meaning on RISC-V. 

# 6.3 RTOS Awareness Plugin

By implementing an RTOS-awareness plugin, users are able to add a task list and other RTOS-specific debug information to the RTOS Window (see RTOS Window on page 151). An RTOS plugin may furthermore enable Ozone to show the execution context of any suspended or interrupted task within the Registers, Call Stack and Local Data windows. 

# 6.3.1 Script Language

RTOS awareness plugins are written in JavaScript. All of JavaScript’s basic language constructs are supported. The following restrictions apply: 

• All script code must be contained within functions. 

• Exception handling (throw, try, catch) is not supported. 

# 6.3.2 Loading the Plugin

Command Project.SetOSPlugin loads an RTOS plugin. When this command is added to project script function OnProjectLoad, the plugin will be loaded each time the project is opened (see Project.SetOSPlugin on page 343). 

When an RTOS plugin is loaded, the entry for the RTOS Window will become active in the the debuggers View Menu (see View Menu on page 46). 

# 6.3.3 Script Functions Overview

Ozone defines the prototypes of 6 script functions that serve specific purposes and that are executed upon entry of specific events. 

<table><tr><td>Function</td><td>Description</td><td>Executed When</td></tr><tr><td>init</td><td>initializes the RTOS Window</td><td>program file load</td></tr><tr><td>update</td><td>updates the RTOS Window</td><td>program execution halt</td></tr><tr><td>getregs</td><td>returns the register set of a task</td><td>task context activation</td></tr><tr><td>getname</td><td>returns the name of a task</td><td>program execution halt</td></tr><tr><td>getOSName</td><td>returns the name of the RTOS</td><td>program file load</td></tr><tr><td>gettls</td><td>returns the base address of a task&#x27;s thread local storage</td><td>program execution halt</td></tr><tr><td>getContextSwitchAddrs</td><td>returns information about all RTOS kernel functions that perform a task switch</td><td>program file load</td></tr></table>

The implementation of function update is obligatory while all other functions may be omitted from a plugin implementation. 

Next to the predefined script functions, users are free to add their own functions to RTOS scripts in order to structure the code. 

# 6.3.4 Debugger API

Ozone defines a set of functions that can be called from RTOS scripts to communicate and exchange data with the debugger. These functions are implemented as methods of Ozone’s JavaScript API classes: 

<table><tr><td>Class</td><td>Description</td></tr><tr><td>Debug</td><td>Provides methods that query information from the debugger.</td></tr><tr><td>Threads</td><td>Provides methods that control and edit the RTOS Window.</td></tr><tr><td>TargetInterface</td><td>Provides methods that read or write target memory and registers.</td></tr></table>

An example-based description of the API classes can be found in section Writing the RTOS Plugin on page 238. A formal description is given by section JavaScript Classes on page 383. 

# 6.3.5 Writing the RTOS Plugin

The examples presented in this section assume that the debuggee defines a recursive task control block structure similar to the following type definition: 

```txt
TCB {
    U32* pStack; // memory address of the task stack
    U32* pTLS; // base address of the task's thread local storage
    TCB* pNext // memory address of the next TCB
};
... 
```

# 6.3.5.1 init

An RTOS plugin implementation typically starts with script function init − this function is expected to set up all RTOS informational views of the RTOS Window so that RTOS information can be quickly updated once the debug session is running. 

```txt
/******************************************************************
*
*    init
*
* Function description
*    Initializes all RTOS informational views of the RTOS Window.
*
******************************************************************
*
function init()
{
    // Init the task table
    Threads.newqueue("Tasks");
    Threads percentColumns("Name", "Priority", "Status", "Timeout");
    Threads percentSortByNumber("Priority");
    Threads percentColor("Status", "Ready", "Executing", "Waiting");

    / Init the timers table
    Threads.newqueue("Timers");
    Threads percentColumns("Name", "Priority", "Interval");
    Threads percentSortByNumber("Priority");
    Threads percentSortByNumber("Interval");
} 
```

Threads.newqueue appends a new table to the RTOS Window and activates it. When the table already exists, it is simply activated. 

# Note

The RTOS task list is required to be added as the first table of the RTOS window. 

Threads.setColumns sets the columns of the active table. Note that all methods of the Threads class that do not specify a table name act upon the active table. For conveniance, Ozone implicitly adds table “Task List” to the RTOS window when method Threads.set-Columns is called before any table was added. 

Threads.setSortByNumber specifies that a particular column of the active table should be sorted numerically rather than alphabetically. 

Threads.setColor configures the task list highlighting scheme. The tasks with states “Ready”, “Executing” and “Waiting” will be highlighted in light green, green and light red, respectively. 

# 6.3.5.2 update

An implementation of update is expected to perform an all-table update of the RTOS Window. 

```javascript
/**********************************************************************
*
*    update
*
* Function description
*    Updates all RTOS informational views of the RTOS Window.
*
**********************************************************************
*/
function update()
{
    var aRegs = [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16];

    // clear all tables
    Threads.clear();

    // fill the task table
    if (Threads.shown("Tasks")) {
    Threads.newqueue("Tasks");
    Threads.add("Task1", "0", "Executing", "1000", 0x20003000);
    Threads.add("Task2", "1", "Waiting", "2000", aRegs);
    }

    // fill the timers table
    if (Threads.shown("Timers")) {
    Threads.newqueue("Timers");
    Threads.add("Timer1", "1000", "2000");
    }
} 
```

Threads.clear removes all rows from all tables of the RTOS Window. Table columns remain unchanged. 

Threads.shown tests if a RTOS Window table is currently visible. The methods main use is to allow a faster update of the RTOS Window. 

Threads.newqueue activates the table named “Tasks” so that the following call to Threads.add will append a data row to this table. 

The last parameter of method Threads.add is either: 

• an integer value that identifies the task, usually the address of the task control block. 

an unsigned integer array containing the register values of the task. The array must be sorted according to the logical indexes of the registers as defined by the ELF-DWARF ABI. 

The first option should be preferred since it defers the readout of the task registers until the task is activated within the RTOS Window (see method getregs). 

The special task identifier value undefined indicates to the debugger that the task registers are the current CPU registers. In this case, the debugger does not need to execute method getregs. 

# 6.3.5.3 getregs

An implementation of getregs is expected to return the (saved) register set of a task. 

```javascript
/**********************************************************************
*    getregs
*
* Function description
*    Returns the register set of a task.
*    For ARM cores, this function is expected to return the values
*    of registers R0 to R15 and PSR.
*
* Parameters
*    hTask: integer number identifying the task.
*    Identical to the last parameter supplied to method Threads.add.
*    For convenience, this should be the address of the TCB.
*
* Return Values
*    An array of unsigned integers containing the task's register values.
*    The array must be sorted according to the logical indexes of the regs.
*    The logical register indexing scheme is defined by the ELF-DWARF ABI.
**********************************************************************
*/
function getregs(hTask)
{
    var i;
    var tcb;
    var aRegs = new Array(16);

    // get the task's TCB data structure
    tcb = Debug.evaluate("*(TCB*)" + hTask);

    if (tcb == undefined) {
    return [];
    }
    // copy the registers stored on the task stack to the output array
    for (i = 0; i < 16; i++) {
    aRegs[i] = TargetInterface.peekWord(tcb.pStack + i * 4);
    }
    return aRegs;
} 
```

The method Debug.evaluate instructs Ozone to evaluate a C-style symbol expression and return the result as a JavaScript object (see Working With Expressions on page 205). 

In the example above, an expression including a type cast and a pointer dereference is employed to return a JavaScript object that mirrors the TCB type defined by the debuggee. The member tree of the returned JavaScript object is fully initialized with the exception that pointer members cannot be dereferenced. 

The return value of Debug.evaluate can be compared to value undefined in order to test if the evaluation succeeded. 

Method TargetInterface.peekWord instructs the debugger to read and return a word from target memory. In the example above, peekWord is used to read a register value of the task stack. 

# 6.3.5.4 getname

Function getname is expected to return the name of a task. 

```javascript
/******************************************************************************************
*
*    getname
*
* Function description
*    Returns the name of a task.
*
* Parameters
*    hTask: see the description of method getregs.
*
******************************************************************************************
*/
function getname(hTask)
{
    var tcb;
    tcb = Debug.evaluate("*(TCB*)" + hTask);
    return tcb.sName;
} 
```

# 6.3.5.5 getOSName

Function getOSName is expected to return the name of the RTOS. The name will be used within Ozone’s view menu, among other applications. 

```txt
function getOSName() {
    return "embOS";
} 
```

# 6.3.5.6 gettls

Function gettls is expected to return the base address of the memory block containing the task’s thread local storage. 

```txt
/******************************************************************************************
*
*    gettls
*
* Function description
*    Returns a pointer to the thread local storage of a task.
*
* Parameters
*    hTask: see the description of method getregs.
*
******************************************************************************************
*/
function gettls(hTask)
{
    var tcb;
    tcb = Debug.evaluate("*(TCB*)" + hTask);
    return tcb.pTLS;
} 
```

# 6.3.5.7 getContextSwitchAddrs

Function getContextSwitchAddrs is expected to return the base addresses of all functions and instructions that complete a task switch when executed. 

```javascript
/******************************************************************************************
*
*                                     contextSwitchAddr
*
* Function description
*    Returns the base addresses of all functions and instructions
*    that complete a task switch when executed.
*
******************************************************************************************
*/
function contextSwitchAddr()
{
    var aAddr = new Array(1);
    var Addr;

    Addr = Debug.evaluate("&vTaskSwitchContext");

    if (Addr != undefined) {
    aAddr[0] = Addr;
    return aAddr;
    } else {
    return []; 
    }
} 
```

# 6.3.5.8 Iterating the Task List

The next example demonstrates an advanced implementation of method update which employs Debug.evaluate to iteratively update the task list. 

```javascript
/******************************************************************************************
*
*    update
*
* Function description
*    Updates the RTOS Window
*
******************************************************************************************
*/
function update()
{
    var pTCB;
    var tcb;
    var count;

    pTCB = Debug.evaluate("OS_Global.pCurrentTask");
    count = 0;

    while ((pTCB != undefined) && (pTCB != 0) && (count < MAX_TASK_COUNT))
    {
    tcb = Debug.evaluate("*(TCB*)" + pTCB);
    Threads.add(tcb.name, tcb.priority, tcb.status, tcb.timeout, pTCB);
    count++;
    pTCB = tcb.pNext;
    }
} 
```

# 6.3.5.9 Computing The Stack Usage

A common task when implementing an RTOS plugin is to compute the (maximum) stack usage of a particular task. Often times, this information is not provided by the RTOS and must be computed via a data analysis of the task stack. To serve this purpose, Ozone provides the methods TargetInterface.findByte and TargetInterface.findNotByte. Both methods search through a target memory block for the first byte matching, respectively not matching, a comparison value. An example implementation is given below. 

```txt
/******************************************************************************************
*
* getMaxStackUsage
*
* Function description
* Returns the maximum stack usage of a task.
*
* Parameters
* hTask: address of the task control block.
*
******************************************************************************************
*/
function getMaxStackUsage(hTask)
{
    var tcb;
    var index;

    tcb = Debug.evaluate("*(TCB*)" + hTask);

    if (tcb.stackSize > STACK_CHECK_LIMIT) {
    return undefined; // skip analysis if stack is too big
    }
    index = TargetInterface.findNotByte(tcb.pStack, tcb.stackSize, FILL_VAL);
    return tcb.stackSize - index;
} 
```

where STACK_CHECK_LIMIT limits stack analysis to a preset byte length and FILL_VAL is the byte value used to initialize the task stack when the stack is allocated. 

# 6.3.5.10 Convenience Methods

The methods Threads.setColumns2 and Threads.add2 are convenience functions that take as first parameter the name of the table to be altered. Both methods implicitly execute Threads.newqueue with the table name parameter as a first step. Next, both methods perform exactly the same operations as their Threads.setColumns and Threads.add counterparts. There is one exception in that Threads.add2 misses the trailing parameter of Threads.add, i.e. it cannot be used to specify the register set of a task. 

# 6.3.6 Compatibility with Embedded Studio

The JavaScript API of Ozone is a subset of the API employed by Embedded Studio. All methods necessary to program an RTOS plugin have been adopted. It is, therefore, possible to write an RTOS plugin once and use it within both software products. Function getContextSwitchAddrs is required for proper displaying task switches in the TimeLine window. It is not required for displaying the contens in the RTOS Window (see RTOS Window on page 151). 

# 6.4 SmartView Plugin

By implementing a SmartView plugin, users are able to display complex information from the target software in a comprehensive, human readable form. 

# 6.4.1 Script Language

SmartView plugins are written in JavaScript. All of JavaScript’s basic language constructs are supported. The following restrictions apply: 

• All script code must be contained within functions. 

Exception handling (throw, try, catch) is not supported. 

# 6.4.2 Loading the Plugin

Command Project.SetSmartViewPlugin loads a SmartView plugin. When this command is added to project script function OnProjectLoad, the plugin will be loaded each time the project is opened (see Project.SetSmartViewPlugin on page 344). 

When a SmartView plugin is loaded, the entry for the SmartView Window will become active in the debuggers View Menu (see View Menu on page 46). 

# 6.4.3 Script Functions Overview

Ozone defines the prototypes of 6 script functions that need be implemented in the JavaScript script in order for the SmartView window to function properly. 

<table><tr><td>Function</td><td>Description</td></tr><tr><td>init</td><td>Applies initial settings and states in the context of the JavaScript script.Is executed once the script is loaded.</td></tr><tr><td>getName</td><td>Returns the name of the middleware or building block this script supplies support for.The result is a string depicting the name of the plugin.</td></tr><tr><td>getPages</td><td>Returns the names of the pages this script is capable to display.The result consists of a list of strings, each of those strings depicting the name of a page.</td></tr><tr><td>getColHeaders (PageName)</td><td>Returns the names of the columns for a given page.PageName specifies the name of the page, as delivered by the function getPages.The result consists of a list of strings, each of those strings depicting the name of a column. For each column a string must be given, this string may be empty in order to have a column with no headline.</td></tr><tr><td>getFirstRow (PageName)</td><td>Returns the values of the 1st row for a given page.PageName specifies the name of the page, as delivered by the function getPages.The result consists of a list of strings, each of those strings depicting the content of a cell. For an empty cell an empty string must be provided inside the list.</td></tr><tr><td>getNextRow (PageName)</td><td>Returns the values of the next row for a given page.PageName specifies the name of the page, as delivered by the function getPages.The result consists of a list of strings, each of those strings depicting the content of a cell. For an empty cell an empty string must be provided inside the list.</td></tr><tr><td>onTargetChanged</td><td>Is called each time the target status has changed, e.g. after a single step was performed or a breakpoint was taken.</td></tr></table>

The implementation of all functions is mandatory. 

In addition to those pre-defined functions users are free to implement their own functions in order to structure the code. 

# 6.4.4 Debugger API

Ozone defines a set of functions that can be called from SmartView scripts to communicate and exchange data with the debugger. These functions are implemented as methods of Ozone’s JavaScript API classes: 

<table><tr><td>Class</td><td>Description</td></tr><tr><td>Debug</td><td>Provides methods that query information from the debugger.</td></tr><tr><td>TargetInterface</td><td>Provides methods that read or write target memory and registers.</td></tr></table>

The following API commands are of particular importance for the development of SmartView plugins: 

<table><tr><td>Command</td><td>Description</td><td>Typical Application</td></tr><tr><td>Debug.evaluate</td><td>Evaluates a C-language expression</td><td>Obtain the value or address of a symbol</td></tr><tr><td>Debug.getSymbol</td><td>Returns the name of a symbol</td><td>Obtain the name of the symbol at an address</td></tr><tr><td>TargetInterface.peekWord</td><td>Returns a word from target memory</td><td>Evaluating memory contents Rescuing memory contents that need be changed for later restauration</td></tr><tr><td>TargetInterface.pokeWord</td><td>Writes a word to target memory</td><td>Changing memory contents</td></tr><tr><td>TargetInterface.getRegister</td><td>Returns the content of a register</td><td>Evaluating register contents Rescuing register contents that need be changed for later restauration</td></tr><tr><td>TargetInterface.setRegister</td><td>Sets the value of a register</td><td>Changing register contents, e.g. for the purpose of selecting the bank of banked registers</td></tr><tr><td>TargetInterface.message</td><td>Prints a text into the console window</td><td>Debugging the script</td></tr></table>

An example-based description of the API classes can be found in section Writing the SmartView Plugin on page 245. A formal description is given by section JavaScript Classes on page 383. 

# 6.4.5 Writing the SmartView Plugin

The example presented here displays the elements of a polygon. The polygon consists of a linked list of points, a point consisting of its position specified by x- and y-coordinates: 

```txt
typedef struct {
int xPos; 
```

```c
int yPos;
} tPoint; // a point, consisting of its coordinates

typedef struct PolyElement {
    tPoint Position;
    struct PolyElement* pNext;
} tPolyElement; // an element of a polygon, used to form a linked list of points

tPolyElement* pPoly; // the root element of the polygon

/******************************************************************************************
*
* main()
*
* Function description
* Application entry point.
*/
int main(void) {
    tPolyElement Points[5];

    Points[0].Position.xPos = 42;
    Points[0].Position.yPos = 23;
    Points[0].pNext = NULL;

    Points[1].Position.xPos = 42;
    Points[1].Position.yPos = 42;
    Points[1].pNext = NULL;

    Points[2].Position.xPos = 23;
    Points[2].Position.yPos = 42;
    Points[2].pNext = NULL;

    Points[3].Position.xPos = 23;
    Points[3].Position.yPos = 23;
    Points[3].pNext = NULL;

    Points[4].Position.xPos = 42;
    Points[4].Position.yPos = 23;
    Points[4].pNext = NULL;

    pPoly = &Points[0];

    Points[0].pNext = &Points[1];
    Points[1].pNext = &Points[2];
    Points[2].pNext = &Points[3];
    Points[3].pNext = &Points[4];

do {
    } while (1);
} 
```

In the subsequent sections a SmartView script is described which steps through the linked list, seizes the x- and y-coordinates for each point and displays that in a table. For each point the table has one row, each depicting the position in the list, the x- and the y-coordinate. 

# 6.4.5.1 init

This function is invoked by Ozone when the script is loaded. It is supposed to do the basic initialization of the script. 

The interface contains a getFirstRow(PageName) / getNextRow(PageName) part. This implies that the current row for each page needs be stored somewhere inside the script. Besides that, the script stores the elements of the polygon internally after read-out from the target. All that information needs be initialized. 

```javascript
var _Points = []; // the list of points read from the target
/******************************************************************************************
*
* init()
*
* Functions description:
* This function does the basic initialization of the script.
*/
function init() {
    _Points = [];
    for (var PageIdx = 0; PageIdx < _NumPages; PageIdx++) {
    _CurrentRowOnPage[PageIdx] = 0;
    }
} 
```

# 6.4.5.2 getName

This function delivers the name of the script. The result is a string containing the script name. Ozone adds that name to each page name displayed in the drop-down field allowing the selection of the page to be displayed. 

```txt
/******************************************************************************************
*
* getName()
*
* Functions description:
* Returns the name of the middleware or building block this script supplies
* support for.
*/
function getName() {
    return "Poly";
} 
```

# 6.4.5.3 getPages

This function is expected to deliver the names of all the pages the plugin provides. The page names are delivered as a list of strings, each string depicting the name of one page. 

Please note that the name of the script (which is displayed in the Ozone drop-down list) is not supposed to be part of the name. A hierarchy of pages may be specified. In that case the hierarchy levels need be separated by a slash (“/”). Even though in the current implementation all pages are presented to the user in a flat list in the drop-down-box this may be changed into a tree browser in a future release. 

```javascript
/******************************************************************************************
*
* getPages()
*
* Functions description:
* Returns the names of the pages this script is capable to display.
*/
function getPages() {
    var PageNames = ["Polygon",
    "Script Info"];
    return PageNames;
} 
```

# 6.4.5.4 getColHeaders (PageName)

This function receives the name of the page as a string and delivers a list of strings which describe the name of each column, starting on the left-most column (as seen in the default table layout; the customer may change the order of columns but doing so does not need to be handled inside the script). 

In case a column shall not bear a title, an empty string must be provided. 

When displaying the respective page, Ozone provides one column for each member of the string list. In other words, this function specifies the width of the table. 

```txt
/******************************************************************
*
* getColHeaders()
*
* Functions description:
* Returns the names of the columns for a given page.
*/
function getColHeaders(PageName) {
    var Result;
    var PageIdx;

    PageIdx = _GetPageIdx (PageName)
    switch (PageIdx) {
    case 0:
    Result = _GetPagePolygonColHeader();
    break;
    case 1:
    Result = _GetPageScriptInfoColHeader();
    break;
    default:
    Result = null;
    break;
    }
    return Result;
} 
```

In this sample implementation there is a dedicated function delivering the column titles for one page: 

```javascript
/******************************************************************************************
*
* _GetPageScriptInfoColHeader()
*
* Functions description:
* Delivers the column headers of the respective page.
*/
function _GetPageScriptInfoColHeader () {
    var Result;

    Result = ["Script Info"];
    return Result;
}

/******************************************************************************************
*
* _GetPagePolygonColHeader()
*
* Functions description:
* Delivers the column headers of the respective page.
*/ 
```

```javascript
function _GetPagePolygonColHeader () {
    var Result;

    Result = [ "", "x-Position", "y-Position"];
    return Result;
} 
```

As can be seen, the functions just return a fixed list of constant strings. 

# 6.4.5.5 getFirstRow (PageName) / getNextRow (PageName)

This pair of functions delivers the 1st row of the table and any subsequent row, respectively. The name of the page is specified as a string. The result is a list of strings, each string being the content of a cell, starting on the left-most column. Ozone expects those functions to return a list with exactly one entry for each cell in a row, i.e. the list must be of the same length as the list provided by getColHeaders. 

In case the respective row is empty (e.g. because the required data is not yet available in the target), null is to be returned. 

When updating a page, Ozone invokes getFirstRow once and getNextRow repeatedly, until any of the functions returns null. By doing so the whole table content is transferred from the script into Ozone. 

```javascript
/**********************************************************************
* getFirstRow()
*
* Functions description:
* Returns the values of the 1st row for a given page.
*/
function getFirstRow(PageName) {
    var Result;
    var PageIdx;

    PageIdx = _GetPageIdx(PageName);
    if (PageIdx != null) {
    _CurrentRowOnPage[PageIdx] = 0;
    Result = _getCurrentRow(PageName);
    } else {
    Result = null;
    }
    return Result;
}

/**********************************************************************
*
* getNextRow()
*
* Functions description:
* Returns the values of the next row for a given page.
*/
function getNextRow(PageName) {
    var Result;
    var PageIdx;

    PageIdx = _GetPageIdx(PageName);
    if (PageIdx != null) {
    _CurrentRowOnPage[PageIdx] += 1;
    Result = _getCurrentRow(PageName);
    } else {
    Result = null; 
```

```txt
}
return Result;
} 
```

In this sample implementation the script keeps track of the row to be returned to Ozone with the next call. For this purpose there is _CurrentRowOnPage, which is an array accommodating that information for each page. 

```javascript
var _CurrentRowOnPage = []; 
```

We have seen that array already in the function init where it is initialized. GetFirstRow sets the row counter for the respective page to 0 before calling getCurrentRow which is shared between getFirstRow and getNextRow. GetNextRow does the same as GetFirstRow but instead of resetting the row counter it is incremented. 


_getCurrentRow finally splits into the functions which deliver the actual row content.


```javascript
/******************************************************************************************
*
* _getCurrentRow()
*
* Functions description:
* Returns the values of the currently selected row for
* a given page.
*/
function _ IsleCurrentRow (PageName) {
    var Result;
    var PageIdx;

    PageIdx = _GetPageIdx (PageName)
    switch (PageIdx) {
    case 0:
    Result = _GetPagePolygonRow(_CurrentRowOnPage[PageIdx]);
    break;
    case 1:
    Result = _GetPageScriptInfoRow(_CurrentRowOnPage[PageIdx]);
    break;
    default:
    Result = null;
    break;
    }
    return Result;
} 
```

The implementation for the script info page is pretty straight forward. For each row number a constant list containing exactly 1 string is returned (the script info page has 1 column). 

```javascript
/******************************************************************************************
*
* _GetPageScriptInfoRow()
*
* Functions description:
* Returns a row for the respective page.
*/
function _GetPageScriptInfoRow(RowIdx) {
    var Result;

    switch (RowIdx) {
    case 0:
    Result = ["LinkedList demo plug-in V1.0.0"];
    break;
    }
} 
```

```txt
case 1:
    Result = ["Last modified: 2022-08-10"];
    break;
case 2:
    Result = ["Copyright (c) 2022 SEGGER Microcontroller GmbH"];
    break;
default:
    Result = null;
    break;
}
return Result;
} 
```


For the Polygon page the implementation is a bit more complicated:


```javascript
/******************************************************************************************
*
* _GetPagePolygonRow()
*
* Functions description:
* Returns a row for the respective page.
*/
function _GetPagePolygonRow(RowIdx) {
    var Result;
    var NumPoints;

    NumPoints = _Points.length;
    if (RowIdx < NumPoints) {
    var xPos;
    var yPos;

    Result = [];
    xPos = _Points[RowIdx]["xPos"];
    yPos = _Points[RowIdx]["yPos"];
    Result.push (RowIdx.toString());
    Result.push (xPos.toString());
    Result.push (yPos.toString());
    } else {
    Result = null;
    }
    return Result;
} 
```

The information is read from the array _Points. This contains a record per linked list item, each record consisting of the members xPos and yPos. Those members are converted into a string and added to a string list, which, in the end, contains the line number (which actually is the row index parameter), the xPos member, and finally the yPos member. 

In case the array _Points is empty or contains less members than required for creating the row contents for the given row, null is returned. 

In this sample implementation, internal addressing of the pages takes place via a numerical value, not via the name. _GetPageIdx does that translation. The actual work is done inside _getCurrentRow which is shared between getFirstRow and getNextRow. 

```txt
/******************************************************************************************
*
* _GetPageIdx()
*
* Functions description:
* Returns the Index of a given page.
*/ 
```

```javascript
function _GetPageIdx(PageName) {
    var Result;
    var Pages;

    Pages = getPages();
    Result = null;
    for (var Idx = 0; Idx < Pages.length; Idx++) {
    if (Pages[Idx] == PageName) {
    Result = Idx;
    break;
    }
    }
    return Result;
} 
```

# 6.4.5.6 onTargetChanged

In the previous section it is depicted how the content of the list _Points is transferred to Ozone. OnTargetChanged is invoked by Ozone each time the target status may have changed, e.g. after starting a debug session, reaching a break point or performing a single step. In this sample application this event is used to read the data from the target. 

```javascript
/******************************************************************************************
*
* onTargetChanged()
*
* Functions description:
* Handles the event of target state having changed.
*/
function onTargetChanged() {
    init();
    _GetPolygonInfoFromTarget();
} 
```

The main work is done in _GetPolygonInfoFromTarget. This function steps through the linked list, extracts the desired data and writes that into the list _Points. 

```javascript
/******************************************************************************************
*
* _GetPolygonInfoFromTarget()
*
* Functions description:
* Reads the linked list of points forming the polygon
* from the target
*/
function _GetPolygonInfoFromTarget () {
    var Expression;
    var RootPtr;

    _Points = [];
    Expression = "pPoly";
    RootPtr = Debug.evaluate(Expression);
    if (RootPtr != 0) {
    var CurrentItem;
    var NextElemAddr;

    CurrentItem = {};
    Expression = "*pPoly";
    do {
    var CurrentXPos;
    var CurrentYPos;
    }
} 
```

```javascript
var CurrentPoint;

CurrentItem = Debug.evaluate(Expression);
if (typeof CurrentItem != "undefined") {
    CurrentPosition = CurrentItem["Position"];
    CurrentXPos = CurrentPosition["xPos"];
    CurrentYPos = CurrentPosition["yPos"];
    CurrentPoint = {};
    CurrentPoint["xPos"] = CurrentXPos;
    CurrentPoint["yPos"] = CurrentYPos;
    _Points.push(CurrentPoint);
    NextElemAddr = CurrentItem["pNext"];
    Expression = "* (tPolyElement*)" + NextElemAddr.toString();
} else {
    NextElemAddr = 0;
}
} while (NextElemAddr != 0);
} 
```

The root element of the polygon is pPoly. This is a pointer and the script first reads the value of that pointer from the target by calling Debug.evaluate. This API function evaluates the expression which is passed as a parameter, and the expression pPoly evaluates to the address pointed-to by that pointer. In case the address is 0 nothing more is to be done, the function terminates. Otherwise the structure found at the address is loaded into CurrentItem. Again, this is done by means of Debug.evaluate. Finally, the struct member Position is extracted from CurrentItem, and in a subsequent step, the struct members xPos and yPos are copied into CurrentPoint which is added to _Points. 

At the end, the next pointer pNext is evaluated in order to process the next element in the very same way. In case pNext is 0 the function terminates. 

So extracting the information from the target is pretty straight forward and takes place in the same way as it would be done in the target software. 

# 6.4.5.7 General Remarks

The script presented in the sections above adheres to some coding rules (e.g. any nonexposed, global symbol is prefixed with an underscore, any local symbol starts with a capital letter, 2 spaces are used for indentation). Those coding rules are not mandatory. 

Please keep in mind that this is a sample application, intended to giving users an entry point for creating their own scripts. Different ways of achieving the same result are possible. 

After editing the JavaScript source and saving the new content to disk, the plugin needs to be reloaded. This can be done via the context menu (Context Menu on page 177). In case the JavaScript interpreter identifies an error a respective message will be displayed in the console window. 

<table><tr><td colspan="2">emFile.js ×</td></tr><tr><td>File Scope</td><td>f main</td></tr><tr><td>1374 function _GetPageScriptInfoColHeader () {</td><td></td></tr><tr><td>1375 var Result;</td><td></td></tr><tr><td>1376</td><td></td></tr><tr><td>1377 Result = [&quot;Script Info&quot;];</td><td></td></tr><tr><td>1378 returns Result; // Should be &quot;return&quot; instead of &quot;returns&quot;</td><td></td></tr><tr><td>1379 }</td><td></td></tr><tr><td>1380</td><td></td></tr><tr><td colspan="2">Console</td></tr><tr><td>45.380 168 File.Save (&quot;c:/Work/emFile.js&quot;);</td><td></td></tr><tr><td>48.925 656 Project.SetSmartViewPlugin (&quot;c:\Work\emFile.js&quot;);</td><td></td></tr><tr><td>48.999 107 Script error: c:\Work\emFile.js:expected ; found an identifier</td><td></td></tr><tr><td>49.003 212 SmartView plugin not reloaded but unloaded: c:\Work\emFile.js.</td><td></td></tr><tr><td>&lt;</td><td></td></tr></table>

Error in script and message in console window 

Ann erroneous JavaScript cannot be reloaded, it will be unloaded instead. In that case the reload functionality is not available anymore in the context menu. After fixing the bug the script needs to be loaded manually, e.g. via the command Project.SetSmartViewPlugin or by reloading the project (in case the plugin is loaded in the project file). 

In the example depicted above, the contents are displayed in a vertical table, i.e. there are 3 columns and as many rows as there are points forming the polygon. It is possible to change the script such that the same information is displayed in a horizontal table, i.e. 3 rows and as many columns as there are points. It is up to the user to select the most appropriate layout for the respective use-case. 

All target data required by this script is read each time onTargetChanged is invoked. For bigger scripts providing many pages, this may not be advantageous since the accumulated, potentially slow target accesses, may lead to a significant delay when reading big amounts of data from the target. Typically, a single page requires only a small fraction of that data, so it might be desirable to read the data from the target only when getFirstRow is invoked. This allows to limit the target interaction to those elements being required for that very page. Since pages may be updated also upon other events (e.g. changing the window layout), adding caching functionality can further reduce the number of target interactions. In such an implementation onTargetChanged would be a good place for invalidating the caches. Such an implementation can be found in the emFile script which is provided with Ozone. 

It is not required to have a script info page, however it is advisable to implement one. When it comes to documentation of the debug process and the tools used, the information displayed here might provide valuable details such as the version of the plug-in script. 

# 6.5 Snapshot Programming

As introduced in section Debug Snapshots on page 215, Ozone debug snapshots allow to save the debug session to disk and restore it at a later point in time. 

In order to restore advanced system state such as (clocked) peripherals from a debug snapshot, it is generally necessary for users to program the exact sequence of restore operations. To support this, Ozone defines two project script functions: 

OnSnapshotSave and 

OnSnapshotLoad 

which are executed when a snapshot is saved or loaded, respectively. 

When script function OnSnapshotLoad is not implemented, a snapshot’s system state is restored in a default way: memory regions and CPU registers are written to the target in the order of appearance within the snapshot. 

# 6.5.1 Snapshot Commands

For the programming of script functions OnSnapshotSave and OnSnapshotLoad, Ozone provides the command group “Snapshot”. Commands of this group can be employed to access and restore snapshot file data as summarized below. 

<table><tr><td>Command</td><td>Description</td></tr><tr><td>Snapshot.SaveReg(const char* sReg)</td><td>Saves a register (group) to a snapshot</td></tr><tr><td>Snapshot.SaveU32(U64 Addr, U32 Value)</td><td>Saves a memory value to a snapshot</td></tr><tr><td>Snapshot.ReadReg(const char* sReg)</td><td>Reads a register from a snapshot</td></tr><tr><td>Snapshot.ReadU32(U64 Addr)</td><td>Reads a memory value from a snapshot</td></tr><tr><td>Snapshot.LoadReg(const char* sReg)</td><td>Reads a register (group) from a snapshot and writes it to target</td></tr><tr><td>Snapshot.LoadU32(U64 Addr)</td><td>Reads a memory value from a snapshot and writes it to target</td></tr></table>

In addition, Ozone provides the following general commands to support snapshots: 

<table><tr><td>Command</td><td>Description</td></tr><tr><td>Register.Addr(const char* sReg)</td><td>Returns the address of a memory mapped register</td></tr><tr><td>Target.WriteU32(U64 Addr, U32 Value)</td><td>Writes a 32 bit value to target memory</td></tr><tr><td>Target.ReadU32(U64 Addr)</td><td>Reads a 32 bit value from target memory</td></tr><tr><td>Target.SetReg(const char* sReg, U64 Value)</td><td>Writes a CPU or system register</td></tr><tr><td>Target.GetReg(const char* sReg)</td><td>Reads a CPU or system register</td></tr></table>

# 6.5.2 OnSnapshotSave

The following script example saves the system state of an embOS blinky debuggee on a SEGGER Cortex-M trace reference board to a snapshot. 

```txt
/**********************************************************************
*
*    OnSnapshotSave
*
* Function description
*    Optional event handler, called upon saving a snapshot.
*
* Additional information
*    This function is usually used to save values of the target 
```

```txt
* state which can either not be trivially read,
* or need to be restored in a specific way or order.
* Typically use: memory mapped registers,
* such as PLL and GPIO configuration.
*
******************************************************************************************
*/
void OnSnapshotSave (void) {
    // Save Vector table offset register
    Snapshot.SaveReg("CPU.Peripherals.SCB.VTOR");

    // Save DWT unit status & control register (used by SystemView)
    Snapshot.SaveReg("CPU.Peripherals.DWT.DWT_CTRL");

    // Save System timer configuration (used by embOS)
    Snapshot.SaveReg("CPU.Peripherals.SYSTICK");

    // Save Cortex-M IRQ priorities 12-15
    Snapshot.SaveReg("CPU.Peripherals.SCB.SHPR3");

    // Save FPU and coprocessor state
    Snapshot.SaveReg("CPU.Peripherals.SCB.CPACR");

    // Save system clock configuration
    Snapshot.SaveReg("Peripherals.RCC.CR");
    Snapshot.SaveReg("Peripherals.RCC.CFGR");
    Snapshot.SaveReg("Peripherals.RCC.PLLCFGR");

    // Save LED port state
    Snapshot.SaveReg("Peripherals.RCC.AHB1RSTR");
    Snapshot.SaveReg("Peripherals.RCC.AHB1ENR");
    Snapshot.SaveReg("Peripherals.GPIO.GPIOA.MODER");
    Snapshot.SaveReg("Peripherals.GPIO.GPIOA.ODR");
} 
```

# 6.5.3 OnSnapshotLoad

The following example is an excerpt from an OnSnapshotLoad implementation which restores the system state saved in the preceding section. 

```c
/**********************************************************************
*
*    OnSnapshotLoad
*
* Function description
*    Optional event handler, called upon loading a snapshot.
*
* Additional information
*    This function is used to restore the target state in cases
*    where values cannot simply be written to the target.
*    Typical use: GPIO clock needs to be enabled, before
*    GPIO is configured.
*
**********************************************************************
*/
void OnSnapshotLoad (void) {
SNAPSHOT_Restore_SysClock();
SNAPSHOT_Restore_OS();
...
} 
```

```lisp
/******************************************************************************************
******************************************************************************************
******************************************************************************************
******************************************************************************************
******************************************************************************************
* 
```

```c
*    SNAPSHOT_Restore_SysClock
*
* Function description
*    Restores a HSE clock configuration from a snapshot
*
**************************
*/
void SNAPSHOT_Restore_SysClock(void) {
unsigned int    HSE_STARTUP_TIMEOUT;
unsigned int    RCC_CR_HSEON;
unsigned int    RCC_CR_HSERDY;
unsigned int    RCC_CR_PLLON;
unsigned int    RCC_CR_PLLRDY;
unsigned int    RCC_CFGR_SW;
unsigned int    RCC_CFGR_SW_PLL;
unsigned int    RCC_CFGR_SWS;
unsigned int    RCC_CFGR_SWS_HSE;
unsigned int    RCC_CFGR_SWS_PLL;
unsigned int    HSEStatus;
unsigned int    Locked;
unsigned int    StartUpCounter;
unsigned int    Value;

HSE_STARTUP_TIMEOUT = 500;
RCC_CR_HSEON = 0x00010000;
RCC_CR_HSERDY = 0x00020000;
RCC_CR_PLLON = 0x01000000;
RCC_CR_PLLRDY = 0x02000000;
RCC_CFGR_SWS = 0x0000000C;
RCC_CFGR_SW_PLL = 0x00000002;
RCC_CFGR_SW = 0x00000003;
RCC_CFGR_SWS_HSE = 0x00000004;
RCC_CFGR_SWS_PLL = 0x00000008;
HSEStatus = 0;
StartUpCounter = 0;
Locked = 0;

//
// Reset RCC clock configuration
//
SetRegBits ("Peripherals.RCC.CR", 0x00000001); // Set HSION bit
Target.SetReg ("Peripherals.RCC.CFGR", 0x00000000); // Reset CFGR register
ClearRegBits ("Peripherals.RCC.CR", 0x01090000); // HSEON, CSSON, PLLON
Target.SetReg ("Peripherals.RCC.PLLCFGR", 0x24003010); // Reset PLLCFGR
ClearRegBits ("Peripherals.RCC.CR", 0x00040000); // Reset HSEBYP bit

if ((Snapshot.ReadReg("Peripherals.RCC.CR") & 0x10000) == 0) { // HSEON clear ?
    return 0; // snapshot session ran on reset clock (HSI)
}
// Disable all interrupts
Target.SetReg("Peripherals.RCC.CIR", 0x24003010);

// Enable the HSE
SetRegBits("Peripherals.RCC.CR", RCC_CR_HSEON);

// Wait till the HSE is ready
do {
    HSEStatus = (Target.GetReg("Peripherals.RCC.CR") & RCC_CR_HSERDY);
    StartUpCounter = StartUpCounter + 1;
} while((HSEStatus == 0) && (StartUpCounter != HSE_STARTUP_TIMEOUT));

// Early out when timeout was reached
if ((Target.GetReg("Peripherals.RCC.CR") & RCC_CR_HSERDY) == 0) {return -1;}
// Restore peripheral clock enable
Snapshot.LoadReg("Peripherals.RCC.APBIENR");

// Restore regulator voltage output mode 
```

```cs
Snapshot.LoadReg("Peripherals.PWR.CR");

// Restore the clock dividers
Value = Snapshot.ReadReg("Peripherals.RCC.CFGR") & 0xF0;
SetRegBits("Peripherals.RCC.CFGR", Value);

// Restore the PLL parameters
Snapshot.LoadReg("Peripherals.RCC.PLLCFGR");

// Enable the PLL
SetRegBits("Peripherals.RCC.CR", RCC_CR_PLLON);

// Wait till the PLL is ready
while((Target.GetReg("Peripherals.RCC.CR") & RCC_CR_PLLRDY) == 0) {}

// Restore Flash prefetch, Instruction cache, Data cache and wait state
Snapshot.LoadReg("Peripherals.FLASH.ACR");

// Select the PLL as system clock source
ClearRegBits ("Peripherals.RCC.CFGR", RCC_CFGR_SW);
SetRegBits ("Peripherals.RCC.CFGR", RCC_CFGR_SW_PLL);

// Wait till the PLL is used as system clock source */
StartUpCounter = 0;
do {
    Value = Target.GetReg("Peripherals.RCC.CFGR") & RCC_CFGR_SWS;
    Locked = (Value & RCC_CFGR_SWS) == RCC_CFGR_SWS_PLL;
    StartUpCounter = StartUpCounter + 1;
} while ((Locked == 0) && (StartUpCounter != HSE_STARTUP_TIMEOUT));
} 
```

```txt
/*
 *    SNAPSHOT_Restore_OS
 *
 * Function description
 *    Restores a RTOS system state from a snapshot
 *
 */ 
void SNAPSHOT_Restore_OS() {
    unsigned int NOCYCCNT_BIT;
    unsigned int RegVal;

    NOCYCCNT_BIT = (1 << 25);
    RegVal = 0;

    // Restore reload register
    Snapshot.LoadReg("CPU.Peripherals.SYSTICK.SYST_RVR");

    // Restore Priority for Systick Interrupt
    Snapshot.LoadReg("CPU.Peripherals.SCB.SHPR3");

    // Restore the SysTick Counter Value
    Snapshot.LoadReg("CPU.Peripherals.SYSTICK.SYST_CVR");

    // Restore SysTick IRQ and SysTick Timer
    Snapshot.LoadReg("CPU.Peripherals.SYSTICK.SYST_CSR");

    // Restore the cycle counter for SystemView functions
    RegVal = Snapshot.ReadReg("CPU.Peripherals.DWT.DWT_CTRL");
    if ((RegVal & NOCYCCNT_BIT) == 0) { // Cycle counter supported?
    Target.SetReg("CPU.Peripherals.DWT.DWT_CTRL", RegVal);
    }
} 
```

# 6.6 Incorporating a Bootloader into Ozone's Startup Sequence

An important use case of Ozone’s scripting system is to configure the debug session startup sequence in a manner such that a hardware initialization program (bootloader) is executed before download of the debuggee. This section explains how users are expected to write an Ozone script that serves this particular purpose. The following example is written for the Cortex-M architecture but the demonstrated concepts are universally valid. 


OnProjectLoad


```txt
/******************************************************************************************
*
* OnProjectLoad
*
* Function description
* Project load routine. Required.
*
******************************************************************************************
*/
void OnProjectLoad (void)
{
    ...
    File.Open("debuggee.elf"); // open main image
} 
```

The script’s entry point function loads the application to be debugged instead of the bootloader. This ensures that the debug windows that show static program information are initialized to show the applications’s information and not the bootloader’s, even when the debug session was not yet started. 


TargetDownload


```c
/******************************************************************************************
*
* TargetDownload
*
* Function description
* Downloads the bootloader instead of the main image.
*
******************************************************************************************
*/
void TargetDownload (void)
{
    Exec.Download("Bootloader.hex");
} 
```

The script function TargetDownload instructs Ozone to download the bootloader instead of the application image when the debug session is started. Note that the command Exec.Download is used to download the bootloader. The reason for this is that this command does not trigger any other script functions when executed (see Download Behavior Comparison on page 198). 


AfterTargetDownload


```txt
/******************************************************************************************
*
*    AfterTargetDownload
*
* Function description 
```

```txt
*    Initializes PC and SP for either bootloader or debuggee execution
*
******************************************************************************************
*/
void AfterTargetDownload (void)
{
    U64 Addr;

    if (TargetIsHaltedAtBootloaderEnd()) {
    Addr = <main_image_download_address>; // init regs for debuggee exec.
    } else {
    Addr = <bootloader_download_address>; // init regs for bootloader exec.
    }
    Target.SetReg("SP", Target.ReadU32(Addr));
    Target.SetReg("PC", Target.ReadU32(Addr + 4));
} 
```

The script function AfterTargetDownload instructs Ozone to initialize the PC and SP registers to the required values for either bootloader or main image execution, depending on which file was downloaded. The information, whether the bootloader or the application is executing, is provided by the user function TargetIsHaltedAtBootloaderEnd, whose way of working is described in the subsequent section describing the function AfterTargetHalt. 


AfterTargetHalt


```txt
/******************************************************************************************
*
*    AfterTargetHalt
*
* Function description
*    Checks if the bootloader finished execution and if so, loads the debuggee
*
******************************************************************************************
*/
void AfterTargetHalt (void)
{
    if (TargetIsHaltedAtBootloaderEnd())
    {
    File.Load("debuggee.elf", 0);
    }
} 
```

The key to incorporating a bootloader into Ozone’s debug session startup sequence is to detect the point in time when the bootloader has finished execution. The expected way to do this is to set a break point at the end of the bootloader. Once the bootloader hits this breakpoint, Ozone senses that the target has halted and executes the script function AfterTargetHalt. Here, the user function TargetIsHaltedAtBootloaderEnd checks if the end of the bootloader is reached by comparing the current value of the PC register with the address that marks the end of the boot loader. If the check succeeds, the download of the image of the application to be debugged is performed. A key aspect here is that the command “File.Load” is used to perform the download of the application image. This way, the target is not hardware-reset prior to the download (which would possibly revert changes performed by the bootloader) and the script function AfterTargetDownload is executed after the download. For an overview of the behavioral differences of Ozone’s downloading user actions, refer to section Download Behavior Comparison on page 198. 

# Note

Implementing the user function TargetIsHaltedAtBootloaderEnd is the user’s responsibility. The function name is used as an example here, the user may chose a different name according to his liking. 

# Note

Further information on this topic can be found on the SEGGER Wiki page Debug Bootloader and Application in same Ozone project . 

# 6.7 Automation Socket Interface

The automation interface allows complete control of Ozone via a TCP socket connected to the console window. It allows complete control of the application, either manually using a terminal or fully automated via another application. 

# Getting started

When Ozone is started, a TCP socket is opened at localhost on the port 19200. Simply connect to it using a raw TCP connection. As soon as a connection has been established, a welcome message is shown and Ozone is ready to be used. 

As this connection is an interface to the console window, all commands from the console window may also be used here. See Console Window on page 111 for more information. Commands are expected to have a linebreak at the end. 

# Note

Currently only one connection is supported at a time. 

# Configuration

The used port may be configured by adding the specific argument when executing Ozone, as described in Command Line Arguments on page 279. 

# Chapter 7

# Appendix

The Appendix provides quick references and formal listings about different types of user information, including Ozone API commands, system variables and application error messages. 

# 7.1 Value Descriptors

This section describes how certain objects such as fonts and source code locations are specified textually, for use as command and script function arguments. 

# 7.1.1 Frequency Descriptor

Frequency parameters need to be specified in any of the following ways: 

103000 

103000 Hz 

• 103.5 kHz (or 103.5k) 

• 0.13 MHz (or 0.13M) 

• 1.1 GHz (or 1.1G) 

A frequency parameter without a dimension is interpreted as a Hz value. The permitted dimensions to be used with frequency descriptors are Hz, kHz, MHz and GHz. The capitalization of the dimension is irrelevant. The dimensions can also be specified using the letters h, k, M and G. The decimal point can also be specified as a comma. 

# 7.1.2 Source Code Location Descriptor

A source code location descriptor defines a character position within a source code document. It has the following format: 

"File name: line number: [column number]" 

Thus, a valid source location descriptor might be "main.c: 100: 1". 

# File Name

The file name of the source file (e.g. "main.c") or its complete file path (e.g. "c:/examples/blinky/source/main.c"). 

# Line Number

The line number of the source code location. 

# Column Number

The column number of the source code location. This parameter can be omitted in situations where it suffices to specify a source code line. 

# 7.1.3 Color Descriptor

Color parameters are specified in any of the following ways: 

steel-blue (SVG color keyword) 

#RRGGBB (hexadecimal triple) 

Thus, any SVG color keyword name is a valid color descriptor. In addition, a color can be blended manually by specifying three hexadecimal values for the red, green and blue color components. 

# 7.1.4 Font Descriptor

Font parameters must be specified in the following format (please note the comma separation): 

"Font Family, Point Size [pt], Font Style" 

Thus, a valid font descriptor might be "Arial, 12pt, bold". 

# Font Family

Ozone supports a wide variety of font families, including common families such as Arial, Times New Roman, and Courier New. When using font descriptors, the family name must be capitalized correctly. 

# Point Size

The point size attribute specifies the point size of the font and must be followed by the measurement unit. Currently, only the measurement unit $\ " \mathsf { p t } ^ { \prime \prime }$ is supported. 

# Font Style

Permitted values for the style attribute are: normal, bold and italic. 

# 7.1.5 System Register Descriptor

A System register descriptor (SRD) is a string that identifies a system register (see Register Groups on page 148). The format of the SRD depends on the target architecture as shown below. 

# 7.1.5.1 ARM AArch32

An AArch32 system register descriptor has the following format: 

```txt
"<CpNum>, <CRn>, <CRm>, <Opc1>, <Opc2>" 
```

Values enclosed by $\ " < > \prime \prime$ denote numbers. These numbers are the fields of the system register access instruction (MRC, MCR, MRRC, $\mathsf { M C C R } , \ldots )$ that is used to read the system register. 

# 7.1.5.2 ARM AArch64

An AArch64 system register descriptor has the following format: 

```txt
"<Op0>, <CRn>, <CRm>, <Op1>, <Op2>" 
```

Values enclosed by $\ " < > \prime \prime$ denote numbers. These numbers are the fields of the system register access instruction (MRS, MSR, $\mathsf { A T } , \mathsf { I C } , . . . )$ that is used to read the system register. 

# 7.2 System Constants

Ozone defines a set of global integer constants that can be used as parameters for script functions and user actions. 

# 7.2.1 Host Interfaces

The table below lists permitted values for the host interface parameter (see Project.SetHostIF on page 341. 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>USB</td><td>The debug probe is connected to the host-PC via USB.</td></tr><tr><td>IP</td><td>The debug probe is connected to the host-PC via Ethernet.</td></tr></table>

# 7.2.2 Target Interfaces

The table below lists permitted values for the target interface parameter (See Project.Set-TargetIF on page 341). 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>JTAG</td><td>The debug probe is connected to the target via JTAG.</td></tr><tr><td>cJTAG</td><td>The debug probe is connected to the target via cJTAG.</td></tr><tr><td>SWD</td><td>The debug probe is connected to the target via SWD.</td></tr></table>

# 7.2.3 Boolean Value Constants

The table below lists the boolean value constants defined within Ozone. Please note that the capitalization is irrelevant. 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>Yes, True, Active, On, Enabled</td><td>The option is set.</td></tr><tr><td>No, Off, False, Inactive, Disabled</td><td>The option is not set.</td></tr></table>

# 7.2.4 Value Display Formats

The table below lists permitted values for the display format parameter (see Window.Set-DisplayFormat on page 315). 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>DISPLAY_FORMAT_DEFAULT</td><td>Display values in the format that is best suited.</td></tr><tr><td>DISPLAY_FORMAT_BINARY</td><td>Display integer values in binary notation.</td></tr><tr><td>DISPLAY_FORMAT_DECIMAL</td><td>Display integer values in decimal notation.</td></tr><tr><td>DISPLAY_FORMAT_HEX</td><td>Display integer values in hexadecimal notation.</td></tr><tr><td>DISPLAY_FORMAT_CHAR</td><td>Display the text representation of the value.</td></tr></table>

# 7.2.5 Memory Access Widths

The table below lists permitted values for the memory access width parameter (see Target.SetAccessWidth on page 360). 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>AW_ANY</td><td>Automatic access.</td></tr><tr><td>AW_BYTE</td><td>Byte access.</td></tr><tr><td>AW_HALF_WORD</td><td>Half word access.</td></tr><tr><td>AW_WORD</td><td>Word access.</td></tr></table>

# 7.2.6 Access Types

The table below lists permitted values for the access type parameter (see Break.SetOnData on page 370). 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>AT_READ_ONLY</td><td>Read-only access.</td></tr><tr><td>AT_WRITE_ONLY</td><td>Write-only access.</td></tr><tr><td>AT_READ_WRITE</td><td>Read and write access.</td></tr><tr><td>AT_NO_ACCESS</td><td>Access not permitted.</td></tr></table>

# 7.2.7 Connection Modes

The table below lists permitted values for the connection mode parameter (see Debug.Set-ConnectMode on page 332). 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>CM_DOWNLOAD_RESET</td><td>The debugger connects to the target and resets it. The program is downloaded to target memory and program execution is advanced to the main function.</td></tr><tr><td>CM_ATTACH</td><td>The debugger connects to the target and attaches itself to the executing program.</td></tr><tr><td>CM_ATTACH_HALT</td><td>The debugger connects to the target, attaches itself to the executing program and halts program execution.</td></tr></table>

# 7.2.8 Reset Modes

The table below lists permitted values for the reset mode parameter (see Debug.SetReset-Mode on page 334). 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>RM_RESET_HALT</td><td>Resets the target and halts the program at the reset vector.</td></tr><tr><td>RM_BREAK_AT_SYMBOL</td><td>Resets the target and advances program execution to the function specified by system variable VAR_BREAK_AT_THIS_SYMBOL.</td></tr><tr><td>RN_RESET_AND_RUN</td><td>Resets the target and starts executing the program.</td></tr></table>

# 7.2.9 Breakpoint Implementation Types

The table below lists permitted values for the breakpoint implementation type parameter (see Break.SetType on page 367). 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>BB_TYPE_ANY</td><td>The debugger chooses the implementation type.</td></tr><tr><td>BP_TYPE_HARD</td><td>The breakpoint is implemented using the target's hardware breakpoint unit.</td></tr><tr><td>BP_TYPE_SOFT</td><td>The breakpoint is implemented in software (by amending the program code with particular instructions).</td></tr></table>

For breakpoints that have not been assigned a permitted implementation type, the system variable default VAR_BREAKPOINT_TYPE is used (see System Variable Identifiers on page 277). 

# 7.2.10 Disassembler Option Flags

The tables below list all options provided to control behavioral aspects of the disassembler. (see Project.ConfigDisassembly on page 353). 

# Note

Architecture-specific flags cannot be placed in script code which gets executed before obligatory project command Project.SetDevice. 


Generic:


<table><tr><td>Constant</td><td>Description</td></tr><tr><td>DASM_FLAG_SHOW_COMMENTS</td><td>Show assembly code comments, e.g to in-dicate memory access addresses</td></tr><tr><td>DASM_FLAG_PREFER_ABI_NAMES</td><td>Use ABI names (a0) instead of numeric names (x10)</td></tr><tr><td>DASM_FLAG_PREFER_PSEUDO_INST</td><td>Prefer pseudo instruction disassembly over normal mode</td></tr></table>


Arm:


<table><tr><td>Constant</td><td>Description</td></tr><tr><td>DASM_ARM_FLAG_USE_ADR</td><td>ADR syntax is preferred over “ADD [PC..” syntax</td></tr><tr><td>DASM_ARM_FLAG_SHOW_ZERO_SHIFT</td><td>Do not omit the shift amount for instructions with bit-shift, when the shift amount is 0.</td></tr><tr><td>DASM_ARM_FLAG_SYSREGS_USE_OPC</td><td>Prefer system register opcode over decoded name</td></tr></table>


RISC-V:


<table><tr><td>Constant</td><td>Description</td></tr><tr><td>DASM_RISCV_FLAG_PREFER_FORMAT_C</td><td>Indicates if the C. prefix should be displayed for compressed instructions</td></tr><tr><td>DASM_RISCV_FLAG_HUAWEI_EXTENSION</td><td>Indicates that the Huawei instruction set extension is present</td></tr><tr><td>DASM_RISCV_FLAG_ANDESTAR_EXTENSION</td><td>Indicates that the AndeStar V5 instruction set extensions (Performance, CoDense) are present</td></tr><tr><td>DASM_RISCV_FLAG_P_EXTENSION</td><td>Indicates that the provisional P instruction set extension is present</td></tr><tr><td>DASM_RISCV_FLAG_ZFINX_EXTENSION</td><td>Indicates that Zfinx standard instruction set extension is present. Must be set as well in case Zdinx is present.</td></tr><tr><td>DASM_RISCV_FLAG_ZCMT_EXTENSION</td><td>Indicates that Zcmt standard instruction set extension is present.</td></tr><tr><td>DASM_RISCV_FLAG_ZCMP_EXTENSION</td><td>Indicates that Zcmp standard instruction set extension is present.</td></tr><tr><td>DASM_RISCV_FLAG_ZCB_EXTENSION</td><td>Indicates that Zcb standard instruction set extension is present.</td></tr></table>

# 7.2.11 Trace Sources

The Table below lists permitted values for the trace source parameter (see Project.Set-TraceSource on page 345). 

<table><tr><td>Constant</td><td>Display Name</td><td>Description</td></tr><tr><td>TRACE_SOURCE_NONE</td><td>None</td><td>All trace features of Ozone are disabled.</td></tr><tr><td>TRACE_SOURCE_ETM</td><td>Trace Pins</td><td>Instruction trace data is read from the target&#x27;s trace pins (in realtime) and provided to Ozone&#x27;s trace windows. This mode requires a J-Trace debug probe.</td></tr><tr><td>TRACE_SOURCE_ETB</td><td>Trace Buffer</td><td>Instruction trace data is read from the target&#x27;s embedded trace buffer (ETB).</td></tr><tr><td>TRACE_SOURCE_SWO</td><td>SWO</td><td>Printf data is read via the Serial Wire Output interface and output to the Terminal Window.</td></tr></table>

Only one trace source can be active at any given time. The Ozone team plans to remove this constraint in the near future. 

# 7.2.12 Tracepoint Operation Types

The table below lists permitted values for the tracepoint operation parameters required by tracepoint manipulating actions (see Trace Actions on page 297). 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>TP_OP_START_TRACE</td><td>Trace is started when the tracepoint is hit.</td></tr><tr><td>TP_OP_STOP_TRACE</td><td>Trace is stopped when the tracepoint is hit.</td></tr></table>

# 7.2.13 Newline Formats

The table below lists supported newline formats. 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>EOL_FORMAT_WIN</td><td>Text lines are terminated with &quot;\r\n&quot;.</td></tr><tr><td>EOL_FORMAT_UNIX</td><td>Text lines are terminated with &quot;\n&quot;.</td></tr><tr><td>EOL_FORMAT_MAC</td><td>Text lines are terminated with &quot;\r&quot;.</td></tr><tr><td>EOL_FORMAT_NONE</td><td>No line break.</td></tr></table>

# 7.2.14 Trace Timestamp Formats

The table below lists supported units for trace timestamps. 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>TIMESTAMP_FORMAT_OFF</td><td>Timestamps are not displayed.</td></tr><tr><td>TIMESTAMP_FORMAT_INST_CNT</td><td>Selects “number of instructions” as timestamp unit.</td></tr><tr><td>TIMESTAMP_FORMAT_CYCLES</td><td>Selects CPU cycles as timestamp unit.</td></tr><tr><td>TIMESTAMP_FORMAT_TIME</td><td>Selects nanoseconds as timestamp unit.</td></tr></table>

# 7.2.15 Code Profile Export Options

The table below lists binary options that can be specified with action Export.CodeProfile. 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>EXPORT_FILE_PATHS</td><td>Export full file paths instead of file names.</td></tr><tr><td>EXPORT_AS_CSV</td><td>Export in CSV format. When not set (the default), a text report is generated.</td></tr><tr><td>EXPORT_CSV_FUNCS</td><td>Use CSV format 1: code profile listing by function (default).</td></tr><tr><td>EXPORT_CSV_LINES</td><td>Use CSV format 2: code profile listing by source line.</td></tr><tr><td>EXPORT_CSV_INSTS</td><td>Use CSV format 3: code profile listing by instruction.</td></tr></table>

When all CSV export format flags are clear (the default), EXPORT_CSV_FUNCS is assumed. 

# 7.2.16 Disassembly Export Options

The table below lists binary options that can be specified with action Export.Disassembly. 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>REMOVE_TRAILING_NOPS</td><td>Do not export trailing NOP instructions. This flag cannot be used in conjunction with flag EXPORT_AS_CSV.</td></tr><tr><td>EXPORT_AS_CSV</td><td>Export disassembly in CSV format. Disassembly is exported in assembly code format per default, i.e. when this flag is not set. Export as assembly code is however only available on Cortex-M.</td></tr></table>

# 7.2.17 Session Save Flags

The following flags identify session information that can be disabled within User Files (see User Files on page 181). 

<table><tr><td>Flag</td><td>Description</td></tr><tr><td>DISABLE_SAVE_WINDOW_LAYOUT</td><td>Do not save the layout of debug information windows.</td></tr><tr><td>DISABLE_SAVE_TABLE_LAYOUT</td><td>Do not save arrangements of table columns and sort indicators.</td></tr><tr><td>DISABLE_SAVE_OPEN_FILES</td><td>Do not save the list of open source files.</td></tr><tr><td>DISABLE_SAVE_BREAKPOINTS</td><td>Do not save breakpoints.</td></tr><tr><td>DISABLE_SAVE_EXPRESSIONS</td><td>Do not save watched and graphed expressions.</td></tr><tr><td>DISABLE_SAVE_SELECTED_REGS</td><td>Do not save the Registers Window&#x27;s display configuration.</td></tr></table>

# 7.2.18 Snapshot Save Flags

The following flags identify session information that can be omitted from debug snapshots see Debug.SaveSnapshot on page 337. 

<table><tr><td>Flag</td><td>Description</td></tr><tr><td>DISABLE_SAVE_TARGET_MEM</td><td>Do not save selected target memory regions.</td></tr><tr><td>DISABLE_SAVE_TARGET_REGS</td><td>Do not save selected target registers.</td></tr><tr><td>DISABLE_SAVE_TRACE</td><td>Do not save trace and code profile data.</td></tr><tr><td>DISABLE_SAVE_POWER_TRACE</td><td>Do not save power trace data.</td></tr><tr><td>DISABLE_SAVE_HSS</td><td>Do not save symbol trace data.</td></tr><tr><td>DISABLE_SAVE_CONSOLE</td><td>Do not save the console log.</td></tr><tr><td>DISABLE_SAVE_TERMINAL</td><td>Do not save the terminal log.</td></tr></table>

# 7.2.19 ELF Config Flags

ELF parser configuration flags that can be used with command Elf.SetConfig (see Elf.Set-Config on page 378). 

<table><tr><td>Flag</td><td>Description</td></tr><tr><td>ELF_BIT_OFFSET_CORRECTION</td><td>When set, the ELF parser auto-corrects erroneous bitfield debug information (DW_AT_bit_offset).</td></tr></table>

# 7.2.20 Clear Events

Valid values of user preference PREF_TIMELINE_CLEAR_EVENT (see User Preference Identifiers on page 273). PREF_TIMELINE_CLEAR_EVENT selects the debug event upon which timeline data is cleared (see Clear Event on page 173). 

<table><tr><td>Value</td><td>Description</td></tr><tr><td>CLEAR_ON_RESET</td><td>Trace and sampling data is cleared when the program is reset.</td></tr><tr><td>CLEAR_ON_RESUME</td><td>Trace and sampling data is cleared when the program is resumed.</td></tr><tr><td>CLEAR_NEVER</td><td>Trace and sampling data is never cleared.</td></tr></table>

# 7.2.21 Destination Address Ranges for Download

Valid values of system variable VAR_DOWNLOAD_ADDR (see System Variable Identifiers on page 277). VAR_DOWNLOAD_ADDR selects the memory addresses into which the program segments are downloaded. 

<table><tr><td>Value</td><td>Description</td></tr><tr><td>DL_PMA</td><td>Download program segments into physical memory addresses</td></tr><tr><td>DL_VMA</td><td>Download program segments into virtual memory addresses</td></tr></table>

# 7.2.22 Unwinding Information Source

Valid values of system variable VAR_CALLSTACK_UNWIND_INFO_SRC (see System Variable Identifiers on page 277). VAR_CALLSTACK_UNWIND_INFO_SRC specifies whether the unwinding information is to be taken from the ELF file or obtained by instruction analysis. 

<table><tr><td>Value</td><td>Description</td></tr><tr><td>UNWINDING_SRC_AUTO</td><td>Unwinding information source is selected automatically: In case unwinding information may not be present for all parts in the ELF file and the Ozone supports obtaining unwindinginformation by instruction analysis for the respective CPU architecture, the unwinding information is obtained by instruction analysis, otherwise it is read from the ELF file.</td></tr><tr><td>UNWINDING_SRC_DWARF</td><td>Unwinding information is read from the ELF file.</td></tr><tr><td>UNWINDING_SR-C_INST_ANALYSIS</td><td>Unwinding information is obtained by instruction analysis.</td></tr></table>

# 7.2.23 GDB Server Type

Valid values of system variable VAR_GDB_SERVER_TYPE (see Debugging via GDB Server on page 219). 

<table><tr><td>Value</td><td>Description</td></tr><tr><td>GDB_SERVER_TYPE_AUTO</td><td>The GDB server is attempted to be detected atomatically.</td></tr><tr><td>GDB_SERVER_TYPE_JLINK</td><td>A J-Link GDB server is connected.</td></tr><tr><td>GDB_SERVER_TYPE_STLINK</td><td>An ST-Link GDB server is connected.</td></tr><tr><td>GDB_SERVER_TYPE_OPENOCD</td><td>An OpenOCD GDB server is connected.</td></tr><tr><td>GDB_SERVER_TYPE_OTHER</td><td>Another GDB server is connected.</td></tr></table>

# 7.2.24 Font Identifiers

The following constants identify application fonts (see Edit.Font on page 310). 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>FONT_APP</td><td>Default application font.</td></tr><tr><td>FONT_APP_MONO</td><td>Default mono-space application font.</td></tr><tr><td>FONT_ASM_CODE</td><td>assembly code text font.</td></tr><tr><td>FONT_CONSOLE</td><td>Console Window text font.</td></tr><tr><td>FONT_EXEC_CNT_ASM</td><td>Font used for Disassembly Window execution counters.</td></tr><tr><td>FONT_EXEC_CNT_SRC</td><td>Font used for Source-Viewer execution counters.</td></tr><tr><td>FONT_ITEM_NAME</td><td>Symbol name text font.</td></tr><tr><td>FONT_ITEM_VALUE</td><td>Symbol value text font.</td></tr><tr><td>FONT_LINE_NUMBERS</td><td>Line number text font.</td></tr><tr><td>FONT_SRC_CODE</td><td>Source code text font.</td></tr><tr><td>FONT_TABLE_HEADER</td><td>Table header text font.</td></tr></table>

# 7.2.25 Color Identifiers

The following constants identify application colors (see Edit.Color on page 309). 

<table><tr><td>Constant</td><td>Description</td></tr><tr><td>COLOR_ASM_BACKG</td><td>Disassembly Window background color.</td></tr><tr><td>COLOR_ASM_LABEL_BACKG</td><td>Disassembly Window – label background color.</td></tr><tr><td>COLOR_CALL_SITE_ACTIVE</td><td>Function call site highlight (active window).</td></tr><tr><td>COLOR_CALL_SITE_INACTIVE</td><td>Function call site highlight (inactive window).</td></tr><tr><td>COLOR_CHANGE_LEVEL_1_BG</td><td>Change Level 1 background color.</td></tr><tr><td>COLOR_CHANGE_LEVEL_2_BG</td><td>Change Level 2 background color.</td></tr><tr><td>COLOR_CHANGE_LEVEL_3_BG</td><td>Change Level 3 background color.</td></tr><tr><td>COLOR_CHANGE_LEVEL_1_FG</td><td>Change Level 1 foreground color.</td></tr><tr><td>COLOR_CHANGE_LEVEL_2_FG</td><td>Change Level 2 foreground color.</td></tr><tr><td>COLOR_CHANGE_LEVEL_3_FG</td><td>Change Level 3 foreground color.</td></tr><tr><td>COLOR_EXEC_PROFILE_GOOD_INST</td><td>Code profile highlighting - good instruction.</td></tr><tr><td>COLOR_EXEC_PROFILE_GOOD_INST</td><td>Code profile highlighting - bad instruction.</td></tr><tr><td>COLOR_LOGGING_SCRIPT</td><td>Console Window script message color.</td></tr><tr><td>COLOR_LOGGING_INFO</td><td>Console Window command feedback message color.</td></tr><tr><td>COLOR_LOGGING_WARNING</td><td>Console Window warning message color.</td></tr><tr><td>COLOR_LOGGING_ERROR</td><td>Console Window error message color.</td></tr><tr><td>COLOR_LOGGING_JLINK</td><td>Console Window J-Link message color.</td></tr><tr><td>COLOR_LOGGING_APP</td><td>Console Window external application output color.</td></tr><tr><td>COLOR_LOGGING_APP_ERROR</td><td>Console Window external application error output color.</td></tr><tr><td>COLOR_PC_ACTIVE</td><td>PC Line highlight (active window).</td></tr><tr><td>COLOR_PC_INACTIVE</td><td>PC Line highlight (inactive window).</td></tr><tr><td>COLOR_PC_BACKTRACE</td><td>Selected trace PC highlighting color.</td></tr><tr><td>COLOR_PROGRESS_BAR_PROGRESS</td><td>Progress bar progress background color.</td></tr><tr><td>COLOR_PROGRESS_BAR_REMAINING</td><td>Progress bar remaining background color.</td></tr><tr><td>COLOR_SELECTION_HIGHLIGHT</td><td>Selection highlight background color.</td></tr><tr><td>COLOR_SELECTION_HIGH-LIGHT_TEXT</td><td>Selection highlight text color.</td></tr><tr><td>COLOR_SELECTION_SRC_VIEWER</td><td>Cursor line background color.</td></tr><tr><td>COLOR_SYNTAX_REGISTER</td><td>Syntax color of assembly code register operands.</td></tr><tr><td>COLOR_SYNTAX_LABEL</td><td>Syntax color of assembly code labels.</td></tr><tr><td>COLOR_SYNTAX_MNEMONIC</td><td>Syntax color of assembly code mnemonics.</td></tr><tr><td>COLOR_SYNTAX_IMMEDIATE</td><td>Syntax color of assembly code immediates.</td></tr><tr><td>COLOR_SYNTAX_KEYWORD</td><td>Syntax color of source code keywords.</td></tr><tr><td>COLOR_SYNTAX_DIRECTIVE</td><td>Syntax color of source code directives.</td></tr><tr><td>COLOR_SYNTAX_STRING</td><td>Syntax color of source code strings.</td></tr><tr><td>COLOR_SYNTAX_COMMENT</td><td>Syntax color of source code comments.</td></tr><tr><td>COLOR_SYNTAX_TEXT</td><td>Source code text color.</td></tr><tr><td>COLOR_TABLE_GRID_LINES</td><td>Table grid color.</td></tr><tr><td>COLOR_MATCH_HIGHLIGHT</td><td>Text match highlight color.</td></tr></table>


Color identifiers 


# 7.2.26 User Preference Identifiers

The following constants identify Ozone user preferences (see Edit.Preference on page 308). 

<table><tr><td>Name</td><td>Description</td></tr><tr><td>PREF_AUTO_CREATE_DIR_PATHS</td><td>Specifies if automatic creation of output directory paths is allowed.</td></tr><tr><td>PREF_BIN_BLOCK_SEPARATOR</td><td>Specifies the block separator character for binary numbers (0:none, 1:half-space, 2:space, 3:comma, 4:colon 5:underscore).</td></tr><tr><td>PREF_CG_GROUP_BY_ROOT_FUNCS</td><td>Specifies if the call graph window displays root functions on the top level only (1) or all program functions (0).</td></tr><tr><td>PREF_CALLSTACK_LAYOUT</td><td>Specifies if the current frame is displayed at the top or at the bottom of the call stack. Possible values are LAYOUT_CURR_FRAME_ON_TOP (0) and LAYOUT_CURR_FRAME_ON_BOTTOM (1).</td></tr><tr><td>PREF_CALLSTACK_DEPTH_LIMIT</td><td>Selects the maximum number of frames the call stack can hold.</td></tr><tr><td>PREF_CALLSTACK_SHOW_PARAM_NAMES</td><td>Specifies if function parameter names should be shown within the call stack window.</td></tr><tr><td>PREF_CALLSTACK_SHOW_PARAM_VALUES</td><td>Specifies if function parameter values should be shown within the call stack window.</td></tr><tr><td>PREF_CALLSTACK_SHOW_PARAM_TYPES</td><td>Specifies if function parameter types should be shown within the call stack window.</td></tr><tr><td>PREF_DEC_BLOCK_SEPARATOR</td><td>Specifies the block separator character for decimal numbers (0:none, 1:half-space, 2:space, 3:comma, 4:colon, 5: underscore)</td></tr><tr><td>PREF_DIALOG_SHOW_DNSA</td><td>Indicates if a check box should be added to popup dialogs that enables users to prevent the dialog from popping up.</td></tr><tr><td>PREF_DATA_SAMPLING_DATA_LIMIT</td><td>Specifies the data limit of the Data Sampling Window in KB.</td></tr><tr><td>PREF_DASM_REG_NAME_FORMAT</td><td>Specifies the register name format of disassembly text: 0=ABI, 1=Numerical.</td></tr><tr><td>PREF_DOC_TAB_CYCLE_WIDTH_ENABLED</td><td>Ctrl+Tab opens an overlay widget to cycle document tabs within the Source Viewer.</td></tr><tr><td>PREF_EXEC_PROFILE_RESPECTS_FILTERS</td><td>Specifies if source/instruction execution profiles take code coverage filters into account (see Execution Profile Color-Codes on page 56 and Adding and Removing Profile Filters on page 108).</td></tr><tr><td>PREF_FILTER_BARS_DISABLED</td><td>Specifies whether table filter bars are globally disabled.</td></tr><tr><td>PREF_HEX_BLOCK_SEPARATOR</td><td>Specifies the block separator character for hexadecimal numbers (0:none, 1:half-space, 2:space, 3:comma, 4:colon, 5: underscore)</td></tr><tr><td>PREF_HIDE_MEMBER_FUNCS</td><td>Specifies if C++ class member functions should be hidden</td></tr><tr><td>PREF_HIDE_MAPPING_SYMBOL_LABELS</td><td>Specifies if mapping symbol labels should be hidden from disassembly.</td></tr><tr><td>PREF_INDENT_INLINE_ASSEMBLY</td><td>Specifies whether the Source Viewer aligns in-line assembly code to source code statements.</td></tr><tr><td>PREF_LINE_NUMBER_FREQ</td><td>Specifies the Source Viewer's line number frequency. Possible values are: off (0), current line (1), all lines (2), every 5 lines (3) and every 10 lines (4).</td></tr><tr><td>PREF_LOCK_HEADER_BAR</td><td>Specifies whether the Source Viewer header bar's auto-hide feature is disabled.</td></tr><tr><td>PREF_MAX_SYMBOL_MEMBERS</td><td>Specifies the maximum number of members to be displayed for expanded symbol items.</td></tr><tr><td>PREF_MAX_POWER_SAMPLES</td><td>Specifies the data limit of the Power Sampling Window in number of samples.</td></tr><tr><td>PREF_PREFIX_FUNC_CLASS_NAMES</td><td>Specifies if the class name should be prefixed to C++ member functions.</td></tr><tr><td>PREF_PLUGIN_FUNC_EXEC_TIME_LIMIT</td><td>Time limit for (JavaScript) plugin function execution in milliseconds. At value of 0 (default) denotes no limit.</td></tr><tr><td>PREF_RESET_DIALOG_DNSA</td><td>Resets all dialog options “do not show again”.</td></tr><tr><td>PREF_RESTRICT_SRC_EDIT</td><td>Specifies the editing restriction that applies to source files (0: no restriction, 1: editing disallowed when debugging, 2: never allowed)</td></tr><tr><td>PREF_RESIZE_COL_ON_EXPAND</td><td>Specifies whether table columns resize to contents after item expansions.</td></tr><tr><td>PREF_RESIZE_COL_ON_COLLAPSE</td><td>Specifies whether table columns resize to contents after item collapses.</td></tr><tr><td>PREF_SHOW_ASM_SOURCE</td><td>Specifies whether the Disassembly Window augments assembly code with source code.</td></tr><tr><td>PREF_SHOW_ASM_LABELS</td><td>Specifies whether the Disassembly Window augments assembly code with symbol labels.</td></tr><tr><td>PREF_SHOW_EXP_INDICATORS</td><td>Specifies whether the Source Viewer displays source line expansion indicators.</td></tr><tr><td>PREF_SHOW_BP_BAR_SRC</td><td>Specifies whether the Source Viewer displays its breakpoint bar.</td></tr><tr><td>PREF_SHOW_BP_BAR_ASM</td><td>Specifies whether the Disassembly Window displays its breakpoint bar.</td></tr><tr><td>PREF_SHOW_EXEC_COUNTERS_SRC</td><td>Specifies if execution counters are displayed within the Source Viewer</td></tr><tr><td>PREF_SHOW_EXEC_COUNTERS_ASM</td><td>Specifies if execution counters are displayed within the Disassembly Window.</td></tr><tr><td>PREF_SHOW_PROGBAR_WHILE_RUNNING</td><td>Specifies if a moving progress indicator is displayed within the status bar while the program is running.</td></tr><tr><td>PREF_SHOW_PROJECT_WARNINGS_DIALOG</td><td>Specifies if a warnings dialog is to pop up when project settings are erroneous.</td></tr><tr><td>PREF_SHOW_CHAR_TEXT</td><td>Specifies whether values of (u)char-type symbols are display as “value (character)”.</td></tr><tr><td>PREF_SHOW_SHORT_TEXT</td><td>Specifies whether values of (u)short-type symbols are display as “value (character)”.</td></tr><tr><td>PREF_SHOW_INT_TEXT</td><td>Specifies whether values of (u)int-type symbols are display as “value (character)”.</td></tr><tr><td>PREF_SHOW_CHAR_PTR_TEXT</td><td>Specifies whether values of (u)char*-type symbols are display as “value (text)”.</td></tr><tr><td>PREF_SHOW_SHORT_PTR_TEXT</td><td>Specifies whether values of (u)short*-type symbols are display as “value (text)”.</td></tr><tr><td>PREF_SHOW_INT_PTR_TEXT</td><td>Specifies whether values of (u)int*-type symbols are display as “value (text)”.</td></tr><tr><td>PREF_SHOW_TOOLTIPS</td><td>Specifies whether tooltips are enabled.</td></tr><tr><td>PREF_SHOW_TIMESTAMP_CONSOLE</td><td>Specifies whether the console window shows message timestamps.</td></tr><tr><td>PREF_SHOW_ENCODING_ASM</td><td>Toggles the display of instruction encodings within the Disassembly Window.</td></tr><tr><td>PREF_SHOW_ENCODING_ITRACE</td><td>Toggles the display of instruction encodings within the Instruction Trace Window.</td></tr><tr><td>PREF_SHOW_ENCODING_SRC</td><td>Toggles the display of instruction encodings within the Source Viewer.</td></tr><tr><td>PREF_SHOW_FUNC_TYPE_SIGNATURES</td><td>Specifies if type signatures are to be appended to function names.</td></tr><tr><td>PREF_SHOW_PSEUDO_INSTS</td><td>Specifies if instructions should be disassembled using pseudo syntax if possible.</td></tr><tr><td>PREF_START_WITH MOST_RECENT_PROJ</td><td>Specifies if the most recent project is automatically opened on application start.</td></tr><tr><td>PREF_SESSION_SAVE_FLAGS</td><td>Bitwise-OR combination of individual flags. Each flag specifies a session information that is not to be saved to (and restored from) the user file (see Session Save Flags on page 270).</td></tr><tr><td>PREF_TAB_SPACING</td><td>Source Viewer tabulator spacing.</td></tr><tr><td>PREF_TOTAL_VALUE_BARS_DISABLED</td><td>Specifies whether total value rows within table windows are globally disabled.</td></tr><tr><td>PREF_TERMINAL_EOL_FORMAT</td><td>Specifies the line break characters that the Terminal Window appends to user input before the input is send to the debuggee (see Newline Formats on page 269).</td></tr><tr><td>PREF_TERMINAL_ECHO_INPUT</td><td>Specifies if terminal window input is appended to Terminal Window output.</td></tr><tr><td>PREF_TERMINAL_ZERO_TERM_INPUT</td><td>Specifies if the string termination character (0) is appended to Terminal Window input before the input is send to the debuggee.</td></tr><tr><td>PREF_TERMINAL_CLEAR_ON_RESET</td><td>When set, the terminal window is cleared each time the program is reset.</td></tr><tr><td>PREF_TERMINAL_NO_CONTROL_CHARS</td><td>Specifies whether the Terminal Window outputs printable ASCII characters only.</td></tr><tr><td>PREF_TERMINAL_DATA_LIMIT</td><td>Specifies the data limit of the Terminal Window in KB.</td></tr><tr><td>PREF_TIMESTAMP_FORMAT</td><td>Specifies the timestamp display format for the Instruction Trace Window. For the list of supported values, refer to Trace Timestamp Formats on page 269.</td></tr><tr><td>PREF_TIMELINE_CURSOR_LABELS</td><td>Selects the cursor labels to be displayed within the Timeline Window.</td></tr><tr><td>PREF_TIMELINE_WHEEL_MODE</td><td>Selects the mouse wheel action to be used for the Timeline Window: 0=Scroll, 1=Zoom, 2=None.</td></tr><tr><td>PREF_TIMELINE_TIME_ORIGIN</td><td>Selects the time origin of the Timeline Window: 0=CPU Halt, 1=Program Start.</td></tr><tr><td>PREF_TIMELINE_AUTO_SCROLL</td><td>Selects the auto-scrolling behavior(0: do not auto scroll, 1: auto scroll while program is running).</td></tr><tr><td>PREF_TIMELINE_CLEAR_EVENT</td><td>Debug event upon which trace and sampling data is cleared (Clear On Reset=0,Clear On Resume=1,Clear Never=2).</td></tr><tr><td>PREF_CP_HIGHLIGHT_SRC</td><td>Specifies if source code lines, as shown within the code profile window, are syntax-highlighted.</td></tr><tr><td>PREF_CP_HIGHLIGHT_ASM</td><td>Specifies if assembly code lines, as shown within the code profile window, are syntax-highlighted.</td></tr><tr><td>PREF_CP_SHOW_ENCODING</td><td>Specifies if instruction encodings are shown within the code profile window.</td></tr><tr><td>PREF_CP_SHOW_LINE_NUMBERS</td><td>Specifies if source line numbers are shown within the code profile window.</td></tr><tr><td>PREF_CP_SHOW_BP</td><td>Specifies if breakpoints are shown within the code profile window.</td></tr><tr><td>PREF_TRACE_SYNC_WITH_CODE</td><td>Sync instruction trace and code window selections (see Backtrace Highlighting on page 129).</td></tr></table>

User Preferences 

# 7.2.27 System Variable Identifiers

The following constants identify Ozone system variables (see Edit.SysVar on page 309). 

<table><tr><td>Name</td><td>Description</td></tr><tr><td>VAR_ACCESS_WIDTH</td><td>Memory access width (see Memory Access Widths on page 266 for permitted values).</td></tr><tr><td>VAR_ALLOW_BMA_EMULATION</td><td>This system variable is deprecated. Please remove statements changing this variable from your Ozone project file(s)</td></tr><tr><td>VAR_BREAK_AT_THIS_SYMBOL</td><td>Specifies the symbol or PC where program execution should be stopped when reset mode “Reset &amp; Break at Symbol” is used.</td></tr><tr><td>VAR_BREAKPOINT_TYPE</td><td>Specifies the default breakpoint implementation type to use when setting breakpoints.</td></tr><tr><td>VAR_CALLSTACK_UNWIND_INFO_SRC</td><td>Specifies whether the call stack unwinding information shall be obtained from the DWARF information inside the ELF file or from instruction analysis. By default, automatic selection of the unwinding information source is enabled. See Unwinding Information Source on page 271 for permitted values.</td></tr><tr><td>VAR_CONTEXT_AWARE_STEP-PING</td><td>Specifies whether to halt in the same function context (call frame) or anywhere on step over.</td></tr><tr><td>VAR_DOWNLOAD_ADDR</td><td>Specifies the download address for program segments. Possible value are DL_PMA (0) for physical memory address and DL_VMA (1) for virtual memory address (see Destination Address Ranges for Download on page 271).</td></tr><tr><td>VAR_ELF_LOW_ADDR</td><td>Sets the lowest memory segment virtual memory address, may be overwritten (lowered) by ELF file.</td></tr><tr><td>VAR_GDB_SERVER_TYPE</td><td>Specifies the type of GDB server. Possible values are GDB_SERVER_TYPE_AUTO (0), GDB_SERVER_TYPE_OTHER (1), GDB_SERVER_TYPE_JLINK (2), GDB_SERV-ER_TYPE_STLINK (3) and GDB_SERVER_TYPE_OPENOCD (4), see GDB Server Type on page 272</td></tr><tr><td>VAR_HSS_SPEED</td><td>Data sampling frequency in Hz.</td></tr><tr><td>VAR_MEM_ZONE_RUNNING</td><td>Selects the default memory zone to be accessed when the program is running.</td></tr><tr><td>VAR_POWER_SAMPLING_SPEED</td><td>Power sampling frequency in Hz.</td></tr><tr><td>VAR_RESET_MODE</td><td>Specifies the program reset mode (see Reset Modes on page 267).</td></tr><tr><td>VAR_STARTUP_COMPLETION_POINT</td><td>Specifies the symbol or PC of the startup completion point (see Startup Completion Point on page 188).</td></tr><tr><td>VAR_TARGET_POWER_ON</td><td>Specifies whether J-Link / J-Trace supplies power to the target via a dedicated target interface pin. This setting must be active in order to use Ozone's power profiling features.</td></tr><tr><td>VAR_TRACE_MAX_INST_CNT</td><td>Specifies the maximum number of instructions that Ozone can process and store during a streaming trace session.</td></tr><tr><td>VAR_TRACE_TIMESTAMP enableLED</td><td>Specifies whether the target is to output (and J-Link/Ozone is to process) PC timestamps multiplexed into the trace data stream.</td></tr><tr><td>VAR_TRACE_CORE_CLOCK</td><td>CPU frequency in Hz. Ozone uses this variable to convert instruction timestamps from CPU cycle count to time format.</td></tr><tr><td>VAR_VECTORTABLE_ADDR</td><td>Specifies the base address of the vector table, thus overriding the result of the heuristic used to detect the base address. If set to "Automatic", the result of the heuristic is used.</td></tr><tr><td>VAR_VECTORTABLE_SIZE</td><td>Specifies the base size of the vector table, thus overriding the result of the heuristic used to detect the size. If set to "Automatic", the result of the heuristic is used.</td></tr><tr><td>VAR_VERIFY_DOWNLOAD</td><td>Specifies if a program data should be read-back from target memory and compared to original file contents to detect download errors.</td></tr></table>

# 7.3 Command Line Arguments

When Ozone is started from the command line, it is possible to specify additional parameters that configure the debugger in a certain way. The list of available command line arguments is given below. 

# Note

Arguments containing white spaces must be quoted. 

# 7.3.1 Project Generation

Command line arguments that generate (or update) a project. 

<table><tr><td>Parameter</td><td>Description</td></tr><tr><td>-device</td><td>Selects the target device (for example ST-M32F407IG).</td></tr><tr><td>-if</td><td>Assigns the target interface (SWD or JTAG).</td></tr><tr><td>-speed</td><td>Specifies the target interface speed in kHz.</td></tr><tr><td>-select[=]</td><td>Assigns the host interface. can be set to either USB or IP. The optional parametercan be set to the serial number or IP address of the J-Link to connect to.</td></tr><tr><td>-usb []</td><td>Sets the host interface to USB and optionally specifies the serial number of the J-Link/J-Trace to connect to.</td></tr><tr><td>-ip</td><td>Sets the host interface to IP and specifies the IP address of the J-Link/J-Trace to connect to.</td></tr><tr><td>-programfile</td><td>Sets the program file to open on startup.</td></tr><tr><td>-project</td><td>Specifies the file path of the generated project. If the project already exists, the new settings are applied to it. If the project does not exist, it is created.</td></tr><tr><td>-jlinkscriptfile</td><td>Specified the file path to the J-Link script that is executed when the debug session is started.</td></tr><tr><td>-jtagconfig,</td><td>Configures the JTAG interface (see Project.SetJTAG-Config on page 342).</td></tr></table>

A project is generated when the file path given under ’-project’ does not exist. Otherwise, an existing project is updated with the command line arguments. The device, target interface and host interface settings must be present if the project is created. 

# 7.3.2 Appearance and Logging

Command line arguments that adjust appearance and logging settings. 

<table><tr><td>Argument</td><td>Description</td></tr><tr><td>-style</td><td>Sets Ozone's GUI theme. Possible values for"windows", "cleanlooks", "plastique", "motif" and "macintosh".</td></tr><tr><td>-logfile</td><td>When set, Ozone outputs all application-generated messages to the specified text file.</td></tr><tr><td>-loginterval</td><td>The byte interval at which the log file is updated. When 0, the log file is updated immediately.</td></tr><tr><td>-debug</td><td>Opens a debug console window along with Ozone.</td></tr></table>

# 7.3.3 Configuration

Command line arguments that adjust functional settings. 

<table><tr><td>Argument</td><td>Description</td></tr><tr><td>-port</td><td>Sets the used port for the Automation Socket Interface on page 262</td></tr></table>

# 7.4 Directory Macros

The following macros can be used as placeholders for directory paths wherever file path input is required: 

<table><tr><td>$(DocDir)</td><td>The document directory. Expands to &quot;${InstallDir}/doc&quot;.</td></tr><tr><td>$(PluginDir)</td><td>The plugin directory. Expands to &quot;${InstallDir}/plugins&quot;.</td></tr><tr><td>$(ConfigDir)</td><td>The configuration directory. Expands to &quot;${InstallDir}/config&quot;.</td></tr><tr><td>$(LibraryDir)</td><td>The library directory. Expands to &quot;${InstallDir}/lib&quot;.</td></tr><tr><td>$(ProjectDir)</td><td>The directory containing the project file.</td></tr><tr><td>$(InstallDir)</td><td>The installation directory.</td></tr><tr><td>$(AppDir)</td><td>The directory containing the program file.</td></tr><tr><td>$(ExecutableDir)</td><td>The directory containing the Ozone executable.</td></tr><tr><td>$(AppBundleDir)</td><td>The application bundle directory (macOS).</td></tr><tr><td>$(Date)</td><td>The current date in the format YYMMDD.</td></tr><tr><td>$(DateYYYY)</td><td>The current year as four digit number.</td></tr><tr><td>$(DateYY)</td><td>The current year as two digit number.</td></tr><tr><td>$(DateMM)</td><td>The current month as number with a leading zero (01 to 12).</td></tr><tr><td>$(DateDD)</td><td>The current day as number with a leading zero (01 to 31).</td></tr><tr><td>$(Time)</td><td>The current time in the format HHMMSS.</td></tr><tr><td>$(TimeHH)</td><td>The hour of the current time with a leading zero (00 to 23).</td></tr><tr><td>$(TimeMM)</td><td>The minute of the current time with a leading zero (00 to 59).</td></tr><tr><td>$(TimeSS)</td><td>The second of the current time with a leading zero (00 to 59).</td></tr></table>

The date and time macros may be used for composing directory names and/or file names, e.g. when exporting window contents in an automated environment. 

# 7.4.1 Environment Variables

System environment variables can be used as placeholders for directory paths wherever file path input is required. The following environment variable formats are understood: 

<table><tr><td>Format</td><td>Operating System(s)</td></tr><tr><td>%&lt;varname&gt;%</td><td>windows</td></tr><tr><td>$&lt;varname&gt;</td><td>unix</td></tr><tr><td>$(&lt;varname&gt;)</td><td>all plattforms</td></tr></table>

<varname> stands for the name of the environment variable (e.g. HOMEPATH on windows or HOME on Unix). 

# 7.5 Startup Sequence Flow Chart

The figure below illustrates the different phases of the “Debug & Download Program” startup sequence and how it inter-operates with script functions (see Download & Reset Program on page 184). Please note that Phases 2 (Breakpoints) and 5 (Initial Program Operation) of the startup sequence are not displayed in the chart as these phases cannot be reimplemented and do not trigger any event handler functions. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/19b36311-fda8-4490-a455-2ff2a591ffea/3d8c6b1746f545e099b7d2ab6c95df52599e845d794e8f36ce992ce47a3ad5e6.jpg)



Startup Sequence Flow Chart.


# 7.6 Errors and Warnings

The following table lists all application errors and warnings that may occur during the debugging workflow. For each exception, possible causes and solutions are summarized. 

For details on how to conduct solution proposals that contain toolchain (compiler/linker/IDE) settings, please refer to the user guide of the concerning software tool. Follow the instructions in Support on page 390 when the problem persists. 

Work on the application message tables is currently ongoing. 

<table><tr><td>Code</td><td>Description</td><td>Possible Causes</td><td>Solution Proposals</td></tr><tr><td>0</td><td>File not tagged with ELF magic number</td><td>The ELF parser attempted to load an ELF file that does not contain the ELF file byte identification pattern</td><td>1. Wrong file selected 2. File corrupted</td></tr><tr><td>1</td><td>The ELF parser attempted to load an ELF file that is not an executable program (instead the file is most likely a shared object)</td><td>Incorrect toolchain settings or build target</td><td>Check toolchain settings</td></tr><tr><td>2</td><td>The ELF parser attempted to load an ELF file having an unspecified class (ELF_CLASS_NONE)</td><td>Incorrect toolchain settings or build target</td><td>Check toolchain settings</td></tr><tr><td>3</td><td>The ELF parser attempted to load an ELF file having an unspecified data encoding (ELF_DATA_NONE)</td><td>Incorrect toolchain settings or build target</td><td>Check toolchain settings</td></tr><tr><td>4</td><td>The ELF parser attempted to load an ELF file whose header version number is not EV_CURRENT</td><td>Incorrect toolchain settings or build target</td><td>Check toolchain settings</td></tr><tr><td>5</td><td>The ELF parser attempted to load an ELF file that has an unsupported file version number</td><td>Incorrect toolchain settings or unsupported file format</td><td>Check toolchain settings</td></tr><tr><td>6</td><td>The ELF parser attempted to load an ELF file but the maximum number of ELF files that can be simultaneously opened is already open</td><td>ELF files previously opened in Ozone were not closed correctly</td><td>Contact SEGGER support (see Support on page 390)</td></tr><tr><td>7</td><td>The ELF parser attempted to load an ELF file but could not open the file for reading</td><td>1. Incorrect file access permissions. 2. Corrupt file header</td><td>1. Check your file system access permissions 2. Check that the file is not in use by another process 3. contact the system administrator</td></tr><tr><td>8</td><td>The ELF parser attempted to load an ELF file whose internal file size information does not match the actual file size</td><td>1. File was binary modified by an external tool (e.g. readelf or instal-1_name_tool)</td><td>Rebuild the ELF file</td></tr><tr><td>9</td><td>Not enough free RAM to load the ELF file.</td><td>The ELF file contains more debug symbols than fit into Host PC RAM</td><td>Insufficient target RAM</td></tr><tr><td>10</td><td>The ELF parser attempted to load an ELF file but encountered an error while reading file contents from the hard disk</td><td>1. Incorrect file access permissions. 2. Corrupt file header</td><td>1. Check your file system access permissions 2. Check that the file is not in use by another process 3. contact the system administrator</td></tr><tr><td>11</td><td>The ELF parser attempted to initialize its DWARF parser subcomponent, which failed</td><td>1. Corrupted ELF program file</td><td>Check toolchain settings</td></tr><tr><td>12</td><td>The ELF parser attempted to load an ELF file that cannot be executed on the selected target</td><td>Incorrect toolchain settings or build target e.g. word size mismatch (32-bit/64-bit) or target processor type mismatch</td><td>Check toolchain settings</td></tr><tr><td>13</td><td>The ELF parser attempted to load an ELF file whose data endianess does not match the target settings</td><td>1. Project setting 'Target.SetEndianess' not present or set incorrectly 2. Incorrect toolchain settings pertaining to the byte order of the output file</td><td>1. Project setting 'Target.SetEndianess' not present or set incorrectly 2. Incorrect toolchain settings pertaining to the byte order of the output</td></tr><tr><td>14</td><td>The ELF parser attempted to load an ELF file whose instruction endianess does not match the target settings</td><td>1. Project setting 'Target.SetEndianess' not present or set incorrectly 2. Incorrect toolchain settings pertaining to the byte order of the output file</td><td>1. Project setting 'Target.SetEndianess' not present or set incorrectly 2. Incorrect toolchain settings pertaining to the byte order of the output</td></tr><tr><td>78</td><td>RTT could not be activated.</td><td>Hardware setup does not support background memory access.</td><td>1. verify that the target application uses SEG-GER's RTT library. 2. verify that the hardware setup supports background memory access.</td></tr><tr><td>84</td><td>High speed sampling could not be started.</td><td>Hardware setup does not support background memory access.</td><td>Check the sampling frequency and verify that the hardware setup supports background memory access.</td></tr><tr><td>86</td><td>The project script contains a syntax or semantical error</td><td>The project file was created with a newer version of Ozone and contains identifiers not supported by the current installation</td><td>Check project file for valid syntax. Remove commands and identifiers from the project file that are not supported by the current installation.</td></tr><tr><td>90</td><td>The file path to the CMSIS-SVD file containing the register set description for the selected target is not valid</td><td>1. Incorrect input to command 'Project.AddSvdFile' 2. Command 'Project.AddSvdFile not specified and a default file path is not available. 3. Incorrect use of command Project.Ad-dSvdFile (must be placed in project script function 'OnProjectLoad')</td><td>Add command Project.AddSvdFile to project script function OnProjectLoad</td></tr><tr><td>103</td><td>The ELF parser is out of memory</td><td>The ELF file contains more debug symbols than fit into Host PC RAM</td><td>Reduce the amount of debugging information emitted to the program file (e.g. use -g1 instead of -g3 on GCC and similar measures)</td></tr><tr><td>104</td><td>The ELF parser encountered an internal error while parsing a data section</td><td>Software bug in the employed toolchain or in Ozone's ELF parser.</td><td>Contact SEGGER support (see \ref{Support})</td></tr><tr><td>105</td><td>The ELF parser encountered an empty data section</td><td>Incorrect toolchain settings</td><td>Check toolchain settings</td></tr><tr><td>106</td><td>The ELF parser encountered an invalid debug symbol reference (specified as file offset). The file offset does not point to the base of a debug symbol.</td><td>1. Unsupported debug symbol format or extension. 2. Software bug in the employed toolchain or in Ozone's ELF parser</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>107</td><td>The ELF parser encountered an invalid symbol location reference (specified as file offset). The file offset does not point to the base of a symbol location record.</td><td>1. Unsupported debug symbol format or extension. 2. Software bug in the employed toolchain or in Ozone's ELF parser</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>108</td><td>The ELF parser encountered an unsupported symbol attribute format</td><td>Unsupported debug symbol format or extension</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>109</td><td>The symbol location decoder encountered an unsupported operand</td><td>Unsupported debug symbol format or extension</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>110</td><td>The program file does not contain debug information</td><td>The toolchain settings are not set to not generate DWARF debug information</td><td>Change toolchain settings to generate DWARF debug information</td></tr><tr><td>111</td><td>The ELF parser encountered a compilation unit whose byte size is less than expected from the unit's header information</td><td>Software bug in the employed toolchain or in Ozone's ELF parser</td><td>Contact SEGGER support (see \ref{Support})</td></tr><tr><td>112</td><td>The ELF parser encountered a debug symbol encoded in an unsupported format</td><td>Unsupported debug symbol format or extension</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>113</td><td>ELF data section \em{debug_loc} has an unexpected byte size</td><td>1. Unsupported debug symbol format or extension. 2. Software bug inthe employed toolchain or in Ozone's ELF parser</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>114</td><td>ELF data section \em{de-bug_line} has an unexpected byte size</td><td>1. Unsupported debug symbol format or extension. 2. Software bug in the employed toolchain or in Ozone's ELF parser</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>115</td><td>ELF data section \em{de-bug_frame} has an unexpected byte size</td><td>1. Unsupported debug symbol format or extension. 2. Software bug in the employed toolchain or in Ozone's ELF parser</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>116</td><td>The address mapping table decoder encountered an invalid file index</td><td>Software bug in the employed toolchain or in Ozone's ELF parser</td><td>Contact SEGGER support (see \ref{Support})</td></tr><tr><td>117</td><td>The address mapping table decoder encountered an invalid directory index</td><td>Software bug in the employed toolchain or in Ozone's ELF parser</td><td>Contact SEGGER support (see \ref{Support})</td></tr><tr><td>118</td><td>ELF data section \em{de-bug_frame} contains an unsupported address size field</td><td>1. Unsupported debug symbol format or extension. 2. Software bug in the employed toolchain or in Ozone's ELF parser</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>119</td><td>ELF data section \em{de-bug_frame} contains an unsupported segment size field</td><td>1. Unsupported debug symbol format or extension. 2. Software bug in the employed toolchain or in Ozone's ELF parser</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>120</td><td>The ELF parser encountered an inconsistency within call frame information data</td><td>Software bug in the employed toolchain</td><td>Contact SEGGER support (see \ref{Support})</td></tr><tr><td>121</td><td>ELF data section \em{de-bug_frame} contains an unsupported data augmentation</td><td>Unsupported debug symbol format or extension</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>122</td><td>The call frame information decoder encountered an internal error state</td><td>1. Unsupported debug symbol format or extension. 2. Software bug in the employed toolchain or in Ozone's ELF parser</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>123</td><td>ELF data section \em{de-bug_frame} is encoded in an unsupported format</td><td>1. Unsupported debug symbol format or extension. 2. Software bug in the employed toolchain or in Ozone's ELF parser</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>124</td><td>The ELF parser encountered an invalid address range reference (specified as file offset). The file offset does not point to the base of an address range record</td><td>1. Unsupported debug symbol format or extension. 2. Software bug in the employed toolchain or in Ozone's ELF parser</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>125</td><td>The program macro information decoder encoun-tered an internal error state</td><td>1. Unsupported debug symbol format or extensionsion. 2. Software bug in the employed toolchain or in Ozone's ELF parser</td><td>Change the debug information output format(e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>129</td><td>The ELF parser reports that a debugging information entry at a specific section offset could not be parsed/generated</td><td>1. Unsupported debug symbol format or extension. 2. Program file contains corrupted DWARF debug information</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>130</td><td>The DWARF parser encountered an error parsing the debug info for a type unit</td><td>-1. Unsupported debug symbol format or extension. 2. Program file contains corrupted DWARF debug information</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>131</td><td>The DWARF parser encountered an error parsing the debug info for a compile unit</td><td>1. Unsupported debug symbol format or extension. 2. Program file contains corrupted DWARF debug information</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>132</td><td>The DWARF parser encountered an error parsing the source file info of a compile unit</td><td>1. Unsupported debug symbol format or extension. 2. Program file contains corrupted DWARF debug information</td><td>Change the debug information output format (e.g. from DWARF-5 to DWARF-4)</td></tr><tr><td>133</td><td>An incorrect memory zone name was input by the user</td><td>1. Incorrect user input. 2. Ozone failed to determine the names of the target's memory zones</td><td>The list of available memory zones is printed along with this warning. If an incorrect input can be ruled out, contact SEG-GER support (see \ref{Support})</td></tr><tr><td>134</td><td>A requested power sampling frequency is not supported by the hardware setup</td><td>J-Link/J-Trace debug probes currently support power sampling rates of up to 100 kHz depending on the model</td><td>Update J-Link software drivers (e.g. by using the J-Link DLL Updater tool)</td></tr><tr><td>135</td><td>Power sampling could not be started</td><td>1. Power output to the target is not enabled (see System Variable Identifiers on page 277). 2. The hardware setup does not support power sampling</td><td>1. Enable power output (see \ref{Power Sampling Window}). 2. Update J-Link software drivers (e.g. by using the J-Link DLL Updater tool)</td></tr><tr><td>137</td><td>The debuggee uses embOS-specific functionality, but an RTOS-awareness plugin was not loaded</td><td>Missing use of command Project.SetOSPlugin</td><td>Add command 'Project.SetOSPlugin("embOSPlugin")' to the project file</td></tr><tr><td>138</td><td>The debuggee uses FreeRTOS-specific functionality, but an RTOS-awareness plugin was not loaded</td><td>Missing use of command Project.SetOSPlugin</td><td>Add command 'Project.SetOSPlugin("FreeRTOSPlugin")' to the project file</td></tr><tr><td>178</td><td>All physical addresses in program segments are 0x0</td><td>Linker information may be incorrect or build tool chain does not fill-in physical addresses</td><td>Add command 'Edit.Sys-Var(VAR_DOWNLOAD_ADDR, DL_VMA)' to the project file</td></tr><tr><td>179</td><td>All virtual addresses in program segments are 0x0</td><td>Linker information may be incorrect or build tool chain does not fill-in virtual addresses</td><td>command 'Edit.Sys-Var (VAR_DOWNLOAD_ADDR, DL_PMA)' to the project file or remove command 'Edit.SysVar (VAR_DOWNLOAD_ADDR, DL_VMA)' from the project file</td></tr><tr><td>183</td><td>Illegal command found in script function OnStartupComplete</td><td>Illegal command added to script function OnStartupComplete</td><td>Remove the respective command. Check if it should be moved to OnDebugStartBreakSym Reached</td></tr><tr><td>184</td><td>The debuggee uses FreeRTOS-specific functionality, but an RTOS-awareness plugin was not loaded</td><td>Missing use of command Project.SetOSPlugin</td><td>Create an RTOS-awareness script and add command 'Project.SetOSPlugin("")' to the project file</td></tr><tr><td>186</td><td>The debuggee uses Zephyr-specific functionality, but an RTOS-awareness plugin was not loaded</td><td>Missing use of command Project.SetOSPlugin</td><td>Add command 'Project.SetOSPlugin("ZephyrPlugin")' to the project file</td></tr></table>

# 7.7 Minidumps

When Ozone crashes due to an unexpected condition, a compact crash report (minidump) is stored to the file system. 

Users are kindly asked to include the minidump within bug reports, as it greatly simplifies the task of locating the bug for the Ozone team. 

Minidumps are stored to the following directory: 

<table><tr><td>Operating System</td><td>Directory</td></tr><tr><td>Windows</td><td>%LOCALAPPDATA%/SEGGER/Ozone</td></tr><tr><td>Linux</td><td>$HOME/.local/share/data/SEGGER/Ozone</td></tr><tr><td>macOS</td><td>$HOME/Library/Application Support/SEGGER/Ozone</td></tr></table>

The full path of the minidump is indicated by a popup dialog that will be shown when the crash occurs. Additionally, the file path will be printed to the standard error output channel (stderr). The file extension of Ozone minidumps is “dmp”. 

# 7.8 Action Tables

The following tables provide a quick reference on user actions provided by Ozone (see User Actions on page 43). 

# 7.8.1 Breakpoint Actions

Actions that modify the debugger’s breakpoint state. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Break.Clear</td><td>Clears an instruction breakpoint.</td></tr><tr><td>Break.ClearOnSrc</td><td>Clears a source breakpoint.</td></tr><tr><td>Break.ClearOnData</td><td>Clears a data breakpoint.</td></tr><tr><td>Break.ClearOnSymbol</td><td>Clears a data breakpoint on a symbol.</td></tr><tr><td>Break.ClearAllOnData</td><td>Clears all data breakpoints.</td></tr><tr><td>Break.ClearAll</td><td>Clears all code breakpoints.</td></tr><tr><td>Break.Disable</td><td>Disables an instruction breakpoint.</td></tr><tr><td>Break.DisableOnSrc</td><td>Disables a source breakpoint.</td></tr><tr><td>Break.DisableOnData</td><td>Disables a data breakpoint.</td></tr><tr><td>Break.DisableOnSymbol</td><td>Disables a data breakpoint on a symbol.</td></tr><tr><td>Break.Enable</td><td>Enables an instruction breakpoint.</td></tr><tr><td>Break.EnableOnSrc</td><td>Enables a source breakpoint.</td></tr><tr><td>Break.EnableOnData</td><td>Enables a data breakpoint.</td></tr><tr><td>Break.EnableOnSymbol</td><td>Enables a data breakpoint on a symbol.</td></tr><tr><td>Break.Edit</td><td>Edits a breakpoints advanced properties.</td></tr><tr><td>Break.EditOnData</td><td>Edits a data breakpoint.</td></tr><tr><td>Break.EditOnSymbol</td><td>Edits a data breakpoint on a symbol.</td></tr><tr><td>Break.OnChange</td><td>Sets a data breakpoint on a symbol.</td></tr><tr><td>Break.Set</td><td>Sets an instruction breakpoint.</td></tr><tr><td>Break.SetEx</td><td>Sets an instruction breakpoint.</td></tr><tr><td>Break.SetOnSrc</td><td>Sets a source breakpoint.</td></tr><tr><td>Break.SetOnSrcEx</td><td>Sets a source breakpoint.</td></tr><tr><td>Break.SetType</td><td>Sets a breakpoint&#x27;s implementation type.</td></tr><tr><td>Break.SetCommand</td><td>Assigns a script callback function to a breakpoint.</td></tr><tr><td>Break.SetCmdOnAddr</td><td>Assigns a script callback function to a breakpoint.</td></tr><tr><td>Break.SetOnData</td><td>Sets a data breakpoint.</td></tr><tr><td>Break.SetOnSymbol</td><td>Sets a data breakpoint on a symbol.</td></tr><tr><td>Break.SetVectorCatch</td><td>Edits the vector catch state.</td></tr></table>

# 7.8.2 Code Profile Actions

Code profile related actions. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Coverage.Exclude</td><td>Filters program entities from the code coverage statistic.</td></tr><tr><td>Coverage.Include</td><td>Re-adds program entities to the code coverage statistic.</td></tr><tr><td>Coverage.ExcludeNOPs</td><td>Filters trailing NOPs from the code coverage statistic.</td></tr><tr><td>Profile.Exclude</td><td>Filters program entities from the code profile statistic.</td></tr><tr><td>Profile.Include</td><td>Re-adds program entities to the code profile statistic.</td></tr><tr><td>Profile.Reset</td><td>Clears code profile data and resets all execution counters.</td></tr></table>

# 7.8.3 Debug Actions

Actions that modify the program execution point and that configure the debugger’s connection, reset and stepping behavior. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Debug.Connect</td><td>Connects the debugger to the target.</td></tr><tr><td>Debug.Continue</td><td>Resumes program execution.</td></tr><tr><td>Debug.Disconnect</td><td>Disconnects the debugger from the target.</td></tr><tr><td>Debug.Download</td><td>Downloads the program file to the target.</td></tr><tr><td>Debug.Halt</td><td>Halts program execution.</td></tr><tr><td>Debug.IsHalted</td><td>Queries the program state.</td></tr><tr><td>Debug.Reset</td><td>Reset the program.</td></tr><tr><td>Debug.ReadIntoInstCache</td><td>Reads a code block into the instruction cache.</td></tr><tr><td>Debug.RunTo</td><td>Advances program execution to a particular location.</td></tr><tr><td>Debug.SetConnectMode</td><td>Sets the connection mode.</td></tr><tr><td>Debug.Start</td><td>Starts the debug session.</td></tr><tr><td>Debug.Stop</td><td>Stops the debug session.</td></tr><tr><td>Debug.StepInto</td><td>Steps into the current function.</td></tr><tr><td>Debug.StepOver</td><td>Steps over the current function.</td></tr><tr><td>Debug.StepOut</td><td>Steps out of the current function.</td></tr><tr><td>Debug.SetNextPC</td><td>Sets the next machine instruction to be executed.</td></tr><tr><td>Debug.SetNextStatement</td><td>Sets the next source statement to be executed.</td></tr><tr><td>Debug.SetResetMode</td><td>Sets the reset mode.</td></tr><tr><td>Debug.SaveSnapshot</td><td>Saves a debug snapshot.</td></tr><tr><td>Debug.LoadSnapshot</td><td>Loads a debug snapshot.</td></tr></table>

# 7.8.4 Edit Actions

Actions that edit behavioral and appearance settings of the debugger. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Edit.Color</td><td>Edits an application color.</td></tr><tr><td>Edit.DisplayFormat</td><td>Edits an item&#x27;s integer value display format.</td></tr><tr><td>Edit.Font</td><td>Edits an application font.</td></tr><tr><td>Edit.MemZone</td><td>Edits the memory zone of a watched expression.</td></tr><tr><td>Edit.Preference</td><td>Edits a user preference.</td></tr><tr><td>Edit.RefreshRate</td><td>Edits the refresh rate of a window or watched expression.</td></tr><tr><td>Edit.SysVar</td><td>Edits a system variable.</td></tr></table>

# 7.8.5 ELF Actions

Actions for retrieving ELF program file information. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Elf.GetBaseAddr</td><td>Returns the program file&#x27;s download address.</td></tr><tr><td>Elf.GetFileClass</td><td>Returns the ELF file class of the program file.</td></tr><tr><td>Elf.GetEntryPointPC</td><td>Returns the initial value of the program counter.</td></tr><tr><td>Elf.GetEntryPointPC</td><td>Returns the first PC of the program&#x27;s entry function.</td></tr><tr><td>ElfquarterValue</td><td>Evaluates a symbol expression.</td></tr><tr><td>Elf quarterEndianess</td><td>Returns the program file&#x27;s byte order.</td></tr><tr><td>Elf.SetConfig</td><td>Configures the ELF parser.</td></tr><tr><td>Elf.PrintSectionInfo</td><td>Prints ELF file section information.</td></tr></table>

# 7.8.6 Export Actions

Actions that export debug session data to CSV or text files. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Export.CodeProfile</td><td>Exports code profile data.</td></tr><tr><td>Export.DataGraphs</td><td>Exports all data graphs to a CSV file.</td></tr><tr><td>Export.Disassembly</td><td>Exports program disassembly.</td></tr><tr><td>Export.PowerGraphs</td><td>Exports all power graphs to a CSV file.</td></tr><tr><td>Export.Trace</td><td>Exports instruction trace data to a CSV file.</td></tr></table>

# 7.8.7 File Actions

Actions that perform file system and related operations. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>File.Close</td><td>Closes a source code document.</td></tr><tr><td>File.CloseAll</td><td>Closes all open source code documents.</td></tr><tr><td>File.CloseAllButThis</td><td>Closes all but the active source code document.</td></tr><tr><td>File.CloseAllUnedited</td><td>Closes all unedited documents.</td></tr><tr><td>File.Exit</td><td>Closes the application.</td></tr><tr><td>File.Find</td><td>Searches for a text pattern.</td></tr><tr><td>File.Load</td><td>Loads a file.</td></tr><tr><td>File.NewProject</td><td>Creates a new project.</td></tr><tr><td>File.NewProjectWizard</td><td>Opens the Project Wizard.</td></tr><tr><td>File.Open</td><td>Opens a file.</td></tr><tr><td>File.OpenRecent</td><td>Reopens a recently opened program file.</td></tr><tr><td>File.OpenProjectInEditor</td><td>Opens the project file within the source viewer.</td></tr><tr><td>File.Reload</td><td>Reloads a file from disk.</td></tr><tr><td>File.SaveProjectAs</td><td>Saves the project file under a new file path to disk.</td></tr><tr><td>File.Save</td><td>Saves an open document to disk.</td></tr><tr><td>File.SaveAs</td><td>Saves an open document under a new file path to disk.</td></tr><tr><td>File.SaveCopyAs</td><td>Saves a copy of an open document to disk.</td></tr><tr><td>File.SaveAll</td><td>Saves all modified files.</td></tr><tr><td>File.SelectInExplorer</td><td>Selects a source file within the file explorer.</td></tr></table>

# 7.8.8 Find Actions

Actions that locate program entities. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Find.Function</td><td>Locates a program function.</td></tr><tr><td>Find.GlobalData</td><td>Locates a global symbol.</td></tr><tr><td>Find.SourceFile</td><td>Locates a source file.</td></tr><tr><td>Find.Text</td><td>Opens the Quick Find Widget.</td></tr><tr><td>Find.TextInFiles</td><td>Opens the Find In Files Dialog.</td></tr><tr><td>Find.TextInTrace</td><td>Opens the Find In Trace Dialog.</td></tr></table>

# 7.8.9 Help Actions

Actions that display help related information. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Help.About</td><td>Shows the About Dialog.</td></tr><tr><td>Help.Commands</td><td>Prints the command help to the Console Window.</td></tr><tr><td>Help.UserGuide</td><td>Displays the user guide and reference manual.</td></tr><tr><td>Help.ReleaseNotes</td><td>Displays the release notes.</td></tr><tr><td>Help.LicenseManager</td><td>Opens the license manager.</td></tr></table>

# 7.8.10 J-Link Actions

Actions that perform J-Link operations. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Exec.AddCommandOnOpen</td><td>Schedules a J-Link command to be executed immediately before or after opening J-Link connection (i.e. JLink_Open() is called).</td></tr><tr><td>Exec.Connect</td><td>Connects the debugger to the target.</td></tr><tr><td>Exec.Command</td><td>Executes a J-Link/J-Trace command.</td></tr><tr><td>Exec.Download</td><td>Downloads a program or a data file to target memory.</td></tr><tr><td>Exec.Reset</td><td>Performs a hardware reset of the target.</td></tr></table>

# 7.8.11 OS Actions

Actions that perform RTOS related operations. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>OS.AddContextSwitchSymbol</td><td>Identifies a code symbol that executes a task switch.</td></tr></table>

# 7.8.12 Process Actions

Actions that control interaction with external processes. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Process.Exec</td><td>Spawns a process and executes an external application.</td></tr></table>

# 7.8.13 Project Actions

Actions that configure the debugger for operation in a particular software and hardware environment. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Project.AddSvdFile</td><td>Adds a register set description file.</td></tr><tr><td>Project.AddRTTSearchRange</td><td>RTT configuration command.</td></tr><tr><td>Project.AddFileAlias</td><td>Sets a file path alias.</td></tr><tr><td>Project.AddPathSubstitute</td><td>Replaces substrings within source file paths.</td></tr><tr><td>Project.AddRootPath</td><td>Specifies the program's root path.</td></tr><tr><td>Project.AddSearchPath</td><td>Adds a path to the program's list of search paths.</td></tr><tr><td>Project.ConfigSWO</td><td>Configures the Serial Wire Output (SWO) interface.</td></tr><tr><td>Project.ConfigSemihosting</td><td>Configures the Semihosting interface.</td></tr><tr><td>Project.ConfigDisassembly</td><td>Edits disassembler options.</td></tr><tr><td>Project.DisableSessionSave</td><td>Disables saving of individual session information.</td></tr><tr><td>Project.RelocateSymbols</td><td>Relocates one or multiple symbols.</td></tr><tr><td>Project.SetDevice</td><td>Specifies the target device.</td></tr><tr><td>Project.SetFlashLoader</td><td>Specifies the flash loader(s) to be used for one or more flash banks.</td></tr><tr><td>Project.SetHostIF</td><td>Specifies the host interface.</td></tr><tr><td>Project.SetTargetIF</td><td>Specifies the target interface.</td></tr><tr><td>Project.SetTIFSpeed</td><td>Specifies the target interface speed.</td></tr><tr><td>Project.SetJTAGConfig</td><td>Configures the JTAG target interface.</td></tr><tr><td>Project.SetTraceSource</td><td>Selects the trace source to use.</td></tr><tr><td>Project.SetTracePortWidth</td><td>Specifies the number of trace pins comprising the TP.</td></tr><tr><td>Project.SetTraceTiming</td><td>Configures the trace pin sampling delays.</td></tr><tr><td>Project.SetRTT</td><td>Enables or disables Real Time Transfer (RTT).</td></tr><tr><td>Project.SetSWO</td><td>Enables or disables Serial Wire Output (SWO) capture.</td></tr><tr><td>Project.SetCorePlugin</td><td>Specifies the file path of the target support plugin.</td></tr><tr><td>Project.SetDisassemblyPlugin</td><td>Specifies the disassembly support plugin to be used.</td></tr><tr><td>Project.SetSmartViewPlugin</td><td>Specifies the SmartView plugin to be used.</td></tr><tr><td>Project.SetOSPlugin</td><td>Specifies the RTOS awareness plugin to be used.</td></tr><tr><td>Project.SetBPType</td><td>Sets the allowed breakpoint implementation type.</td></tr><tr><td>Project.SetMemZoneRunning</td><td>Sets the default zone accessed when the CPU is running.</td></tr><tr><td>Project.SetJLinkScript</td><td>Sets the J-Link-Script to be executed on debug start.</td></tr><tr><td>Project.SetJLinkLogFile</td><td>Sets the text file that receives J-Link/J-Trace logging output. In case of debugging via a GDB server the communication between GDB client and GDB server is written into that file.</td></tr><tr><td>Project.SetConsoleLogFile</td><td>Sets the text file that receives console window output.</td></tr><tr><td>Project.SetTerminalLogFile</td><td>Sets the text file that receives terminal window output.</td></tr></table>

# 7.8.14 Register Actions

Actions that inform about target register properties. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Register.Addr</td><td>Returns the memory location of a target register.</td></tr></table>

# 7.8.15 Script Actions

Actions that perform script operations. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Script.DefineConst</td><td>Defines an integer constant to be used within the project script.</td></tr><tr><td>Script.Exec</td><td>Executes a project file script function.</td></tr></table>

# 7.8.16 Show Actions

Actions that navigate to particular objects displayed on the graphical user interface. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Show.CallGraph</td><td>Displays the call graph of a function.</td></tr><tr><td>Show.Data</td><td>Displays the data location of a program variable.</td></tr><tr><td>Show.Definition</td><td>Displays the source code definition location of a symbol.</td></tr><tr><td>Show.Declaration</td><td>Displays the source code declaration location of a symbol.</td></tr><tr><td>Show.Disassembly</td><td>Displays the assembly code of an object.</td></tr><tr><td>Show.InstTrace</td><td>Displays a position in the instruction execution history.</td></tr><tr><td>Show.Line</td><td>Displays a text line in the active document.</td></tr><tr><td>Show.Memory</td><td>Displays a memory location.</td></tr><tr><td>Show.MemoryMap</td><td>Displays a symbol within the memory map of the target.</td></tr><tr><td>Show.NextResult</td><td>Displays the next search result item.</td></tr><tr><td>Show.PC</td><td>Displays the PC instruction in the Disassembly Window.</td></tr><tr><td>Show.PCLine</td><td>Displays the PC line in the Source Viewer.</td></tr><tr><td>Show.PrevResult</td><td>Displays the previous search result item.</td></tr><tr><td>Show.Source</td><td>Displays the source code location of an object.</td></tr><tr><td>Show.ValueData</td><td>Displays the symbol pointed to within the memory window.</td></tr><tr><td>Show.ValueDisassembly</td><td>Displays the symbol pointed to within the disassembly window.</td></tr><tr><td>Show.ValueSource</td><td>Displays the symbol pointed to within the source viewer.</td></tr></table>

# 7.8.17 Snapshot Actions

Actions to program snapshot operations. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Snapshot.LoadReg</td><td>Reads a register from a snapshot and writes it to target.</td></tr><tr><td>Snapshot.LoadU32</td><td>Reads a memory value from a snapshot and writes it to target.</td></tr><tr><td>Snapshot.ReadReg</td><td>Reads a register from a snapshot.</td></tr><tr><td>Snapshot.ReadU32</td><td>Reads a memory value from a snapshot.</td></tr><tr><td>Snapshot.SaveReg</td><td>Saves a register to a snapshot.</td></tr><tr><td>Snapshot.SaveU32</td><td>Saves a memory value to a snapshot.</td></tr></table>

# 7.8.18 Target Actions

Actions that perform target memory and register IO. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Target.AddMemorySegment</td><td>Adds a memory segment to the memory map.</td></tr><tr><td>Target.EraseChip</td><td>Erases the target&#x27;s FLASH memory (to 0xFF).</td></tr><tr><td>Target.FillMemory</td><td>Fills a block of target memory with a particular value.</td></tr><tr><td>Target.FillMemoryEx</td><td>Fills a block of target memory with a particular value and a particular word width.</td></tr><tr><td>Target.GetReg</td><td>Reads a target register.</td></tr><tr><td>Target.LoadMemory</td><td>Downloads the contents of a data file to target memory.</td></tr><tr><td>Target.LoadMemoryMap</td><td>Loads a memory map from a memory map file.</td></tr><tr><td>Target.PowerOn</td><td>Toggles target power supply by J-Link/J-Trace.</td></tr><tr><td>Target.ReadU32</td><td>Reads a word from target memory.</td></tr><tr><td>Target.ReadU16</td><td>Reads a half word from target memory.</td></tr><tr><td>Target.ReadU8</td><td>Reads a byte from target memory.</td></tr><tr><td>Target.SaveMemory</td><td>Saves a block of target memory to a binary data file.</td></tr><tr><td>Target.SetAccessWidth</td><td>Specifies the memory access width.</td></tr><tr><td>Target.SetEndianess</td><td>Configures the debugger for a particular data endianess.</td></tr><tr><td>Target.SetReg</td><td>Writes a target register.</td></tr><tr><td>Target.WriteU32</td><td>Writes a word to target memory.</td></tr><tr><td>Target.WriteU16</td><td>Writes a half word to target memory.</td></tr><tr><td>Target.WriteU8</td><td>Writes a byte to target memory.</td></tr></table>

# 7.8.19 Timeline Actions

Actions related to the Timeline Window. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Timeline.Reset</td><td>Resets trace and sampling data.</td></tr></table>

# 7.8.20 Tools Actions

Actions that open tool dialogs. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Tools.DebugSettings</td><td>Opens the Debug Settings Dialog.</td></tr><tr><td>Tools.Preferenceces</td><td>Opens the User Preference Dialog.</td></tr><tr><td>Tools.SemihostingSettings</td><td>Opens the Semihosting Settings Dialog.</td></tr><tr><td>Tools.SysVars</td><td>Opens the System Variable Editor.</td></tr><tr><td>Tools.TraceSettings</td><td>Opens the Trace Settings Dialog.</td></tr></table>

# 7.8.21 Toolbar Actions

Actions that modify the state of toolbars. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Toolbar.Show</td><td>Displays a toolbar.</td></tr><tr><td>Toolbar.Close</td><td>Hides a toolbar.</td></tr><tr><td>Toolbar.AddCustomButton</td><td>Adds a button to the Custom Toolbar.</td></tr><tr><td>Toolbar.RemoveCustomButton</td><td>Removes a button from the Custom Toolbar.</td></tr><tr><td>Toolbar.EnableCustomButton</td><td>Enables a button in the Custom Toolbar.</td></tr><tr><td>Toolbar.DisableCustomButton</td><td>Disables a button in the Custom Toolbar.</td></tr><tr><td>Toolbar.PressButton</td><td>Performs the same action as when clicking on a button in a toolbar.</td></tr></table>

# 7.8.22 Trace Actions

Trace-related actions. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Trace.SetPoint</td><td>Sets a tracepoint.</td></tr><tr><td>Trace.ClearPoint</td><td>Clears a tracepoint.</td></tr><tr><td>Trace.EnablePoint</td><td>Enables a tracepoint.</td></tr><tr><td>Trace.DisablePoint</td><td>Disables a tracepoint.</td></tr><tr><td>Trace.ClearAllPoints</td><td>Clears all tracepoints.</td></tr><tr><td>Trace.Reset</td><td>Resets instruction trace data.</td></tr></table>

# 7.8.23 Utility Actions

Script function utility actions. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Util.Error</td><td>Shows an error message box and stops the debug session.</td></tr><tr><td>Util.Log</td><td>Prints a message to the console window.</td></tr><tr><td>Util.LogHex</td><td>Prints a formatted message to the console window.</td></tr><tr><td>Util.Sleep</td><td>Pauses the current operation for a given amount of time.</td></tr></table>

# 7.8.24 Window Actions

Actions that edit the state of debug information windows. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Window.Add</td><td>Adds a symbol to a window.</td></tr><tr><td>Window.Close</td><td>Closes a window.</td></tr><tr><td>Window.CloseAll</td><td>Closes all windows.</td></tr><tr><td>Window.Clear</td><td>Clears a window.</td></tr><tr><td>Window.CollapseAll</td><td>Collapses all items of a window.</td></tr><tr><td>Window.ExpandAll</td><td>Expands all items of a window.</td></tr><tr><td>Window.Export</td><td>Exports the window content to file.</td></tr><tr><td>Window.Insert</td><td>Inserts a symbol into a window.</td></tr><tr><td>Window.Remove</td><td>Removes a symbol from a window.</td></tr><tr><td>Window.Show</td><td>Shows a window.</td></tr><tr><td>Window.SetDisplayFormat</td><td>Sets a window&#x27;s integer value display format.</td></tr><tr><td>Window.ShowFullScreen</td><td>Toggles main window full screen mode.</td></tr><tr><td>Window.WaitForUpdateComplete</td><td>Waits until all debug windows have completed updating following a change of the program execution point.</td></tr></table>

# 7.8.25 Watch Actions

Actions affiliated with the Watched Data Window. 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Watch.Add</td><td>Adds an expression to the Watched Data Window</td></tr><tr><td>Watch.Insert</td><td>Inserts an expression into the Watched Data Window</td></tr><tr><td>Watch.Remove</td><td>Removes an expression from the Watched Data Window</td></tr><tr><td>Watch.Quick</td><td>Shows an expression within the Quick Watch Dialog</td></tr></table>

# 7.9 User Actions

# 7.9.1 File Actions

# 7.9.1.1 File.Close

Closes a document (see Source Viewer on page 156). 

# Prototype

int File.Close(const char* sFilePathOrName); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePathOr-Name</td><td>File path (or name) of a source file (see File Path Arguments on page 222).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Window → Close Document (Ctrl+F4) 

# 7.9.1.2 File.CloseAll

Closes all open documents (see File Menu on page 45). 

# Prototype

int File.CloseAll(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Window → Close All Documents (Ctrl+Alt+F4) 

# 7.9.1.3 File.CloseAllButThis

Closes all but the active document (see Source Viewer on page 156). 

# Prototype

int File.CloseAllButThis(); 

# Return Value

-1: error 

0: success 

# GUI Access

Document Tab → Context Menu → Close All But This (Ctrl+Shift+F4) 

# 7.9.1.4 File.CloseAllUnedited

Closes all unedited documents (see Source Viewer on page 156). 

# Prototype

int File.CloseAllUnedited(); 

# Return Value

-1: error 

0: success 

# GUI Access

Document Tab → Context Menu → Close All Unedited Documents 

# 7.9.1.5 File.Exit

Closes the application (see File Menu on page 45). 

# Prototype

int File.Exit(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → File → Exit (Alt+F4) 

# 7.9.1.6 File.Find

Searches a text pattern in source code documents (see Find In Files Dialog on page 71). 

# Prototype

int File.Find(const char* sFindWhat); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Find → Find In Files (Ctrl+Shift+F) 

# 7.9.1.7 File.Load

Downloads a program or data file to target memory. This command essentially performs the same operation as File.Open, but it does not reset the target prior to download and does not perform the initial program operation (see Download Behavior Comparison on page 198). When an ELF or compatible program file is specified, its debug symbols replace any previously loaded debug symbols. 

Note 

Special care must be taken when placing this command into script functions (see Avoiding Script Function Recursions on page 198). 

# Prototype

int File.Load(const char* sFilePath, U64 Address); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Path to a program or data file (see File Path Arguments on page 222).</td></tr><tr><td>Address</td><td>Memory address to download the data contents to. In case the address is provided by the file itself, 0 can be specified.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.1.8 File.NewProject

Creates a new project (see File Menu on page 45). 

# Prototype

int File.NewProject(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → File → New → New Project (Ctrl+N) 

# 7.9.1.9 File.NewProjectWizard

Opens the Project Wizard (see Project Wizard on page 35). 

# Prototype

int File.NewProjectWizard(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → File → New → New Project Wizard (Ctrl+Alt+N) 

# 7.9.1.10 File.Open

Opens a file (see File Menu on page 45). When a program file is opened and the debug session is running, the program is automatically downloaded to target memory. 

# Note

Special care must be taken when placing this command into script functions (see Avoiding Script Function Recursions on page 198). 

# Prototype

int File.Open(const char* sFilePathOrName); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePathOr-Name</td><td>File path (or name) of a project-, source- or program-file (see File Path Arguments on page 222).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → File → Open (Ctrl+O) 

# 7.9.1.11 File.OpenRecent

Reopens a recently opened program file. 

# Prototype

int File.OpenRecent(int Index); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Index</td><td>Position of the file within the file menu&#x27;s recent programs list, starting at index 0.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → File → Recent Programs 

# 7.9.1.12 File.OpenProjectInEditor

Opens the project file within the source viewer. 

# Prototype

int File.OpenProjectInEditor(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → File → Edit Project File 

# 7.9.1.13 File.Reload

Reloads a document from disk. Note that unsaved document changes will be lost when this command is executed. 

# Prototype

int File.Reload(const char* sFilePathOrName); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>File path or name of a document currently open within the Source Viewer (see File Path Arguments on page 222).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Document Tab -> Reload from disk 

# 7.9.1.14 File.SaveAll

Saves all modified files. 

# Prototype

int File.SaveAll(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → File → Save all 

# 7.9.1.15 File.SaveProjectAs

Saves the project file under a new file path to disk. 

# Prototype

int File.SaveProjectAs(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>New project file path (see File Path Arguments on page 222).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → File → Save Project as (Ctrl+Shift+S) 

# 7.9.1.16 File.Save

Saves an open document to disk. 

# Prototype

int File.Save(const char* sFilePathOrName); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePathOr-Name</td><td>File path (or name) of a document which is opened within the Source Viewer. When empty, the file path of the active document is used (see File Path Arguments on page 222).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → File → Save (Ctrl+S) 

# 7.9.1.17 File.SaveAs

Saves an open document under a new file path to disk. 

# Prototype

int File.SaveAs(const char* sFilePathOrName, const char* sFilePathNew); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePathOr-Name</td><td>File path (or name) of a document which is opened within the Source Viewer. When empty, the file path of the active document is used (see File Path Arguments on page 222).</td></tr><tr><td>sFilePathNew</td><td>File path to save to.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → File → Save As… 

# 7.9.1.18 File.SaveCopyAs

Saves a copy of an open document to disk. 

# Prototype

int File.SaveCopyAs(const char* sFilePathOrName, const char* sFilePathOut); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePathOr-Name</td><td>File path (or name) of a document which is opened within the Source Viewer. When empty, the file path of the active document is used (see File Path Arguments on page 222).</td></tr><tr><td>sFilePathOut</td><td>File path to save to.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → File → Save Copy As… 

# 7.9.1.19 File.SelectInExplorer

Selects a source file or a directory within the file explorer of the operating system. 

# Prototype

int File.SelectInExplorer(const char* sLocation); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sLocation</td><td>File path (or name) of a source file or directory path (see File Path Arguments on page 222).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Source Viewer → File Tab → Select In Explorer (Ctrl+F2) 

# 7.9.2 Find Actions

# 7.9.2.1 Find.Text

Shows the Quick Find Widget to locate a text pattern within the active document (see Quick Find Widget on page 92). 

# Prototype

int Find.Text(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Find → Find (Ctrl+F) 

# 7.9.2.2 Find.TextInFiles

Opens the Find In Files Dialog (see Find In Files Dialog on page 71). 

# Prototype

int Find.TextInFiles(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Find → Find In Files (Ctrl+Shift+F) 

# 7.9.2.3 Find.TextInTrace

Opens the Find In Trace Dialog (see Find In Trace Dialog on page 73). 

# Prototype

int Find.TextInTrace(); 

# Return Value

-1: error 0: success 

# GUI Access

Main Menu → Find → Find In Trace (Ctrl+Shift+T) 

# 7.9.2.4 Find.Function

Shows the Quick Find Widget to locate a program function (see Quick Find Widget on page 92). 

# Prototype

int Find.Function(); 

# Return Value

-1: error 0: success 

# GUI Access

Main Menu → Find → Find Function (Ctrl+M) 

# 7.9.2.5 Find.GlobalData

Shows the Quick Find Widget to locate a global variable (see Quick Find Widget on page 92). 

# Prototype

int Find.GlobalData(); 

# Return Value

-1: error 0: success 

# GUI Access

Main Menu → Find → Find Global Data (Ctrl+J) 

# 7.9.2.6 Find.SourceFile

Shows the Quick Find Widget to open a source file (see Quick Find Widget on page 92). 

# Prototype

int Find.SourceFile(); 

# Return Value

-1: error 0: success 

# GUI Access

Main Menu → Find → Find Source File (Ctrl+K) 

# 7.9.3 Tools Actions

# 7.9.3.1 Tools.DebugSettings

Opens the Debug Settings Dialog (see Debug Settings Dialog on page 68). 

# Prototype

int Tools.DebugSettings(); 

# Return Value

-1: error 0: success 

# GUI Access

Main Menu → Tools → Debug Settings (Ctrl+Alt+D) 

# 7.9.3.2 Tools.TraceSettings

Opens the Trace Settings Dialog (see Trace Settings Dialog on page 84). 

# Prototype

int Tools.TraceSettings(); 

# Return Value

-1: error 0: success 

# GUI Access

Main Menu → Tools → Trace Settings (Ctrl+Alt+T) 

# 7.9.3.3 Tools.Preferences

Displays the User Preference Dialog (see User Preference Dialog on page 86). 

# Prototype

int Tools.Preferences(); 

# Return Value

-1: error 0: success 

# GUI Access

Main Menu → Tools → Preferences (Ctrl+Alt+P) 

# 7.9.3.4 Tools.SysVars

Displays the System Variable Editor (see System Variable Editor on page 83). 

# Prototype

int Tools.SysVars(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → System Variables (Ctrl+Alt+V) 

# 7.9.3.5 Tools.SemihostingSettings

Opens the Semihosting Settings Dialog (see Semihosting Settings Dialog on page 82). 

# Prototype

int Tools.SemihostingSettings(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → Semihosting Settings (Ctrl+Alt+H) 

# 7.9.4 Edit Actions

# 7.9.4.1 Edit.Preference

Edits a user preference. 

# Prototype

int Edit.Preference(int ID, int Value); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>ID</td><td>User preference identifier (see User Preference Identifiers on page 273).</td></tr><tr><td>Value</td><td>User preference value. Certain user preferences are specified in a predefined format (see Value Descriptors on page 264).</td></tr></table>

# Additional Information

User preferences can be alternatively edited using the User Preference Dialog (see User Preference Dialog on page 86). 

# Return Value

-1: error 

0: success 

# GUI Access

None. 

# 7.9.4.2 Edit.SysVar

Edits a system variable (see System Variable Identifiers on page 277). 

# Prototype

int Edit.SysVar(int ID, int Value); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>ID</td><td>System variable identifier (see System Variable Identifiers on page 277).</td></tr><tr><td>Value</td><td>System variable value. Certain system variable values are specified in a predefined format (see Value Descriptors on page 264).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → System Variables (Ctrl+Alt+V) 

# 7.9.4.3 Edit.Find

Searches a text pattern in the active document (see Source Viewer on page 156). Once executed, hotkey F3 can be used to locate the next occurrence. 

# Prototype

int Edit.Find(const char* sFindWhat); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Find → Find (Ctrl+F) 

# 7.9.4.4 Edit.Color

Edits an application color (see Color Identifiers on page 272). 

# Prototype

int Edit.Color(int ID, int Value); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>ID</td><td>Color identifier (see Color Identifiers on page 272).</td></tr><tr><td>Value</td><td>Color descriptor (see Color Descriptor on page 264).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Edit → Preferences → Appearance 

# 7.9.4.5 Edit.Font

Edits an application font (see Font Identifiers on page 272). 

# Prototype

int Edit.Font(int ID, const char* sFont); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>ID</td><td>Font identifier (see Font Identifiers on page 272).</td></tr><tr><td>sFont</td><td>Font descriptor (see Font Descriptor on page 264).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Edit → Preferences → Appearance 

# 7.9.4.6 Edit.DisplayFormat

Edits an object’s value display format. 

# Prototype

int Edit.DisplayFormat(const char* sObject, int Format); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sObject</td><td>Name of a debug information window, program variable or register. Registers can be specified using the plain name (such as “MODER”) or register window path name (such as “Peripherals.GPIO.GPIOA.MOD-ER”).</td></tr><tr><td>Format</td><td>Value Display Formats (see Value Display Formats on page 266).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Window → Context Menu → Display As 

# 7.9.4.7 Edit.RefreshRate

Sets the refresh rate of a debug window or watched expression (see Live Watches on page 197). 

# Prototype

int Edit.RefreshRate (const char* sDest, int Frequency); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sDest</td><td>Debug window name (e.g. “Registers 1”) or C-Language expression (see Working With Expressions on page 205).</td></tr><tr><td>Frequency</td><td>Update frequency in Hz (see Frequency Descriptor on page 264).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Watched Data Window → Context Menu → Refresh Rate 

# 7.9.4.8 Edit.MemZone

Assigns a memory zone to a watched expression (see Live Watches on page 197). Whenever an update of the expression’s value is requested, the specified memory zone is accessed. 

# Prototype

int Edit.MemZone (const char* sExpression, const char* sMemZone); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sExpression</td><td>C-Language expression (see Working With Expressions on page 205).</td></tr><tr><td>sMemZone</td><td>Memory zone name</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Watched Data Window → Context Menu → Memory Zone 

# 7.9.5 Export Actions

# 7.9.5.1 Export.CodeProfile

Exports the current code profile dataset. 

# Prototype

int Export.CodeProfile (const char* sFilePath, int Options, const char* sItemsToExport); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Destination text file (see File Path Arguments on page 222). An empty string prompts the export to be performed to a temporary file. The temporary file is opened within the Source Viewer and can be saved to disk later on.</td></tr><tr><td>Options</td><td>bitwise-OR combination of export option flags (see Code Profile Export Options on page 270). Use value 0 to specify default options.</td></tr><tr><td>sItemsToExport</td><td>A comma-separated list containing the names of the functions to export. The list may also contain source file (module) names, in which case all functions contained within the module are selected for export. An empty list (the default) selects all program functions for export.</td></tr></table>

# Additional Information

Command Window.WaitForUpdateComplete can be employed to ensure that the Code Profile Window has processed all available sampling data before the export is performed. 

# Return Value

-1: error 

0: success 

# GUI Access

Code Profile Window → Context Menu → Export… 

# 7.9.5.2 Export.Disassembly

Exports program disassembly (see Disassembly Export Dialog on page 69). 

# Prototype

int Export.Disassembly(const char* sFilePath, const char* sFuncOrArange, U32 Flags); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Output file path (see File Path Arguments on page 222). An empty string prompts the export to be performed to a temporary file. The temporary file is opened within the Source Viewer and can be saved to disk later on.</td></tr><tr><td>sFuncOrArange</td><td>A function name or an address range string of the format “-”. When set, only the specified function or address range is exported. An empty string selects the whole program. This option requires the output format to be “CSV”.</td></tr><tr><td>Flags</td><td>Bitwise-OR combination of export options (see Disassembly Export Options on page 270). This argument defaults to 0.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Disassembly Window → Context Menu → Export… 

# 7.9.5.3 Export.DataGraphs

Exports all data graphs to a CSV file (see Data Sampling Window on page 114). 

# Prototype

int Export.DataGraphs(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Output file path (see File Path Arguments on page 222). An empty string prompts the export to be performed to a temporary file. The temporary file is opened within the Source Viewer and can be saved to disk later on.</td></tr></table>

# Additional Information

Command Window.WaitForUpdateComplete can be employed to ensure that the Data Sampling Window has processed all available sampling data before the export is performed. 

# Return Value

-1: error 

0: success 

# GUI Access

Data Sampling Window → Context Menu → Export… 

# 7.9.5.4 Export.PowerGraphs

Exports power sampling data to a CSV file (see Power Sampling Window on page 145). 

# Prototype

int Export.PowerGraphs(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Output file path (see File Path Arguments on page 222). An empty string prompts the export to be performed to a temporary file. The temporary file is opened within the Source Viewer and can be saved to disk later on.</td></tr></table>

# Additional Information

Command Window.WaitForUpdateComplete can be employed to ensure that the Power Sampling Window has processed all available sampling data before the export is performed. 

# Return Value

-1: error 

0: success 

# GUI Access

Power Sampling Window → Context Menu → Export… 

# 7.9.5.5 Export.Trace

Exports the contents of the Instruction Trace Window to a CSV file. 

# Prototype

int Export.Trace(const char* sFilePath, U64 InstCnt); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Output file path (see File Path Arguments on page 222). An empty string prompts the export to be performed to a temporary file. The temporary file is opened within the Source Viewer and can be saved to disk later on.</td></tr><tr><td>MaxInstCnt</td><td>Maximum number of instructions to export. When not specified (0), this value defaults to the number of instructions currently loaded by the Instruction Trace Window. This value is limited by system variable VAR_TRACE_MAX_INST_CNT.</td></tr></table>

# Additional Information

Command Window.WaitForUpdateComplete can be employed to ensure that the Instruction Trace Window has loaded and processed all available instructions before the export is performed. 

# Return Value

-1: error 

0: success 

# GUI Access

Instruction Trace Window → Context Menu → Export… 

# 7.9.6 Window Actions

# 7.9.6.1 Window.Show

Shows a window (see Window Layout on page 139). 

# Prototype

int Window.Show(const char* sWindow); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sWindow</td><td>Name of the window (e.g. &quot;Source Files&quot;). See View Menu on page 46.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → View → Window Name (Shift+Alt+Letter) 

# 7.9.6.2 Window.Close

Closes a window (see Window Layout on page 139). 

# Prototype

int Window.Close(const char* sWindow); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sWindow</td><td>Name of the window (e.g. &quot;Source Files&quot;). See View Menu on page 46.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Window → Close Window (Alt+X) 

# 7.9.6.3 Window.CloseAll

Closes all windows (see Window Layout on page 139). 

# Prototype

int Window.CloseAll(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Window → Close All Window (Alt+Shift+X) 

# 7.9.6.4 Window.SetDisplayFormat

Set’s a window’s value display format (see Display Format on page 58). 

# Prototype

int Window.SetDisplayFormat(const char* sWindow, int Format); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sWindow</td><td>Name of the window (e.g. &quot;Source Files&quot;). See View Menu on page 46.</td></tr><tr><td>Format</td><td>Value display format (see Value Display Formats on page 266).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Window → Context Menu → Display All As (Alt+Number) 

# 7.9.6.5 Window.ShowFullScreen

Activates or deactivates main window full screen mode. 

# Prototype

int Window.ShowFullScreen(int On); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → View → Enter/Exit Full Screen (Alt+Shift+Return) 

# 7.9.6.6 Window.Add

Adds a symbol to a debug window (see Debug Information Windows on page 95). 

# Prototype

int Window.Add(const char* sWindow, const char* sSymbol); 

# Return Value

-1: error 

0: success 

# GUI Access

Window → Context Menu → Add (Alt+Plus) 

# 7.9.6.7 Window.Insert

Inserts a symbol into a table window (see Debug Information Windows on page 95). 

# Prototype

int Window.Insert(const char* sWindow, const char* sSymbol, int TableRow); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sWindow</td><td>Window name, as displayed within the window title.</td></tr><tr><td>sSymbol</td><td>Function name, variable or expression.</td></tr><tr><td>TableRow</td><td>insertion position.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.6.8 Window.Insert

Inserts a symbol into a debug window (see Debug Information Windows on page 95). 

# Prototype

int Window.Insert (const char* sWindow, const char* sSymbol, int Row); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sWindow</td><td>Name of the window (e.g. "Source Files"). See View Menu on page 46.</td></tr><tr><td>sSymbol</td><td>Name of the symbol to insert.</td></tr><tr><td>Row</td><td>Insert symbol at this position. When empty, append the symbol.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.6.9 Window.Remove

Removes a symbol from a debug window (see Debug Information Windows on page 95). 

# Prototype

int Window.Remove(const char* sWindow, const char* sSymbol); 

# Return Value

-1: error 

0: success 

# GUI Access

Window → Context Menu → Remove (Del) 

# 7.9.6.10 Window.Clear

Clears a window. 

# Prototype

int Edit.TerminalSettings(); 

# Return Value

-1: error 

0: success 

# GUI Access

Window → Context Menu → Clear (Alt+Del) 

# 7.9.6.11 Window.ExpandAll

Expands all expandable window items. 

# Prototype

int Window.ExpandAll(); 

# Return Value

-1: error 

0: success 

# GUI Access

Window → Context Menu → Expand All (Alt+Plus) 

# 7.9.6.12 Window.Export

Exports the contents of a debug window to file. 

# Prototype

int Window.Export(const char* sWindow, const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sWindow</td><td>Window name, as displayed within the window title.</td></tr><tr><td>sFilePath</td><td>Output file path (see File Path Arguments on page 222).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Window → Context Menu → Export 

# 7.9.6.13 Window.CollapseAll

Collapses all collapsible window items. 

# Prototype

int Window.CollapseAll(); 

# Return Value

-1: error 

0: success 

# GUI Access

Window → Context Menu → Collapse All (Alt+Minus) 

# 7.9.6.14 Window.WaitForUpdateComplete

Waits until all debug information windows have finished updating following a change of the program execution point. 

# Prototype

int Window.WaitForUpdateComplete(U32 MaxTimeMillis); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>MaxTimeMillis</td><td>Maximum time to wait in milliseconds.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.7 Toolbar Actions

# 7.9.7.1 Toolbar.Show

Displays a toolbar (see Showing and Hiding Toolbars on page 50). 

# Prototype

int Toolbar.Show(const char* sToolbar); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → View → Toolbars → Toolbar Name 

# 7.9.7.2 Toolbar.Close

Hides a toolbar (see Showing and Hiding Toolbars on page 50). 

# Prototype

int Toolbar.Show(const char* sToolbar); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → View → Toolbars → Toolbar Name 

# 7.9.7.3 Toolbar.AddCustomButton

Adds a button to the Custom Toolbar. The parameters specify the text to be displayed on the button and the function call that is to be executed each time the button is pressed. 

Upon creation of the button it is not checked, whether the respective function call works or not. This becomes visible only after the button is pressed. 

Each invocation of this function creates a new button. If a button with the same text already exists, the result will be two buttons with the same text. It is not possible to alter the command or text of a button after it was created. 

# Prototype

int Toolbar.AddCustomButton(const char* sButtonName, const char* sCommand); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.7.4 Toolbar.RemoveCustomButton

Removes a button from the Custom Toolbar. The parameter specifies the button to be removed, numbering starts at 1. 

# Prototype

int Toolbar.RemoveCustomButton(int Number); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.7.5 Toolbar.EnableCustomButton

Enables a button in the Custom Toolbar. The parameter specifies the button to be enabled, numbering starts at 1. 

Upon creation a button is always enabled. It may be disabled using the command Toolbar.DisableCustomButton. 

# Prototype

int Toolbar.EnableCustomButton(int Number); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.7.6 Toolbar.DisableCustomButton

Disables a button in the Custom Toolbar. The parameter specifies the button to be disabled, numbering starts at 1. 

Upon creation a button is always enabled. It may be disabled using this command. Once it is disabled, it may be re-enabled using Toolbar.EnableCustomButton. 

# Prototype

int Toolbar.DisableCustomButton(int Number); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.7.7 Toolbar.PressButton

Performs the same action as if clicking onto a button in a toolbar with the mouse. The parameters specify the name of the toolbar and the number of the button to be pressed, numbering starts at 1. 

Pressing a disabled button does not have any effect. 

# Prototype

int Toolbar.PressButton(const char* sToolbar, int Number); 

# Return Value

-1: error 

0: success 

# GUI Access

Click on the respective button 

# 7.9.8 Utility Actions

# 7.9.8.1 Util.Error

Shows an error message box and optionally stops the debug session. 

# Prototype

int Util.Error(const char* sError, int StopDebug); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sError</td><td>Error message</td></tr><tr><td>StopDebug</td><td>1: Ask the user if the debug session is to be stopped. 2: Stop the debug session. Otherwise, simply show the error message. Optional.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.8.2 Util.Log

Prints a message to the Console Window (see Console Window on page 111). 

# Prototype

int Util.Log(const char* sMessage); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# Note

This command supports escaped quotes. 

# 7.9.8.3 Util.LogHex

Appends an integer value to a text message and prints the result to the Console Window (see Console Window on page 111). 

# Prototype

int Util.LogHex(const char* sMessage, unsigned int IntValue); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# Note

This command supports escaped quotes. 

# 7.9.8.4 Util.Sleep

Pauses the current operation for a given amount of time. 

# Prototype

int Util.Sleep(int milliseconds); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.9 Script Actions

# 7.9.9.1 Script.Exec

Executes a project file script function. The command currently only supports script functions with void parameter or with up to seven arguments of integer type. 

# Prototype

int Script.Exec(const char* sFuncName, __int64 Para1, __int64 Para2,..); 

# Return Value

Return value of the executed function (-1 if execution failed). 

# GUI Access

None 

# 7.9.9.2 Script.DefineConst

Defines a constant integer value to be used within the project file script. 

# Prototype

int Script.DefineConst(const char* sName, const char* sExpression); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sName</td><td>Name of the constant.</td></tr><tr><td>sExpression</td><td>Symbol expression that evaluates to a numeric value of size ≤ 8 bytes (see Working With Expressions on page 205). The symbol expression cannot contain local variables.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.10 Show Actions

# 7.9.10.1 Show.Memory

Displays a memory location within the Memory Window (see Memory Window on page 135). 

# Prototype

int Show.Memory(U64 Address); 

# Return Value

-1: error 

0: success 

# GUI Access

Memory Window → Context Menu → Go To (Ctrl+G) 

# 7.9.10.2 Show.MemoryMap

Displays a symbol within the Memory Usage Window (see Memory Usage Window on page 139). 

# Prototype

int Show.MemoryMap(const char* sSymbol); 

# Return Value

-1: error 

0: success 

# GUI Access

Source Viewer → Context Menu → Show in Memory Map (Ctrl+B) 

# 7.9.10.3 Show.Source

Displays the source code location of a variable, function or machine instruction within the Source Viewer (see Source Viewer on page 156). 

# Prototype

int Show.Source(const char* sLocation); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sLocation</td><td>Variable name: displays the source code declaration of a variable. Function name: displays the source code implementation of a function. Memory address: displays the source line affiliated with an instruction. Source location: displays a particular source location (see Source Code Location Descriptor on page 264).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Symbol Windows → Context Menu → Show Source (Ctrl+U) 

# 7.9.10.4 Show.ValueSource

Displays the symbol pointed to within the Source Viewer. 

# Prototype

int Show.ValueSource(const char* sExpression); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sExpression</td><td>Variable name: name of a function or data pointer.Memory address: memory location of a function or data pointer.Register name: register location of a function or data pointer.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Window → Context Menu → Show Value in Source 

# 7.9.10.5 Show.ValueDisassembly

Displays the symbol pointed to within the Disassembly Window. 

# Prototype

int Show.ValueDisassembly(const char* sExpression); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sExpression</td><td>Variable name: name of a function or data pointer.Memory address: memory location of a function or data pointer.Register name: register location of a function or data pointer.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Window → Context Menu → Show Value in Disassembly 

# 7.9.10.6 Show.ValueData

Displays the symbol pointed to within the Memory Window. 

# Prototype

int Show.ValueData(const char* sExpression); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sExpression</td><td>Variable name: name of a function or data pointer.Memory address: memory location of a function or data pointer.Register name: register location of a function or data pointer.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Window → Context Menu → Show Value in Data 

# 7.9.10.7 Show.Data

Displays the data location of a global or local program variable within the Registers Window (see Registers Window on page 147) or the Memory Window (see Memory Window on page 135). 

# Prototype

int Show.Data(const char* sVariable); 

# Return Value

-1: error 

0: success 

# GUI Access

Symbol Windows → Context Menu → Show Data (Ctrl+T) 

# 7.9.10.8 Show.Disassembly

Displays the assembly code of a function or source code statement within the Disassembly Window (see Disassembly Window on page 117). 

# Prototype

int Show.Disassembly(const char* sLocation); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sLocation</td><td>Function name: displays the disassembly of a function. Memory address: displays the disassembly at a memory location. Source location: displays the disassembly of a source statement (see Source Code Location Descriptor on page 264).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Symbol Windows → Context Menu → Show Disassembly (Ctrl+D) 

# 7.9.10.9 Show.Definition

Displays the source code definition location of a symbol within the Source Viewer (see Source Viewer on page 156). 

# Prototype

int Show.Definition(const char* sSymbol); 

# Return Value

-1: error 

0: success 

# GUI Access

Source Viewer → Context Menu → Show Definition (F12) 

# 7.9.10.10 Show.Declaration

Displays the source code declaration location of a symbol within the Source Viewer (see Source Viewer on page 156). 

# Prototype

int Show.Declaration(const char* sSymbol); 

# Return Value

-1: error 

0: success 

# GUI Access

Source Viewer → Context Menu → Show Declaration (Shift+F12) 

# 7.9.10.11 Show.CallGraph

Displays the call graph of a function. 

# Prototype

int Show.CallGraph (const char* sFuncName); 

# Return Value

-1: error 

0: success 

# GUI Access

→ Source Viewer → Context Menu → Show Call Graph (Ctrl+H) 

# 7.9.10.12 Show.InstTrace

Displays a position in the history (stack) of executed machine instructions. 

# Prototype

int Show.InstTrace (int StackPos); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>StackPos</td><td>Position 1 = most recently executed machine instruction.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Instruction Trace Window → Context Menu → Go To 

# 7.9.10.13 Show.Line

Displays a text line in the active document. 

# Prototype

int Show.Line(unsigned int Line); 

# Return Value

-1: error 

0: success 

# GUI Access

Source Viewer → Context Menu → Go To Line (Ctrl+L) 

# 7.9.10.14 Show.PC

Displays the program’s execution point within the Disassembly Window (see Disassembly Window on page 117). 

# Prototype

int Show.PC(); 

# Return Value

-1: error 0: success 

# GUI Access

Disassembly Window → Context Menu → Go To PC (Ctrl+P) 

# 7.9.10.15 Show.PCLine

Displays the program’s execution point within the Source Viewer (see Source Viewer on page 156). 

# Prototype

int Show.PCLine(); 

# Return Value

-1: error 0: success 

# GUI Access

Source Viewer → Context Menu → Go To PC (Ctrl+P) 

# 7.9.10.16 Show.NextResult

Displays the next search result. 

# Prototype

int Show.NextResult(); 

# Return Value

-1: error 0: success 

# GUI Access

None 

# 7.9.10.17 Show.PrevResult

Displays the previous search result. 

# Prototype

int Show.PrevResult(); 

# Return Value

-1: error 

0: success 

# GUI Access

None. 

# 7.9.11 Snapshot Actions

# 7.9.11.1 Snapshot.SaveReg

Saves a register or register group to a snapshot (see Register Groups on page 148). 

# Prototype

int Snapshot.SaveReg(const char* sReg); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sReg</td><td>Plain register (group) name (such as “MODER”) or register window path name (such as “Peripherals.GPIO.GPIOA.MODER”). The latter variant is obligatory when the input is a vendor-specific peripheral register (group).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.11.2 Snapshot.SaveU32

Saves a 32 bit integer value to a snapshot. 

# Prototype

int Snapshot.SaveU32(U64 Addr, U32 Value); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Addr</td><td>Address of the integer value to store. The integer is written to this target memory location when the snapshot is loaded.</td></tr><tr><td>Value</td><td>32-bit integer value. The value is converted to target endianess before download.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.11.3 Snapshot.ReadReg

Reads a register value from a snapshot (see Register Groups on page 148). 

# Prototype

int Snapshot.ReadReg(const char* sReg); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sReg</td><td>Plain register name (such as “MODER”) or register window path name (such as “Peripherals.GPIO.GPIOA.MODER”). The latter variant is obligatory when the input is a vendor-specific peripheral register. When a register group was stored to the snapshot, each group register can be accessed individually.</td></tr></table>

# Return Value

-1 when register (or containing group) is not stored in snapshot, otherwise register value. 

# GUI Access

None 

# 7.9.11.4 Snapshot.ReadU32

Reads a 32 bit value from a snapshot. 

# Prototype

int Snapshot.ReadU32(U64 Addr); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Addr</td><td>Target memory address.</td></tr></table>

# Return Value

-1 when the snapshot does not contain integer data for the given address, otherwise data. 

# GUI Access

None 

# 7.9.11.5 Snapshot.LoadReg

Reads a register (group) from a snapshot and writes it to target (see Register Groups on page 148). 

# Prototype

int Snapshot.LoadReg(const char* sReg); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sReg</td><td>Plain register (group) name (such as “MODER”) or register window path name (such as “Peripherals.GPIO.GPIOA.MODER”). The latter variant is obligatory when the input is a vendor-specific peripheral register (group). When a register group was stored to the snapshot, each group register can be accessed individually. When a register group is loaded to the target, registers are written piece-wise.</td></tr></table>

# Return Value

-1: error, i.e. register (or containing group) not stored in snapshot 0: success 

# GUI Access

None 

# 7.9.11.6 Snapshot.LoadU32

Reads a 32 bit value from a snapshot and writes it to target. 

# Prototype

int Snapshot.LoadU32(U64 Addr); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Addr</td><td>Target memory address.</td></tr></table>

# Return Value

-1: error, i.e. snapshot does not contain integer data at the given address or value could not be downloaded. 

0: success 

# GUI Access

None 

# 7.9.12 Debug Actions

# 7.9.12.1 Debug.Start

Starts the debug session (see Starting the Debug Session on page 184). The startup routine can be reprogrammed (see TargetConnect on page 229). 

# Prototype

int Debug.Start(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Debug → Start Debugging (F5) 

# 7.9.12.2 Debug.Stop

Closes the debug session (see Closing the Debug Session on page 223). 

# Prototype

int Debug.Stop(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Debug → Stop Debugging (Shift+F5) 

# 7.9.12.3 Debug.Disconnect

Disconnects the debugger from the target. 

# Prototype

int Debug.Disconnect(); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.12.4 Debug.Connect

Establishes a connection to the target and starts the debug session in the default way. A reprogramming of the startup procedure via script function “Target-Connect” is ignored. 

# Prototype

int Debug.Connect(); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.12.5 Debug.SetConnectMode

Sets the connection mode (see Connection Mode on page 184). 

# Prototype

int Debug.SetConnectMode(int Mode); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Mode</td><td>Connection mode (see Connection Modes on page 267).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.12.6 Debug.Continue

Resumes program execution (see Resume on page 191). 

# Prototype

int Debug.Continue(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Debug → Continue (F5) 

# 7.9.12.7 Debug.Halt

Halts program execution (see Halt on page 191). 

# Prototype

int Debug.Halt(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Debug → Halt (Ctrl+F5) 

# 7.9.12.8 Debug.Reset

Resets the target and the debuggee (see Reset on page 190). The reset operation can be customized via the scripting interface (see TargetReset). 

# Prototype

int Debug.Reset(); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Mode</td><td>Reset mode (see Reset Modes on page 267).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Debug → Reset (F4) 

# 7.9.12.9 Debug.SetResetMode

Sets the reset mode. The reset mode determines how the program is reset (see Reset Mode on page 190). 

# Prototype

int Debug.SetResetMode(int Mode); 

# Return Value

-1: error 0: success 

# GUI Access

None 

# 7.9.12.10 Debug.StepInto

Steps into the current subroutine (see Step on page 190). 

# Prototype

int Debug.StepInto(); 

# Return Value

-1: error 0: success 

# GUI Access

Main Menu → Debug → Step Into (F11) 

# 7.9.12.11 Debug.StepOver

Steps over the current subroutine (see Step on page 190). 

# Prototype

int Debug.StepOver(); 

# Return Value

-1: error 0: success 

# GUI Access

Main Menu → Debug → Step Over (F12) 

# 7.9.12.12 Debug.StepOut

Steps out of the current subroutine. (see Step on page 190). 

# Prototype

int Debug.StepOut(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Debug → StepOut (Shift+F11) 

# 7.9.12.13 Debug.SetNextPC

Sets the execution point to a particular machine instruction (see Execution Point on page 195). 

# Prototype

int Debug.SetNextPC(U64 Address); 

# Return Value

-1: error 

0: success 

# GUI Access

Disassembly Window → Context Menu → Set Next PC (Shift+F10) 

# 7.9.12.14 Debug.SetNextStatement

Sets the execution point to a particular source code line (see Execution Point on page 195). 

# Prototype

int Debug.SetNextStatement(const char* sStatement); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sStatement</td><td>Function name: displays the first source line of a function.Source location: displays a particular source location (see Source Code Location Descriptor on page 264).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Source Viewer → Context Menu → Set Next Statement (Shift+F10) 

# 7.9.12.15 Debug.RunTo

Advances the program execution point to a particular source code line, function or instruction address (see Execution Point on page 195). 

# Prototype

int Debug.RunTo(const char* sLocation); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sStatement</td><td>Function name: advances program execution to the first source line of a function.Memory address: advances program execution to a particular instruction address.Source location: advances program execution to a particular source code line (see Source Code Location Descriptor on page 264).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Code Window → Context Menu → Run To Cursor (Ctrl+F10) 

# 7.9.12.16 Debug.Download

Downloads the debuggee to the target (see Program Files on page 183). The download operation can be reprogrammed (see TargetDownload). 

# Prototype

int Debug.Download(); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.12.17 Debug.ReadIntoInstCache

Reads a machine code block into Ozone’s instruction cache (see Setting Up The Instruction Cache on page 209). The preferred way to employ this command is to call it from project script function OnStartupComplete. 

# Prototype

int Debug.ReadIntoInstCache(U64 Address, U32 Size); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Address</td><td>Start address of the target memory block to be read into the instruction cache.</td></tr><tr><td>Size</td><td>Byte size of the target memory block to be read into the instruction cache.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.12.18 Debug.IsHalted

Queries the program state. 

# Prototype

int Debug.IsHalted(); 

# Return Value

0: Program is running 

1: Program is halted 

# GUI Access

None 

# 7.9.12.19 Debug.LoadSnapshot

Loads a debug snapshot (see Snapshot Dialog on page 79). 

# Prototype

int Debug.LoadSnapshot(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Snapshot file path (*.jsnap, see File Path Arguments on page 222).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Debug → Load Snapshot 

# 7.9.12.20 Debug.SaveSnapshot

Saves a debug snapshot (see Snapshot Dialog on page 79). 

# Prototype

int Debug.SaveSnapshot(const char* sFilePath, unsigned int Flags); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Snapshot file path (*.jsnap, see File Path Arguments on page 222).</td></tr><tr><td>Flags</td><td>Bitwise-OR combination of individual debug snapshot settings (see Snapshot Save Flags on page 270. This argument defaults to 0.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Debug → Save Snapshot 

# 7.9.13 Help Actions

# 7.9.13.1 Help.About

Shows the About Dialog. 

# Prototype

int Help.About(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Help → About 

# 7.9.13.2 Help.UserGuide

Opens the user guide within the default PDF viewer. 

# Prototype

int Help.UserGuide(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Help → User Guide (F1) 

# 7.9.13.3 Help.ReleaseNotes

Opens the release notes within the web browser. 

# Prototype

int Help.ReleaseNotes(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Help → Release Notes 

# 7.9.13.4 Help.LicenseManager

Opens the license manager. 

# Prototype

int Help.LicenseManager(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Help → License Manager 

# 7.9.13.5 Help.Commands

Prints the command help to the Console Window (see Command Help on page 112) 

# Prototype

int Help.Commands(); 

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Help → Commands (Shift+F1) 

# 7.9.14 Process Actions

# 7.9.14.1 Process.Exec

Spawns a process and executes an external application. 

The exit code of the application is conveyed in the return value of this command. 

Text output of the application to stdout and stderr is captured and displayed in the console window in dedicated colors. The colors can be changed, see Message Colors. 

A timeout in milliseconds is specified. If the application does not terminate before the timeout is reached, the application will be killed. In that case the command will return the value -1. 

Setting the timeout to 0 will launch the application in a fire-and-forget way; in that case the command will return 0 and output on stdout and stderr will neither be captured nor be displayed in the console window. 

Only a single external application can be executed at the same time. The next application cannot be started before the previous application has terminated. This limit does not apply to applications started in the fire-and-forget way. 

Quotes in the command line and/or argument list need to be escaped by a preceeding backslash (i.e. ’\“’). 

# Prototype

int Process.Exec(const char* sCmd, const char* sArgs, int Timeout); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sCmd</td><td>The command line for launching the process to be spawned.</td></tr><tr><td>sArgs</td><td>The argument list to be passed to the process, formatted in a single string.</td></tr><tr><td>Timeout</td><td>The timeout in milliseconds.</td></tr></table>

# Return Value

-1: error: Timeout occurred or process could not be spawned. 

otherwise: the exit code of the Process 

# Note

An application returning the exit code -1 cannot be distinguished from an application that could not be started or that was killed due to the timeout since in all those cases the command returns the value -1. 

# Note

This command supports escaped quotes. 

# 7.9.15 Project Actions

# 7.9.15.1 Project.SetDevice

Specifies the target device (see Debug Settings Dialog on page 68). 

# Prototype

int Project.SetDevice(const char* sDeviceName); 

# Return Value

-1: error 0: success 

# GUI Access

Main Menu → Tools → Debug Settings (Ctrl+Alt+D) 

# 7.9.15.2 Project.SetFlashLoader

Specifies the flash loader configuration, i.e. the flash loader(s) to be used for one or multiple flash bank(s). 

The configuration string consists of a list of tupels, each tupel specifying the base address of a flash bank and the name of the flash loader to be used for that flash bank, both separated by an equal sign character (“=”). Multiple tupels are separated by a semicolon (“;”). Specifying one tupel is mandatory, specifying more than one tupel is optional. 

```txt
"<BankAddress> = <LoaderName>[ ; <BankAddress2> = <LoaderName2>] ..[ ; <BankAddress_n> = <LoaderName_n>] " 
```

For flash banks which are not listed in the configuration string, J-Link will use the respective bank’s default flash loader. 

This function shall be invoked only from within OnProjectLoad() in the Ozone project script. 

# Prototype

int Project.SetFlashLoader(const char* sConfig); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sConfig</td><td>The flash loader configuration string</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.3 Project.SetHostIF

Specifies the host interface (see Host Interfaces on page 266). 

# Prototype

int Project.SetHostIF(const char* sHostIF, const char* sHostID); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sHostIF</td><td>Host interface (see Host Interfaces on page 266).</td></tr><tr><td>sHostID</td><td>Host identifier (USB serial number or IP address).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → Debug Settings (Ctrl+Alt+D) 

# 7.9.15.4 Project.SetTargetIF

Specifies the target interface (see Target Interfaces on page 266). 

# Prototype

int Project.SetTargetIF(const char* sTargetIF); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sTargetIF</td><td>Target interface (see Target Interfaces on page 266).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → Debug Settings (Ctrl+Alt+D) 

# 7.9.15.5 Project.SetTIFSpeed

Specifies the target interface speed (see Debug Settings Dialog on page 68). 

# Prototype

int Project.SetTIFSpeed(const char* sFrequency); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFrequency</td><td>Frequency Descriptor (see Frequency Descriptor on page 264).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → Debug Settings (Ctrl+Alt+D) 

# 7.9.15.6 Project.SetJTAGConfig

Configures the JTAG target interface scan chain parameters. 

# Prototype

int Project.SetJTAGConfig(int DRPre, int IRPre); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>DRPre</td><td>Position of the target in the JTAG scan chain. 0 is closest to TDO.</td></tr><tr><td>IRPre</td><td>Sums of IR-Lens of devices closer to TDO. IRLen of ARM devices is 4.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → Debug Settings (Ctrl+Alt+D) 

# 7.9.15.7 Project.SetBPType

Sets the permitted breakpoint implementation type, i.e. restricts breakpoints to be implemented in the way specified by the command argument. 

# Prototype

int Project.SetBPType(int Type); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Type</td><td>Breakpoint Implementation Types (see Breakpoint Implementation Types on page 267).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → System Variables (Ctrl+Alt+V) 

# 7.9.15.8 Project.SetCorePlugin

Sets the file path of the plugin that provides target support (see Target Support Plugins on page 28. Applying this setting causes the debugger’s automatic plugin selection to be overridden. 

# Prototype

int Project.SetCorePlugin(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Plugin file path or name. Valid plugin file extensions are .dll on Windows, .so on linux and .dylib on macOS. The file path may be specified case-insensitively on all platforms. For further details, see File Path Arguments on page 222.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.9 Project.SetDisassemblyPlugin

Sets the file path of the plugin that provides disassembly support for custom instructions (see Disassembly Plugin on page 232. 

# Prototype

int Project.SetDisassemblyPlugin(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>File path to a JavaScript plugin file. The file path may be specified case-insensitively on all platforms. For further details, see File Path Arguments on page 222.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.10 Project.SetOSPlugin

Specifies the file path or name of the plugin that adds RTOS awareness to the debugger. 

# Prototype

int Project.SetOSPlugin(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Plugin file path or name. The valid plugin file extension is .js on all platforms. The file path may be specified case-insensitively on all platforms. The file extension may be omitted. For further details, see File Path Arguments on page 222.</td></tr></table>

The provided plugins may be found in the section Available RTOS Plugins on page 153. 

# 7.9.15.11 Project.SetSmartViewPlugin

Specifies the file path or name of a SmartView plugin to the debugger. 

# Prototype

int Project.SetSmartViewPlugin(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Plugin file path or name.</td></tr></table>

# Additional Description

Multiple SmartView scripts may be loaded at the same time. In that case Project.SetSmartViewPlugin needs be invoked once for each script. 

A programming guide for SmartView plugins is provided by section SmartView Awareness Plugin on page 

# 7.9.15.12 Project.SetRTT

Enables or disables the Real-Time Transfer interface (see Real-Time Transfer on page 200). 

# Prototype

int Project.SetRTT(int OnOff); 

# Return Value

-1: error 

0: success 

# GUI Access

Terminal Window → Context Menu → Capture RTT 

# 7.9.15.13 Project.AddRTTSearchRange

Specifies a memory range to be considered during RTT initialization, specifically RTT control block discovery (see Real-Time Transfer on page 200). 

The RTT control block is a data structure located at the address of global program variable _SEGGER_RTT. When the program file provides a debug symbol for variable _SEGGER_RTT, no discovery is neccessary. RTT discovery refers to the process of searching target RAM for a byte pattern specific to the control block in order to locate it. To speed up this process, command Project.AddRTTSearchRange is provided. 

For further details, refer to the J-Link User Guide . 

# Prototype

int Project.AddRTTSearchRange(U32 StartAddr, U32 Size); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>StartAddr – Size</td><td>Address range to be considered in the RTT buffer localization routine.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.14 Project.SetTraceSource

Selects the trace source to be used. 

# Prototype

int Project.SetTraceSource(const char* sTraceSrc); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sTraceSrc</td><td>Display name of the trace source to be used (see Trace Sources on page 269).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → Trace Settings (Ctrl+Alt+T) 

# 7.9.15.15 Project.ConfigSemihosting

Configures the Semihosting interface (see Semihosting on page 201). 

# Note

Ozone automatically enables semihosting on the first CPU halt after debug session start. When not required, semihosting can be explicitly disabled by setting ModeBP, ModeBKPT and ModeSVC to No. 

# Prototype

int Project.ConfigSemihosting(const char* sConfig); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sConfig</td><td>Settings string of the format setting1=value1;setting2=value2,...The available settings are listed below. The default value of each setting is highlighted.</td></tr></table>

# AllowOpenRead

Sets the permission for semihosting operation SysOpen when file flag READ is set. 

<table><tr><td>Value</td><td>Description</td></tr><tr><td>0 (Ask)</td><td>A popup dialog is shown which asks the user if the operation should be performed.</td></tr><tr><td>1 (Yes)</td><td>The operation is always allowed</td></tr><tr><td>2 (No)</td><td>The operation is never allowed</td></tr></table>

# AllowOpenWrite

Sets the permission for semihosting operation SysOpen when file flag WRITE is set. 

<table><tr><td>Value</td><td>Description</td></tr><tr><td>0 (Ask)</td><td>A popup dialog is shown which asks the user if the operation should be performed.</td></tr><tr><td>1 (Yes)</td><td>The operation is always allowed</td></tr><tr><td>2 (No)</td><td>The operation is never allowed</td></tr></table>

# AllowRename

Sets the permission for semihosting operation SysRename. 

<table><tr><td>Value</td><td>Description</td></tr><tr><td>0 (Ask)</td><td>A popup dialog is shown which asks the user if the operation should be performed.</td></tr><tr><td>1 (Yes)</td><td>The operation is always allowed</td></tr><tr><td>2 (No)</td><td>The operation is never allowed</td></tr></table>

# AllowRemove

Sets the permission for semihosting operation SysRemove. 

<table><tr><td>Value</td><td>Description</td></tr><tr><td>0 (Ask)</td><td>A popup dialog is shown which asks the user if the operation should be performed.</td></tr><tr><td>1 (Yes)</td><td>The operation is always allowed</td></tr><tr><td>2 (No)</td><td>The operation is never allowed</td></tr></table>

# ModeSVC

Enables or disables semihosting via the SVC instruction. 

<table><tr><td>Value</td><td>Description</td></tr><tr><td>0 (Yes, ask on non-semihosting SVC)</td><td>Semihosting via SVC enabled. A vector catch will be set on the SVC exception at debug session start. A popup dialog will be shown each time the program stops on the vector catch, but not due to a semihosting request (i.e. when a non-semihosting software interrupt was triggered).</td></tr><tr><td>1 (Yes)</td><td>Semihosting via SVC enabled. A vector catch will be set on the SVC exception at debug session start.</td></tr><tr><td>2 (No)</td><td>Semihosting via SVC disabled. No vector catch will be set for semihosting on debug session start.</td></tr></table>

# ModeBKPT

Enables or disables semihosting via the BKPT instruction (ARM) / EBREAK instruction (RISC-V). 

<table><tr><td>Value</td><td>Description</td></tr><tr><td>0 (Yes)</td><td>Semihosting via BKPT/EBREAK enabled.</td></tr><tr><td>1 (No and continue)</td><td>Semihosting via BKPT/EBREAK disabled. When the debuggee halts on a BKPT/EBREAK semihosting trap instruction, it is automatically resumed by Ozone.</td></tr><tr><td>2 (No and halt)</td><td>Semihosting via BKPT/EBREAK disabled. The debuggee halts on BKPT/EBREAK semihosting trap instructions.</td></tr></table>

# ModeBP

Enables or disables semihosting via the generic trap instruction. 

<table><tr><td>Value</td><td>Description</td></tr><tr><td>0 (Yes)</td><td>Semihosting on breakpoint enabled. Ozone will set a hidden breakpoint on address BPAddress on debug session start in order to serve semihosting requests.</td></tr><tr><td>1 (No)</td><td>Semihosting on breakpoint disabled. No hidden breakpoint is set on debug session start.</td></tr></table>

# InputViaTerminal

Sets the user input mode. 

<table><tr><td>Value</td><td>Description</td></tr><tr><td>0 (No)</td><td>User input is obtained via a popup dialog that is shown each time Ozone receives a semihosting input request from the debuggee.</td></tr><tr><td>1 (Yes)</td><td>User input is obtained via the terminal prompt, which gets highlighted and focused each time Ozone receives a semihosting input request from the debuggee.</td></tr></table>

# ExitMode

Specifies Ozone’s reaction on a SYS_EXIT semihosting operation. 

<table><tr><td>Value</td><td>Description</td></tr><tr><td>0 (No)</td><td>The debug session is ended. Debug.Stop() is executed.</td></tr><tr><td>1 (Yes)</td><td>The target is haltet. Debug.Halt() is executed.</td></tr></table>

# Vector

When semihosting is in its default configuration state and enabled, Ozone will set a vector catch on the SVC instruction at address 0x8 in order to catch semihosting requests. This default behavior can reduce the run-time performance of clients which make extensive use of software interrupts. In order to alleviate this problem, Ozone provides semihosting configuration setting Vector. 

Setting Vector instructs Ozone to set a hidden breakpoint on arbitrary address Vector within the SVC handler instead of setting a vector catch on SVC. The breakpointed instruction then acts as the semihosting SVC trap instead of the vector catch. This way, developers get the chance to evaluate the SWI opcode within the SVC handler on the target side. The handler code is expected to execute the trap instruction only when the SWI opcode matches a semihosting SWI opcode. When this option is employed, developers have to make sure that the semihosting opcode and argument pointer registers R0, R1 and R2 are not modified within SVC handler code up to the point where the trap instruction is executed. 

# SVCNumberThumb

Edits the SWI number definition of the 16-bit thumb SVC semihosting trap instruction. The default value for this setting is 0xAB. The valid range for this value is 0-0xFF. As an example, when SVC semihosting requests are to be performed via instruction SVC #0x10, then this setting should be set to value 0x10. 

# SVCNumberARM

Edits the SWI number definition of the 32-bit ARM SVC semihosting trap instruction. The default value for this setting is 0x123456. The valid range for this value is 0-0xFFFFFF. As an example, when SVC semihosting requests are to be performed via instruction SVC #0x1234, then this setting should be set to value 0x1234. 

# BKPTNumber

Edits the software breakpoint number definition of the BKPT semihosting trap instruction. The default value for this setting is 0xAB. The valid range for this value is 0-0xFF. As an example, when SVC semihosting requests are to be performed via instruction BKPT #0x10, then this setting should be set to value 0x10. 

# BPAddress

Edits the address of the generic semihosting trap instruction. The default value for this setting is the base address of function SEGGER_SEMIHOST_DebugHalt. The valid value range for this setting is the address range of function SEGGER_SEMIHOST_DebugHalt. Depending on setting ModeBP, Ozone will or will not set a hidden breakpoint on the configured address in order to catch generic semihosting requests by the debuggee. 

# TargetCmdLine

Sets the command line text that Ozone is to transmit to the debuggee when it receives semihosting request SysGetCmdLine. This is the only setting that can not be edited via the settings dialog. 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.16 Project.SetTracePortWidth

Specifies the number of trace pins (data lines) comprising the target’s trace port. This setting is only relevant when the selected trace source is “Trace Pins” / ETM (see Project.Set-TraceSource on page 345). 

# Prototype

int Project.SetTracePortWidth(int PortWidth); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>PortWidth</td><td>Number of trace data lines provided by the target. Possible values are 1, 2 or 4.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → Trace Settings (Ctrl+Alt+T) 

# 7.9.15.17 Project.SetTraceTiming

This command adjusts the trace pin sampling delays. The delays may be necessary in case the target hardware does not provide sufficient setup and hold times for the trace pins. In such cases, delaying TCLK can compensate this and make tracing possibly anyhow. This setting is only relevant when the selected trace source is “Trace Pins” / ETM (see Project.SetTraceSource on page 345). 

# Prototype

int Project.SetTraceTiming(int d1, int d2, int d3, int d4); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>dn</td><td>Trace data pin n sampling delay in picoseconds. Only the first parameters are relevant when your hardware has less than 4 trace pins.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → Trace Settings (Ctrl+Alt+T) 

# 7.9.15.18 Project.ConfigSWO

Configures the Serial Wire Output (SWO) interface (see SWO on page 200). This setting is only relevant when the selected trace source is SWO (see Project.SetTraceSource on page 345). 

# Prototype

int Project.ConfigSWO(const char* sSWOFreq, char* sCPUFreq); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sSWOFreq</td><td>Specifies the data transmission speed on the SWO interface (see Frequency Descriptor on page 264).</td></tr><tr><td>sCPUFreq</td><td>Specifies the target&#x27;s processor frequency (see Frequency Descriptor on page 264).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → Trace Settings (Ctrl+Alt+T) 

# 7.9.15.19 Project.SetMemZoneRunning

Specifies the default memory zone that is accessed when the program is running. The debugger uses this memory zone for any memory access that has not been explicitly assigned to a particular memory zone. 

# Prototype

int Project.SetMemZoneRunning(const char* sMemoryZone); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sMemoryZone</td><td>Name of the default memory zone</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → System Variables (Ctrl+Alt+V) 

# 7.9.15.20 Project.AddSvdFile

Adds a register set description file to be loaded by the Registers Window (see SVD Files on page 147). 

# Prototype

int Project.AddSvdFile(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Path to a CMSIS-SVD file. Both .svd and .xml file extensions are supported. For further details, see File Path Arguments on page 222.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.21 Project.AddFileAlias

Adds a file path alias (see File Path Resolution Sequence on page 207). 

# Prototype

int Project.AddFileAlias(const char* sFilePath, const char* sAliasPath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Original file path as it appears within the program file or elsewhere.</td></tr><tr><td>sAliasPath</td><td>Replacement for the original file path.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Source Files Window → Context Menu → Locate File (Space) 

# 7.9.15.22 Project.AddRootPath

Adds a source file root path. The root path helps the debugger resolve relative file path arguments (see File Path Resolution Sequence on page 207). Typically a project will have a single source file root path. 

# Prototype

int Project.SetRootPath(const char* sRootPath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sRootPath</td><td>Fully qualified path of a file system directory.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.23 Project.AddPathSubstitute

Replaces a substring within unresolved source file path arguments (see File Path Resolution Sequence on page 207). 

# Prototype

int Project.AddPathSubstitute(const char* sSubStr, const char* sAlias); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sSubStr</td><td>Substring (directory name) within original file paths.</td></tr><tr><td>sAlias</td><td>Replacement for the given substring.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.24 Project.AddSearchPath

Adds a directory to the list of search directories. Search directories help the debugger resolve invalid file path arguments (see File Path Resolution Sequence on page 207). 

# Prototype

int Project.AddSearchPath(const char* sSearchPath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sSearchPath</td><td>Fully qualified path of a file system directory.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.25 Project.SetJLinkScript

Specifies the J-Link script file that is to be executed at the moment the debug session is started. Refer to the J-Link User Guide for on overview on J-Link script files. 

# Prototype

int Project.SetJLinkScript(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Path to a J-Link script file (see File Path Arguments on page 222).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.26 Project.SetJLinkLogFile

Specifies the text file that receives J-Link logging output or, in case of a GDB server being connected, the communication between GDB server and Ozone’s GDB client. 

# Prototype

int Project.SetJLinkLogFile(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Path to a text file (see File Path Arguments on page 222).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.27 Project.RelocateSymbols

Relocates one or multiple symbols. The command must be executed before the ELF program file is opened. It is currently not supported to execute the command at program run-time. Furthermore, relocating symbols outside of their containing ELF data section address range is currently not supported. When an ELF data section lies completely within a relocated address range, it is relocated together with all containing symbols. 

# Prototype

int Project.RelocateSymbols(const char* sSymbols, int Offset); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sSymbols</td><td>Specifies the symbols to be relocated. The wildcard character “*” selects all symbols. A symbol name specifies a single symbol. A section name such as “.text” specifies a particular ELF data section.</td></tr><tr><td>Offset</td><td>The offset that is added to the base addresses of all specified symbols.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.28 Project.SetConsoleLogFile

Sets the text file to which Console Window messages are logged. 

# Prototype

int Project.SetConsoleLogFile(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Log file path (see File Path Arguments on page 222).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.29 Project.SetTerminalLogFile

Sets the text file to which Terminal Window messages are logged. 

# Prototype

int Project.SetTerminalLogFile(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Log file path (see File Path Arguments on page 222).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.30 Project.ConfigDisassembly

Configures the disassembler. 

# Prototype

int Project.ConfigDisassembly(unsigned int Flags); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Flags</td><td>Bitwise-OR combination of individual flags. Each flag specifies a disassembler option. Refer to Disassembler Option Flags on page 268 for the list of supported options.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.31 Project.DisableSessionSave

Selects session information that is not to be saved to the user file. 

# Prototype

int Project.DisableSessionSave(unsigned int Flags); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Flags</td><td>Bitwise-OR combination of individual flags. Each flag specifies a session information that is not to be saved to (and restored from) the user file. Refer to Session Save Flags on page 270 for the list of supported flags.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.15.32 Project.SetSWO

Enables or disables the Serial Wire Output (SWO) capture (see SWO on page 200). 

# Prototype

int Project.SetSWO(int OnOff); 

# Return Value

-1: error 

0: success 

# GUI Access

Terminal Window → Context Menu → Capture SWO 

# 7.9.16 Code Profile Actions

# 7.9.16.1 Profile.Exclude

Filters program entities from the code profile (load) statistic. The code profile statistic is re-evaluated as if the filtered items had never belonged to the program. 

# Prototype

int Profile.Exclude (const char* sFilter); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilter</td><td>Specifies the items to be filtered. All items that exactly match the filter string are moved to the filtered set. Wildcard (*) characters can be placed at the front or end of the filter string to perform partial match filtering.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Code Profile Window → Context Menu → Exclude… 

# 7.9.16.2 Profile.Include

Re-adds filtered items to the code profile load statistic. 

# Prototype

int Profile.Include (const char* sFilter); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilter</td><td>Specifies the items to be unfiltered. All items that exactly match the filter string are removed from the filtered set. Wildcard (*) characters can be placed at the front or end of the filter string to perform partial match unfiltering.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Code Profile Window → Context Menu → Include… 

# 7.9.16.3 Profile.Reset

Clears code profile data and resets all execution counters. 

# Prototype

int Profile.Reset (); 

# Return Value

-1: error 

0: success 

# GUI Access

Code Profile Window → Context Menu → Reset Execution Counters 

# 7.9.16.4 Coverage.Exclude

Filters program entities from the code coverage statistic. The code coverage statistic is reevaluated as if the filtered items had never belonged to the program. 

# Prototype

int Coverage.Exclude (const char* sFilter); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilter</td><td>Specifies the items to be filtered. All items that exactly match the filter string are moved to the filtered set. Wildcard (*) characters can be placed at the front or end of the filter string to perform partial match filtering.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Code Profile Window → Context Menu → Exclude… 

# 7.9.16.5 Coverage.Include

Re-adds filtered items to the code coverage statistic. 

# Prototype

int Coverage.Include (const char* sFilter); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilter</td><td>Specifies the items to be unfiltered. All items that exactly match the filter string are removed from the filtered set. Wildcard (*) characters can be placed at the front or end of the filter string to perform partial match unfiltering.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Code Profile Window → Context Menu → Include… 

# 7.9.16.6 Coverage.ExcludeNOPs

Excludes instructions without operation (alignment instructions) from the code coverage statistics. 

# Prototype

int Coverage.ExcludeNOPs (); 

# Return Value

-1: error 

0: success 

# GUI Access

Code Profile Window → Context Menu → Exclude All Trailing NOPs… 

# 7.9.17 Register Actions

# 7.9.17.1 Register.Addr

Returns the memory location of a target register. 

# Prototype

int Register.Addr(const char* sReg); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sReg</td><td>Plain register name (such as “MODER”) or register window path name (such as “Peripherals.GPIO.GPIOA.MODER”). The latter variant is obligatory when the input is a vendor-specific peripheral register.</td></tr></table>

# Return Value

Target memory address or -1 on invalid input (e.g. when not a memory-mapped register). 

# GUI Access

None 

# 7.9.18 Target Actions

# 7.9.18.1 Target.EraseChip

Erases all of the target’s FLASH memory by writing all data bytes to 0xFF. 

# Prototype

int Target.EraseChip(); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.18.2 Target.SetReg

Writes a target register (see Register Groups on page 148). 

# Prototype

int Target.SetReg(const char* sReg, unsigned int Value); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sReg</td><td>Plain register name (such as “MODER”) or register window path name (such as “Peripherals.GPIO.GPIOA.MODER”). The latter variant is obligatory when the input is a vendor-specific peripheral register. System registers can also be specified using an architecture-specific notation, as described in System Register Descriptor on page 265.</td></tr><tr><td>Value</td><td>Register value to write.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Register Window → Register 

# 7.9.18.3 Target.GetReg

Reads a target register (see Register Groups on page 148). 

# Prototype

U32 Target.GetReg(const char* sReg); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sReg</td><td>Plain register name (such as “MODER”) or register window path name (such as “Peripherals.GPIO.GPIOA.MODER”). The latter variant is obligatory when the input is a vendor-specific peripheral register. System registers can also be specified using an architecture-specific notation, as described in System Register Descriptor on page 265.</td></tr></table>

# Return Value

-1: error 

register value: success 

# GUI Access

Register Window → Register 

# 7.9.18.4 Target.WriteU32

Writes a word to target memory (see Target Memory on page 196). 

# Prototype

int Target.WriteU32(U64 Address, U32 Value); 

# Return Value

-1: error 

0: success 

# GUI Access

Memory Window 

# 7.9.18.5 Target.WriteU16

Writes a half word to target memory (see Target Memory on page 196). 

# Prototype

int Target.WriteU16(U64 Address, U16 Value); 

# Return Value

-1: error 

0: success 

# GUI Access

Memory Window 

# 7.9.18.6 Target.WriteU8

Writes a byte to target memory (see Target Memory on page 196). 

# Prototype

int Target.WriteU8(U64 Address, U8 Value); 

# Return Value

-1: error 

0: success 

# GUI Access

Memory Window 

# 7.9.18.7 Target.ReadU32

Reads a word from target memory (see Target Memory on page 196). 

# Prototype

U32 Target.ReadU32(U64 Address); 

# Return Value

-1: error 

Memory value: success 

# GUI Access

Memory Window 

# 7.9.18.8 Target.ReadU16

Reads a half word from target memory (see Target Memory on page 196). 

# Prototype

U16 Target.ReadU16(U64 Address); 

# Return Value

-1: error 

Memory value: success 

# GUI Access

Memory Window 

# 7.9.18.9 Target.ReadU8

Reads a byte from target memory (see Target Memory on page 196). 

# Prototype

U32 Target.ReadU8(U64 Address); 

# Return Value

-1: error Memory value: success 

# GUI Access

Memory Window 

# 7.9.18.10 Target.SetAccessWidth

Specifies the default access width to be used when accessing target memory (see Target.SetAccessWidth on page 360). 

# Prototype

int Target.SetAccessWidth(U32 AccessWidth); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>AccessWidth</td><td>Memory access width (See Memory Access Widths on page 266).</td></tr></table>

# Return Value

-1: error 0: success 

# GUI Access

Main Menu → Tools → System Variables (Ctrl+Alt+V) 

# 7.9.18.11 Target.FillMemory

Fills a block of target memory with a particular value (see Target.FillMemory on page 360). 

# Prototype

int Target.FillMemory(U64 Address, U32 Size, U8 FillValue); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Address</td><td>Start address of the memory block to fill.</td></tr><tr><td>Size</td><td>Size of the memory block to fill.</td></tr><tr><td>FillValue</td><td>Value to fill the memory block with.</td></tr></table>

# Return Value

-1: error 0: success 

# GUI Access

Memory Window → Context Menu → Fill (Ctrl+I) 

# 7.9.18.12 Target.FillMemoryEx

Fills a block of target memory with a particular value (see Target.FillMemoryEx on page 361) and a particular word width. 

The value can be seen as a pattern which is used to fill the memory and the word width specifies the period of the pattern. Supported values for width are 1, 2, 3, 4 and 8 bytes, so the memory area can be filled byte-wise, half-word-wise, word-wise and double-wordwise. In addition, frame buffers containing information organized in 3 bytes, can directly be filled, as well. 

# Prototype

int Target.FillMemoryEx(U64 Address, U32 Size, U8 Width, U64 FillValue); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Address</td><td>Start address of the memory block to fill.</td></tr><tr><td>Size</td><td>Size of the memory block to fill (in bytes).</td></tr><tr><td>Width</td><td>The word width.</td></tr><tr><td>FillValue</td><td>Value to fill the memory block with.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Memory Window → Context Menu → Fill (Ctrl+I) 

# 7.9.18.13 Target.SaveMemory

Saves a block of target memory to a binary data file (see Target.SaveMemory on page 361). 

# Prototype

int Target.SaveMemory(const char* sFilePath, U64 Address, U32 Size); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Output binary data file (*.bin, see File Path Arguments on page 222).</td></tr><tr><td>Address</td><td>Start address of the memory block to save to the destination file.</td></tr><tr><td>Size</td><td>Size of the memory block to save to the destination file.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Memory Window → Context Menu → Save 

# 7.9.18.14 Target.LoadMemory

Downloads the contents of a binary data file to target memory (see Download Behavior Comparison on page 198). 

# Prototype

int Target.LoadMemory(const char* sFilePath, U64 Address); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Input binary data file (*.bin, see File Path Arguments on page 222).</td></tr><tr><td>Address</td><td>Download address.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Memory Window → Context Menu → Load 

# 7.9.18.15 Target.SetEndianess

Sets the data endianness mode of the target. 

# Prototype

int Target.SetEndianess(int BigEndian); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>BigEndian</td><td>When 0, little endian is selected. Otherwise, big endian is selected.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Tools → Debug Settings → Target Device (Ctrl+Alt+D) 

# 7.9.18.16 Target.LoadMemoryMap

Loads a memory map from an Embedded Studio memory map file. The loaded memory map is applied to the Memory Usage Window (see Supplying Memory Segment Information on page 140). 

# Prototype

int Target.LoadMemoryMap(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Path to a memory map file. Currently, the only supported file format is SEGGER Embedded Studio. For further details, see see File Path Arguments on page 222.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Memory Usage Window → Context Menu → Edit Regions 

# 7.9.18.17 Target.AddMemorySegment

Adds a segment to the memory map displayed by the Memory Usage Window (see Supplying Memory Segment Information on page 140). 

# Prototype

int Target.AddMemorySegment(const char* sName, U64 Addr, U32 Size); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sName</td><td>Segment name.</td></tr><tr><td>Addr</td><td>Segment base address.</td></tr><tr><td>Size</td><td>Segment byte size.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Memory Usage Window → Context Menu → Edit Regions 

# 7.9.18.18 Target.PowerOn

Enables or disables target power supply via the debug probe. 

# Prototype

int Target.PowerOn(int On); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>On</td><td>When 1, the target is powered via the debug probe. When 0, target power via J-Link/J-Trace is switched off.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Main Menu → Edit → System Variables (Ctrl+Alt+V) 

# 7.9.19 Timeline Actions

# 7.9.19.1 Timeline.Reset

Resets all panes of the timeline window, i.e. the session’s trace and sampling data (see Timeline Window on page 165). 

# Prototype

int Timeline.Reset(); 

# Return Value

-1: error 

0: success 

# GUI Access

Timeline Window 

# 7.9.20 J-Link Actions

# 7.9.20.1 Exec.Connect

Establishes a connection to the target (see DebugStart). 

# Prototype

int Exec.Connect(); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.20.2 Exec.Reset

Performs a hardware reset of the target (see DebugStart). 

# Prototype

int Exec.Reset(); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.20.3 Exec.Download

Downloads the contents of a program file to target memory (see Download Behavior Comparison on page 198 and Supported Program File Types on page 183). 

# Prototype

int Exec.Download(const char* sFilePath); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sFilePath</td><td>Path to a program or data file (see File Path Arguments on page 222).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.20.4 Exec.Command

Executes a J-Link command. 

# Prototype

int Exec.Command(const char* sCommand); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sCommand</td><td>J-Link command to execute (refer to the J-Link User Guide for on overview on the available commands).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.20.5 Exec.AddCommandOnOpen

Schedules a J-Link command to be executed immediately before or after opening the J-Link connection (i.e. JLink_Open() is invoked). This function shall be invoked only from within OnProjectLoad() in the Ozone project script. 

# Prototype

int Exec.AddCommandOnOpen(const char* sCommand, int BeforeNotAfterOpen); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sCommand</td><td>J-Link command to execute (refer to the J-Link User Guide for on overview on the available commands).</td></tr><tr><td>BeforeNo-tAfterOpen</td><td>Indicates whether the command is to be executed immediately before (1) or after (0) opening a J-Link connection.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.21 OS Actions

# 7.9.21.1 OS.AddContextSwitchSymbol

Specifies a function or program instruction that performs a task switch when executed. This command can be used to enable a consistent output within the Timeline Window even when no RTOS Awareness Plugin was loaded (see Timeline Window on page 165). 

# Prototype

int OS.AddContextSwitchSymbol(const char* sSymbol); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sSymbol</td><td>Function name, assembly label or instruction address.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.22 Breakpoint Actions

# 7.9.22.1 Break.Set

Sets an instruction breakpoint (see Instruction Breakpoints on page 192). 

# Prototype

int Break.Set(U64 Address); 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Set / Clear (Ctrl+Alt+B) 

# 7.9.22.2 Break.SetEx

Sets an instruction breakpoint of a particular implementation type (see Instruction Breakpoints on page 192). 

# Prototype

int Break.SetEx(U64 Address, int Type); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Address</td><td>Instruction address.</td></tr><tr><td>Type</td><td>Breakpoint Implementation Types (see Breakpoint Implementation Types on page 267).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.22.3 Break.SetOnSrc

Sets a source breakpoint (see Source Breakpoints on page 192). 

# Prototype

int Break.SetOnSrc(const char* sLocation); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sLocation</td><td>Name of a program function (e.g. “Reset_Handler”) or source location (e.g. “main.c:100”, see Source Code Location Descriptor on page 264).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Set / Clear (Ctrl+Alt+B) 

# 7.9.22.4 Break.SetOnSrcEx

Sets a source breakpoint of a particular implementation type (see Source Breakpoints on page 192). 

# Prototype

int Break.SetOnSrc(const char* sLocation, int Type); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sLocation</td><td>Name of a program function (e.g. “Reset_Handler”) or source location (e.g. “main.c:100”, see Source Code Location Descriptor on page 264).</td></tr><tr><td>Type</td><td>Breakpoint Implementation Types (see Breakpoint Implementation Types on page 267).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Set / Clear (Ctrl+Alt+B) 

# 7.9.22.5 Break.SetType

Sets a breakpoint’s permitted implementation type (see Breakpoint Implementation Types on page 267). 

# Prototype

int Break.SetType(const char* sLocation, int Type); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sLocation</td><td>The breakpoint&#x27;s source location (e.g. “main.c:100”, see Source Code Location Descriptor on page 264) or instruction address.</td></tr><tr><td>Type</td><td>Breakpoint Implementation Types (see Breakpoint Implementation Types on page 267).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Edit (F8) 

# 7.9.22.6 Break.Clear

Clears an instruction breakpoint (see Instruction Breakpoints on page 192). 

# Prototype

int Break.Clear(U64 Address); 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Set / Clear (Ctrl+Alt+B) 

# 7.9.22.7 Break.ClearOnSrc

Clears a source breakpoint (see Source Breakpoints on page 192). 

# Prototype

int Break.ClearOnSrc(const char* sLocation); 

# Parameter Description

Refer to Break.SetOnSrc on page 367. 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Set / Clear (Ctrl+Alt+B) 

# 7.9.22.8 Break.Enable

Enables an instruction breakpoint (see Instruction Breakpoints on page 192). 

# Prototype

int Break.Enable(U64 Address); 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Enable (Ctrl+F9) 

# 7.9.22.9 Break.Disable

Disables an instruction breakpoint (see Instruction Breakpoints on page 192). 

# Prototype

int Break.Disable(U64 Address); 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Disable (Ctrl+F9) 

# 7.9.22.10 Break.EnableOnSrc

Enables a source breakpoint (see Source Breakpoints on page 192). 

# Prototype

int Break.EnableOnSrc(const char* sLocation); 

# Parameter Description

Refer to Break.SetOnSrc on page 367. 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Enable (Ctrl+F9) 

# 7.9.22.11 Break.DisableOnSrc

Disables a source breakpoint (see Source Breakpoints on page 192). 

# Prototype

int Break.DisableOnSrc(const char* sLocation); 

# Parameter Description

Refer to Break.SetOnSrc on page 367. 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Disable (Ctrl+F9) 

# 7.9.22.12 Break.Edit

Edits a breakpoint’s advanced properties. 

# Prototype

int Break.Edit(const char* sLocation, const char* sCondition, int DoTriggerOnChange, int SkipCount, const char* sTaskFilter, const char* sConsoleMsg, const char* sMsgBoxMsg); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sLocation</td><td>The breakpoint&#x27;s source location (e.g. &quot;main.c:100&quot;, see Source Code Location Descriptor on page 264) or instruction address.</td></tr><tr><td>sCondition</td><td>Symbol expression that must evaluate to non-zero for the breakpoint to be triggered (see Working With Expressions on page 205).</td></tr><tr><td>DoTriggerOn-Change</td><td>Indicates whether the condition is met when the expression value has changed since the last time it was evaluated (DoTriggerOnChange=1) or when it does not equal zero (DoTriggerOnChange=0).</td></tr><tr><td>SkipCount</td><td>Indicates how many times the breakpoint is skipped, i.e. how many times the program is resumed when the breakpoint is hit.</td></tr><tr><td>sTaskFilter</td><td>The name or ID of the RTOS task that triggers the breakpoint. When empty, all RTOS tasks trigger the breakpoint. The task filter is only operational when an RTOS plugin was specified using command Project.SetOSPlugin.</td></tr><tr><td>sConsoleMsg</td><td>Message printed to the Console Window when the breakpoint is triggered.</td></tr><tr><td>sMsgBoxMsg</td><td>Message displayed in a message box when the breakpoint is triggered.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Edit (F8) 

# 7.9.22.13 Break.SetOnData

Sets a data breakpoint (see Data Breakpoints on page 194). 

# Prototype

int Break.SetOnData(U64 Address, U64 AddressMask, U8 AccessType, U8 AccessSize, U32 MatchValue, U32 ValueMask); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Address</td><td>Memory address that is monitored for IO (access) events.</td></tr><tr><td>AddressMask</td><td>Specifies which bits of the address are ignored when monitoring access events. By means of the address mask, a single data breakpoint can be set to monitor accesses to several individual memory addresses.</td></tr><tr><td>AccessType</td><td>Type of access that is monitored by the data breakpoint (see Connection Modes on page 267).</td></tr><tr><td>AccessSize</td><td>Access size condition required to trigger the data breakpoint. As an example, a data breakpoint with an access size of 4 bytes (word) will only be triggered when a word is written to one of the monitored memory locations. It will not be triggered when, say, a byte is written.</td></tr><tr><td>MatchValue</td><td>Value condition required to trigger the data breakpoint. A data breakpoint will only be triggered when the match value is written to or read from one of the monitored memory addresses.</td></tr><tr><td>ValueMask</td><td>Indicates which bits of the match value are ignored when monitoring access events. A value mask of 0xFFFFFFF means that all bits are ignored, i.e. the value condition is disabled.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Set (Ctrl+Alt+D) 

# 7.9.22.14 Break.ClearOnData

Clears a data breakpoint (see Data Breakpoints on page 194). 

# Prototype

int Break.ClearOnData(U64 Address, U64 AddressMask, U8 AccessType, U8 AccessSize, U32 MatchValue, U32 ValueMask); 

# Parameter Description

Refer to Break.SetOnData on page 370. 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Clear (Ctrl+Alt+D) 

# 7.9.22.15 Break.ClearAll

Clears all breakpoints (see Data Breakpoints on page 194). 

# Prototype

int Break.ClearAll(); 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Toolbar → Clear All Breakpoints 

# 7.9.22.16 Break.ClearAllOnData

Clears all data breakpoints (see Data Breakpoints on page 194). 

# Prototype

int Break.ClearAllOnData(); 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Toolbar → Clear All Data Breakpoints 

# 7.9.22.17 Break.EnableOnData

Enables a data breakpoint (see Data Breakpoints on page 194). 

# Prototype

int Break.EnableOnData(U64 Address, U64 AddressMask, U8 AccessType, U8 AccessSize, U32 MatchValue, U32 ValueMask); 

# Parameter Description

Refer to Break.SetOnData on page 370. 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Enable (Ctrl+F9) 

# 7.9.22.18 Break.DisableOnData

Disables a data breakpoint (see Data Breakpoints on page 194). 

# Prototype

int Break.DisableOnData(U64 Address, U64 AddressMask, U8 AccessType, U8 AccessSize, U32 MatchValue, U32 ValueMask); 

# Parameter Description

Refer to Break.SetOnData on page 370. 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Disable (Ctrl+F9) 

# 7.9.22.19 Break.EditOnData

Edits a data breakpoint (see Data Breakpoints on page 194). 

# Prototype

int Break.EditOnData(U64 Address, U64 AddressMask, U8 AccessType, U8 AccessSize, U32 MatchValue, U32 ValueMask); 

# Parameter Description

Refer to Break.SetOnData on page 370. 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Edit (F8) 

# 7.9.22.20 Break.SetOnSymbol

Sets a data breakpoint on a symbol (see Data Breakpoints on page 194). 

# Prototype

int Break.SetOnSymbol(const char* sSymbolName, U8 AccessType, U8 AccessSize, U32 MatchValue, U32 ValueMask); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sSymbolName</td><td>Name of the symbol that is monitored by the data breakpoint.</td></tr><tr><td>AccessType</td><td>Type of access that is monitored by the data breakpoint (see Access Types on page 267).</td></tr><tr><td>AccessSize</td><td>Memory access size required to trigger the data breakpoint (see Memory Access Widths on page 266).</td></tr><tr><td>MatchValue</td><td>Value condition required to trigger the data breakpoint. A data breakpoint will only be triggered when the match value is written to or read from one of the monitored memory addresses.</td></tr><tr><td>ValueMask</td><td>Indicates which bits of the match value are ignored when monitoring access events. A value mask of 0xFFFFFFF means that all bits are ignored, i.e. the value condition is disabled.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Set (Ctrl+Alt+D) 

# 7.9.22.21 Break.OnChange

Sets a data breakpoint on a symbol that triggers when the symbol value changes (see Data Breakpoints on page 194). 

# Prototype

int Break.OnChange(const char* sSymbolName); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sSymbolName</td><td>Name of the symbol that is monitored by the data breakpoint.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Source Viewer → Context Menu → Break On Change 

# 7.9.22.22 Break.ClearOnSymbol

Clears a data breakpoint on a symbol (see Data Breakpoints on page 194). 

# Prototype

int Break.ClearOnSymbol(const char* sSymbolName, U8 AccessType, U8 AccessSize, U32 MatchValue, U32 ValueMask); 

# Parameter Description

Refer to Break.SetOnSymbol on page 373. 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Clear (Ctrl+Alt+D) 

# 7.9.22.23 Break.EnableOnSymbol

Enables a data breakpoint on a symbol (see Data Breakpoints on page 194). 

# Prototype

int Break.EnableOnSymbol(const char* sSymbolName, U8 AccessType, U8 AccessSize, U32 MatchValue, U32 ValueMask); 

# Parameter Description

Refer to Break.SetOnSymbol on page 373. 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Enable (Ctrl+F9) 

# 7.9.22.24 Break.DisableOnSymbol

Disables a data breakpoint on a symbol (see Data Breakpoints on page 194). 

# Prototype

int Break.DisableOnSymbol(const char* sSymbolName, U8 AccessType, U8 AccessSize, U32 MatchValue, U32 ValueMask); 

# Parameter Description

Refer to Break.SetOnSymbol on page 373. 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Disable (Ctrl+F9) 

# 7.9.22.25 Break.EditOnSymbol

Edits a data breakpoint on a symbol (see Data Breakpoints on page 194). 

# Prototype

int Break.EditOnSymbol (const char* sSymbolName, U8 AccessType, U8 AccessSize, U32 MatchValue, U32 ValueMask); 

# Parameter Description

Refer to Break.SetOnSymbol on page 373. 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Edit (F8) 

# 7.9.22.26 Break.SetCommand

Assigns a script function to a breakpoint that is executed when the breakpoint is hit. 

# Note

Due to hardware limitations, break point callback functions are not supported for data break points. 

# Prototype

int Break.SetCommand (const char* sLocation, const char* sFuncName); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sLocation</td><td>The breakpoint&#x27;s source location (e.g. &quot;main.c:100&quot;, see Source Code Location Descriptor on page 264) or instruction address.</td></tr><tr><td>sFuncName</td><td>Name of the script function to callback when the breakpoint is hit.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Edit (F8) 

# 7.9.22.27 Break.SetCmdOnAddr

Assigns a script function to a breakpoint that is executed when the breakpoint is hit. 

# Note

Due to hardware limitations, break point callback functions are not supported for data break points. 

# Prototype

int Break.SetCmdOnAddr (U64 Address, const char* sFuncName); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Address</td><td>Instruction address.</td></tr><tr><td>sFuncName</td><td>Name of the script function to callback when the breakpoint is hit.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Edit (F8) 

# 7.9.22.28 Break.SetVectorCatch

Edits the vector catch state. 

# Prototype

int Break.SetVectorCatch(U32 IndexMask); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>IndexMask</td><td>A bitmask where bitcorresponds to the vector catch at table rowof the Breakpoints/Tracepoints Window on page 96. Vector catchis activated by setting bit.A bitmask of 0 clears all vector catches.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoints/Tracepoints Window → Context Menu → Vector Catches 

# 7.9.23 ELF Actions

# 7.9.23.1 Elf.GetBaseAddr

Returns the program file’s download address. This is the lowest memory address written to during program download. 

# ARM specific:

The address returned by Elf.GetBaseAddr may or may not correspond to the base address of the program’s vector table. The addresses in particular do not coincide when a code section is linked before the vector table, such as a bootloader. 

# Prototype

int Elf.GetBaseAddr(); 

# Return Value

-1: error Base address: success 

# GUI Access

None 

# 7.9.23.2 Elf.GetFileClass

Returns the ELF file class of the program file. The ELF file class may be 32-bit or 64-bit. 

# Prototype

int Elf.GetFileClass(); 

# Return Value

0: none / invalid 1: 32-bit architecture 2: 64-bit architecture 

# GUI Access

None 

# 7.9.23.3 Elf.GetEntryPointPC

Returns the initial PC of program execution. 

# Prototype

int Elf.GetEntryPointPC(); 

# Return Value

Initial PC of program execution (-1 on error) 

# GUI Access

None 

# 7.9.23.4 Elf.GetEntryFuncPC

Returns the base address of the program’s entry (or main) function. 

# Prototype

int Elf.GetEntryFuncPC(); 

# Return Value

PC of the program entry function (-1 on error) 

# GUI Access

None 

# 7.9.23.5 Elf.GetExprValue

Evaluates a symbol expression. 

# Prototype

int Elf.GetExprValue(const char* sExpression); 

# Return Value

-1: error Expression value: success 

# GUI Access

Watched Data Window → Context Menu → Add (Alt+Shift+Plus) 

# 7.9.23.6 Elf.GetEndianess

Returns the program file’s data encoding scheme. 

# Prototype

int Elf.GetEndianess(const char* sExpression); 

# Return Value

-1: indeterminable 0: Little Endian 1: Big Endian 

# GUI Access

None 

# 7.9.23.7 Elf.SetConfig

Configures the ELF parser. 

# Prototype

int Elf.SetConfig(U32 ConfigFlags); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>ConfigFlags</td><td>Bitwise-or combination of ELF parser configuration flags (see ELF Config Flags on page 271).</td></tr></table>

# Return Value

0: OK 

-1: Error 

# GUI Access

None 

# 7.9.23.8 Elf.PrintSectionInfo

Prints ELF file section information to the Console Window. 

# Prototype

int Elf.PrintSectionInfo(int SortCol); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>SortCol</td><td>0: sort output by name, 1: sort output by address</td></tr></table>

# Return Value

0: OK 

-1: Error 

# GUI Access

None 

# 7.9.24 Trace Actions

Actions performing trace related operations. 

# 7.9.24.1 Trace.SetPoint

Sets a tracepoint 

# Prototype

int Trace.SetPoint(int Op, const char* sLocation); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Op</td><td>Operation to be performed when the tracepoint is hit (see Tracepoint Operation Types on page 269).</td></tr><tr><td>sLocation</td><td>Location of the tracepoint as displayed within the Breakpoints/Trace-points Window (see Breakpoints/Tracepoints Window on page 96)).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Set Tracepoint (Ctrl+Alt+E) 

# 7.9.24.2 Trace.ClearPoint

Clears a tracepoint. 

# Prototype

int Trace.SetPoint(const char* sLocation); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sLocation</td><td>Location of the tracepoint as displayed within the Breakpoints/Trace-points Window (see Breakpoints/Tracepoints Window on page 96)).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Clear (Ctrl+Alt+E) 

# 7.9.24.3 Trace.EnablePoint

Enables a tracepoint. 

# Prototype

int Trace.EnablePoint(const char* sLocation); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sLocation</td><td>Location of the tracepoint as displayed within the Breakpoints/Trace-points Window (see Breakpoints/Tracepoints Window on page 96)).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Enable (Ctrl+F9) 

# 7.9.24.4 Trace.DisablePoint

Disables a tracepoint. 

# Prototype

int Trace.DisablePoint(const char* sLocation); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sLocation</td><td>Location of the tracepoint as displayed within the Breakpoints/Trace-points Window (see Breakpoints/Tracepoints Window on page 96)).</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Window → Context Menu → Disable (Ctrl+F9) 

# 7.9.24.5 Trace.ClearAllPoints

Clears all tracepoints. 

# Prototype

int Trace.ClearAllPoints(); 

# Return Value

-1: error 

0: success 

# GUI Access

Breakpoint Toolbar → Clear All Tracepoints 

# 7.9.24.6 Trace.Reset

Resets Ozone’s trace data buffer and the contents of the Instruction Trace Window. 

# Prototype

int Trace.Reset(); 

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.25 Watch Actions

# 7.9.25.1 Watch.Add

Adds an expression to the Watched Data Window (see Watched Data Window on page 176). 

# Prototype

int Watch.Add(const char* sExpression); 

# Return Value

-1: error 

0: success 

# GUI Access

Watched Data Window → Context Menu → Add (Alt+Shift+Plus) 

# 7.9.25.2 Watch.Insert

Inserts an expression into the Watched Data Window (see Watched Data Window on page 176). 

# Prototype

int Watch.Insert(const char* sExpression, int Row); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sExpression</td><td>Ozone symbol expression. See Working With Expressions on page 205.</td></tr><tr><td>Row</td><td>Insert expression at this table row. When empty, append the expression.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

None 

# 7.9.25.3 Watch.Remove

Removes an expression from the Watched Data Window (see Watched Data Window on page 176). 

# Prototype

int Watch.Remove(const char* sExpression); 

# Return Value

-1: error 

0: success 

# GUI Access

Watched Data Window → Context Menu → Remove (Del) 

# 7.9.25.4 Watch.Quick

Shows an expression within the Quick Watch Dialog (see Quick Watch Dialog on page 94). 

# Prototype

int Watch.Quick(const char* sExpression); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sExpression</td><td>Ozone symbol expression. See Working With Expressions on page 205.</td></tr></table>

# Return Value

-1: error 

0: success 

# GUI Access

Shift+F9 

# 7.10 JavaScript Classes

This section provides a quick reference on Ozones build-in JavaScript classes that are provided for the development of JavaScript plugins. 

# 7.10.1 Threads Class

The Threads class supports the implementation of RTOS-awareness plugins by providing methods that control and edit the RTOS Window (see RTOS Window on page 151). Methods of the Threads class that do not specify a table name parameter target the “active” table of the RTOS Window. The active table is usually the table that has been added last. The active table can be switched via methods Threads.newqueue, Threads.setColumns2 and Threads.add2. 

# 7.10.1.1 Threads.add

Appends a data row to the active table of the RTOS Window. 

# Prototype

void Threads.add (s1,…,sN,x); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>s1,...,sN</td><td>Text to be inserted into columns 0 to n</td></tr><tr><td>x</td><td>a generic parameter described below</td></tr></table>

# Additional Description

The last parameter is either: 

• an integer value that identifies the task, usually the address of the task’s control block. 

an unsigned integer array containing the register values of the task. The array must be sorted according to the logical register indexes as defined by the ELF-DWARF ABI. 

The first option should be preferred since it defers the readout of the task registers until the task is activated within the RTOS Window (see method getregs on page 240). 

The special task identifier value undefined indicates to the debugger that the task registers are the current CPU registers. In this case, the debugger does not need to execute method getregs. 

# 7.10.1.2 Threads.add2

Appends a data row to a specific table of the RTOS Window. 

# Prototype

void Threads.add2 (sTable,s1,…,sN); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sTable</td><td>Table name</td></tr><tr><td>s1,...,sN</td><td>Text to be inserted into columns 0 to n</td></tr></table>

# Additional Description

When the specified table does not exist, it is added implicitly. The specified table becomes the active table of the RTOS Window. 

# 7.10.1.3 Threads.clear

Removes all rows from all tables of the RTOS Window. Table columns remain unchanged. 

# Prototype

void Threads.clear (void); 

# 7.10.1.4 Threads.newqueue

Appends a table to the RTOS Window. 

# Prototype

void Threads.newqueue (sTable); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sTable</td><td>Table name</td></tr></table>

# Additional Description

The specified table becomes the active table of the RTOS Window. The task list is required to be added as the first table of the RTOS Window. 

# 7.10.1.5 Threads.shown

Indicates if a RTOS Window table is currently visible. 

# Prototype

int Threads.shown (sTable); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sTable</td><td>Table name</td></tr></table>

0: table is not shown 

1: table is shown 

# 7.10.1.6 Threads.setColumns

Sets the column titles of the active table of the RTOS Window. 

# Prototype

void Threads.setColumns (s1,…,sN); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>s1,...,sN</td><td>Column titles</td></tr></table>

# Additional Description

When no table has been added to the RTOS Window before this method is executed, a default table will be added. The default table can be accessed via the table name “Default”. 

# 7.10.1.7 Threads.setColumns2

Sets the column titles of a RTOS Window table. 

# Prototype

void Threads.setColumns2 (sTable, s1,…,sN); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sTable</td><td>Table name</td></tr><tr><td>s1,...,sN</td><td>Column titles</td></tr></table>

# Additional Description

When the RTOS Window does not contain a table of the given name, a new table is added to the window and its columns are set. 

The specified table becomes the active table of the RTOS Window. 

# 7.10.1.8 Threads.setColor

Assigns a task list highlighting scheme to the RTOS Window. 

# Prototype

void Threads.setColor (sTitle, sReady, sExecuting, sWaiting); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sTitle</td><td>Title of the table column that displays the task status</td></tr><tr><td>sReady</td><td>Display text for task status “ready”</td></tr><tr><td>sExecuting</td><td>Display text for task status “executing”</td></tr><tr><td>sWaiting</td><td>Display text for task status “waiting”</td></tr></table>

# Additional Description

• the task whose status text matches “sExecuting” will be highlighted in green. 

• all tasks whose status text match “sReady” will be highlighted in light green. 

• all tasks whose status text match “sWaiting” will be highlighted in light red. 

# 7.10.1.9 Threads.setSortByNumber

Specifies that a particular table column should be sorted numerically rather than alphabetically. 

# Prototype

void Threads.setSortByNumber (sColTitle); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sColTitle</td><td>Column title</td></tr></table>

# Additional Description

The method acts upon the active table of the RTOS Window. 

# 7.10.2 Debug Class

The Debug class provides methods that expose debugger functionality to JavaScript plugins. 

# 7.10.2.1 Debug.enableOverrideInst

Allows a disassembly plugin to override the disassembly of a known instruction. This command must be executed from script function init. 

# Prototype

int Debug.enableOverrideInst (aInst, aMask); 

<table><tr><td>Argument</td><td>Type</td><td>Meaning</td></tr><tr><td>aInst</td><td>byte array</td><td>Instruction data bytes</td></tr><tr><td>aMask</td><td>byte array</td><td>Instruction bits significant for matching. This argument must have the same byte size as argument Encoding. The argu-ment effectively enables users to override multiple instructions at once. This is commonly desirable when overriding all instructions of a particular type.</td></tr></table>

# Return Value

Success: 0 

Failed: -1 

# 7.10.2.2 Debug.evaluate

Evaluates a C-style symbol expression. 

# Prototype

object Debug.evaluate (sExpression); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>sExpression</td><td>Ozone expression (see Working With Expressions on page 205)</td></tr></table>

# Return Value

Success: JavaScript object corresponding to the evaluated expression Failed: value undefined 

# Additional Description

When the input expression evaluates to a complex-type symbol, a JavaScript object is returned that exactly mirrors this symbol. The member tree of the returned object is fully initialized but pointer members cannot be dereferenced. 

# Example

```javascript
var Global = Debug.evaluate("*(OS_GLOBAL_STRUCT*)0x20002000");
var Count = Global.Counters.Cnt; 
```

# 7.10.2.3 Debug.getSymbol

Returns the name of the symbol at or preceding the input address. Ozone only considers symbols of variable, constant, function and assembly label type for the return value. 

# Prototype

string Debug.getSymbol (U64 Address); 

# Return Value

Success: 0 Failed: -1 

# 7.10.3 TargetInterface Class

The TargetInterface class provides methods that access target memory and registers. 

# 7.10.3.1 TargetInterface.findByte

Searches a memory block for a particular byte value. 

# Prototype

int TargetInterface.findByte (Addr,Size,Value); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Addr</td><td>Base address of the memory block to search</td></tr><tr><td>Size</td><td>Size of the memory block to search</td></tr><tr><td>Value</td><td>Byte value to search</td></tr></table>

# Return Value

≥0: byte offset of the matching byte 

-1: no match found 

# 7.10.3.2 TargetInterface.findNotByte

Searches a memory block for the first byte not matching a particular value. 

# Prototype

int TargetInterface.findNotByte (Addr,Size,Value); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Addr</td><td>Base address of the memory block to search</td></tr><tr><td>Size</td><td>Size of the memory block to search</td></tr><tr><td>Value</td><td>Match value</td></tr></table>

# Return Value

≥0: byte offset of the first byte not matching “Value” 

-1: not found, i.e. all bytes match “Value” 

# 7.10.3.3 TargetInterface.peekBytes

Returns target memory data. 

# Prototype

Array TargetInterface.peekBytes (Addr,Size); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Addr</td><td>Base address to read from</td></tr><tr><td>Size</td><td>Number of bytes to read</td></tr></table>

# Return Value

Success: memory data (as byte array) 

Failed: value undefined 

# Additional Description

This method returns the target memory content residing at the specified address. The amount of data is specified by the paramter Size and is an upper limit. In case the specified address range is at least partially not readable the memory content is returned only up to but not including the first non-readable address. This implies that a shorter byte array than requested may be returned. 

# 7.10.3.4 TargetInterface.peekWord

Returns a word from target memory. 

# Prototype

unsigned int TargetInterface.peekWord (Addr); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Addr</td><td>Memory address</td></tr></table>

# Return Value

Success: data word 

Failed: value undefined 

# 7.10.3.5 TargetInterface.pokeWord

Writes a word to target memory. 

# Prototype

unsigned void TargetInterface.pokeWord (Addr, Value); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Addr</td><td>Memory address</td></tr><tr><td>Value</td><td>Value to be written</td></tr></table>

# 7.10.3.6 TargetInterface.getRegister

Returns the content of a register. 

# Prototype

unsigned int TargetInterface.getRegister (Reg); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Reg</td><td>Register name</td></tr></table>

# Return Value

Success: register content 

Failed: value undefined 

# 7.10.3.7 TargetInterface.setRegister

Sets the value of a register. 

# Prototype

unsigned void TargetInterface.setRegister (Reg, Value); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Reg</td><td>Register name</td></tr><tr><td>Value</td><td>New register value</td></tr></table>

# 7.10.3.8 TargetInterface.message

Logs a message to the Console Window (see Console Window on page 111). 

# Prototype

void TargetInterface.message (Text); 

<table><tr><td>Argument</td><td>Meaning</td></tr><tr><td>Text</td><td>Text to be written to the console window</td></tr></table>

# Chapter 8

# Support

# How to Report Bugs

Users are kindly asked to include as much as possible of the following information in Ozone bug reports (in order of importance): 

Ozone version number 

• A detailed description of the problem 

• A minidump in the case of a crash (see Minidumps on page 289) 

A visual studio core dump file (.dmp) in case of a crash or freeze on Windows or a GDB core dump file (.core) in case of a crash or freeze on Linux 

An Ozone application log of the faulting session (for this, start Ozone with arguments "-logfile <filepath>" and "–loginterval 0") 

Information about the target hardware (processor, board, etc.) 

• The debug probe model employed (e.g. J-Trace PRO Cortex-M V2) 

• The operating system and OS version of the Host PC 

Users without a support agreement with SEGGER are kindly asked to report bugs at the general room of SEGGER’s forum . 

Users which are entitled to support should use the contact information below. 

# Contact Information

SEGGER Microcontroller GmbH 

Ecolab-Allee 5 

D-40789 Monheim am Rhein 

Germany 

Tel. +49 2173-99312-0 

Fax. +49 2173-99312-28 

E-mail: support@segger.com 

Internet: www.segger.com 

# Chapter 9

# Glossary

This chapter explains the meanings of key terms and abbreviations used throughout this manual. 

# Big-endian

Memory organization where the least significant byte of a word is at a higher address than the most significant byte. See Little-endian. 

# BMA

Background Memory Access. Targets featuring BMA support memory accesses while the CPU is running. 

# Command Prompt

The console window’s command input field. 

# Debuggee

Same as Program. 

# Debugger

Ozone. 

# Device

The Microcontroller on which the debuggee is running. 

# Halfword

A 16-bit unit of information. 

# Host

The PC that hosts and executes Ozone. 

# HSS

High Speed Sampling. A feature of J-Link/J-Trace which enables high speed data readout of individual target memory locations. 

# ID

Identifier. 

# Joint Test Action Group (JTAG)

The name of the standards group which created the IEEE 1149.1 specification. 

# Little-endian

Memory organization where the least significant byte of a word is at a lower address than the most significant byte. See also Big-endian. 

# MCU

Microcontroller Unit. A small computer on a single integrated circuit containing a processor core, memory, and programmable input/output peripherals. 

# J-Link OB

A J-Link debug probe that is integrated into the target (“on-board”). 

# PC

Program Counter. The program counter is the address of the machine instruction that is executed next. 

# Processor Core

The part of a microprocessor that reads instructions from memory and executes them, including the instruction fetch unit, arithmetic and logic unit, and the register bank. It excludes optional coprocessors, caches, and the memory management unit. 

# Program

Application program that is being debugged and that is running on the target device. 

# RTOS

Real Time Operating System; an operating system employed within an embedded system. 

# SVD

System View Description, a standard by Keil for describing the register layout of an MCU. 

# System Register

A special-purpose CPU register that controls or monitors advanced core functions, usually memory-mapped and accessible via dedicated machine instructions. 

# Peripheral Register

A memory-mapped special function register (SFR) provided by a peripheral hardware unit of the MCU/SoC. 

# Target

Same as Device. Sometimes also referred to as “Target Device”. 

# Target Application

Same as Program. 

# User Action

A particular operation of Ozone that can be triggered via the user interface or programmatically from a script function. 

# Window

Short for debug information window. 

# Word

A 32-bit unit of information. Contents are taken as being an unsigned integer unless otherwise stated. 