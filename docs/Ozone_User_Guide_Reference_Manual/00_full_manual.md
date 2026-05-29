# Ozone

# User Guide & Reference Manual

Document: UM08025 

Software Version: 3.40 

Revision: 6 

Date: April 30, 2026 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0001_Date_April_30,_2026_71844c92.jpg)


A product of SEGGER Microcontroller GmbH 

www.segger.com 

# Disclaimer

The information written in this document is assumed to be accurate without guarantee. The information in this manual is subject to change for functional or performance improvements without notice. SEGGER Microcontroller GmbH (SEGGER) assumes no responsibility for any errors or omissions in this document. SEGGER disclaims any warranties or conditions, express, implied or statutory for the fitness of the product for a particular purpose. It is your sole responsibility to evaluate the fitness of the product for any specific use. 

# Copyright notice

You may not extract portions of this manual or modify the PDF file in any way without the prior written permission of SEGGER. The software described in this document is furnished under a license and may only be used or copied in accordance with the terms of such a license. 

© 2013-2026 SEGGER Microcontroller GmbH, Monheim am Rhein / Germany 

# Trademarks

Names mentioned in this manual may be trademarks of their respective companies. 

Brand and product names are trademarks or registered trademarks of their respective holders. 

# Contact address

SEGGER Microcontroller GmbH 

Ecolab-Allee 5 

D-40789 Monheim am Rhein 

Germany 

Tel. +49 2173 99312 0 

Fax. +49 2173 99312 28 

E-mail: support@segger.com 

Internet: www.segger.com 

# Manual versions

This manual describes the current software version. If you find an error in the manual or a problem in the software, please report it to us and we will try to assist you as soon as possible. 

Contact us for further information on topics or functions that are not yet documented. 


Print date: April 30, 2026


<table><tr><td>Manual version</td><td>Revision</td><td>Date</td><td>By</td><td>Description</td></tr><tr><td>3.40</td><td>6</td><td>260430</td><td>AD</td><td>Improved description of constants in Project Script.Added message indicating Zephyr being used w/o respective plugin.Improve description of automatic update in Registers Window.Added export into CSV-file for RTOS Window.Added description of new preference in Terminal Window Settings.</td></tr><tr><td>3.40</td><td>5</td><td>260326</td><td>SB</td><td>Added system variable VAR_ELF_LOW_ADDR.Clarified invalid path resolution in File Path Arguments.</td></tr><tr><td>3.40</td><td>4</td><td>260212</td><td>SB</td><td>Added description of Project.SetSWO.</td></tr><tr><td>3.40</td><td>3</td><td>260129</td><td>AD</td><td>Added RISC-V instruction set extensions Zcmt, Zcmp and Zcb.</td></tr><tr><td>3.40</td><td>2</td><td>251216</td><td>AD</td><td>Added SmartView plugin for uKOS-X.</td></tr><tr><td>3.40</td><td>2</td><td>251120</td><td>AD</td><td>Added GDB server types.</td></tr><tr><td>3.40</td><td>1</td><td>250911</td><td>AD</td><td>Updated Debug Settings Dialog.</td></tr><tr><td>3.40</td><td>0</td><td>250828</td><td>AD</td><td>Removed background memory access emulation (BMA emulation).Updated visibility of some elements in the View Menu.Added GDB Client and Debugging via GDB Server.</td></tr><tr><td>3.38</td><td>7</td><td>250730</td><td>SB</td><td>Removed section DLL Plugins.Marked emulated BMA as deprecated in Data Sampling Window.</td></tr><tr><td>3.38</td><td>6</td><td>250711</td><td>SB</td><td>Added Automation Socket Interface section.</td></tr><tr><td>3.38</td><td>5</td><td>250514</td><td>AD</td><td>Updated section System Variable Identifiers and description of Code Pane in section Timeline Window</td></tr><tr><td>3.38</td><td>4</td><td>250523</td><td>SB</td><td>Added Available RTOS Plugins to RTOS Window, updated related sections.</td></tr><tr><td>3.38</td><td>3</td><td>250410</td><td>AD</td><td>Added command to Semihosting.</td></tr><tr><td>3.38</td><td>2</td><td>250304</td><td>SB</td><td>Fixed identifiers in TargetInterface Class.</td></tr><tr><td>3.38</td><td>1</td><td>241212</td><td>AD</td><td>Added description of Symbol or PC to Stop Target during Startup.Added project script functionOnDebugStartBreakSymReached.</td></tr><tr><td>3.38</td><td>0</td><td>240927</td><td>AD</td><td>Added support for Rust programming language.</td></tr><tr><td>3.36</td><td>1</td><td>240904</td><td>AD</td><td>Reworked handling of escaped quotes.</td></tr><tr><td>3.36</td><td>0</td><td>240822</td><td>AD</td><td>Added description for Interworking with External ApplicationsReworked section Terminal Window, in particular added description of Ansi Escape Sequences</td></tr><tr><td>3.34</td><td>0</td><td>240516</td><td>AD</td><td>Added Instruction Based Call Stack Unwinding to section Call Stack WindowAdded description for Custom ToolbarReworked section Incorporating a Bootloader into Ozone's Startup Sequence</td></tr><tr><td>3.32</td><td>0</td><td>240222</td><td>AD</td><td>Added description for Context Aware SteppingAdded EBREAK instruction for RISC-V semihosting</td></tr><tr><td>3.30c</td><td>3</td><td>231201</td><td>AD</td><td>Added *.asm and *.arm files to list of assembly code filesAdded description of option allowing to download programs into virtual addresses rather than physical addresses (see Target Download Addresses)Fixed numbers in tables in section Errors and WarningsUpdated Trace Settings Dialog</td></tr><tr><td>3.30b</td><td>2</td><td>230915</td><td>AD</td><td>Added description for disassembler flag for Zfinx extension</td></tr><tr><td>3.30a</td><td>1</td><td>230628</td><td>AD</td><td>Add hints that toolbars may be shown/hidden via context menu</td></tr><tr><td>3.30</td><td>0</td><td>230605</td><td>AD</td><td>updated section Memory Dialogupdated section Target Actionsadded target action Target.FillMemoryExupdated section Timeline Window</td></tr><tr><td>3.28</td><td>4</td><td>230328</td><td>AD</td><td>updated section Installation.updated section Timeline Window</td></tr><tr><td>3.28</td><td>3</td><td>230119</td><td>AD</td><td>Added description of Set Offset To Code feature.</td></tr><tr><td>3.28</td><td>2</td><td>221129</td><td>AD</td><td>Updated Find In Files Dialog.Updated Find In Trace Dialog.Updated Quick Find Widget.Added string display limit to Table Window Settings.Added description of semihosting configuration parameter ExitMode in Project.ConfigSemihosting</td></tr><tr><td>3.28</td><td>1</td><td>221102</td><td>AD</td><td>Added notes on breakpoint callback functions not being supported for data breakpoints.</td></tr><tr><td>3.28</td><td>0</td><td>221007</td><td>AD</td><td>Added documentation of SmartView Window and SmartView Plugin-scripts Added documentation for new TargetInterface Class methods.Added description of Project.SetFlashLoaderUpdated section Project Wizard</td></tr><tr><td>3.26</td><td>4</td><td>220912</td><td>AD</td><td>Chapter Directory Macros updated, added macros for date and time.</td></tr><tr><td>3.26</td><td>3</td><td>220707</td><td>AD</td><td>Chapter Terminal Window updatedUpdated context menu description of break point windowAdded command Exec.AddCommandOnOpen</td></tr><tr><td>3.26</td><td>2</td><td>220314</td><td>AD</td><td>Chapter Terminal Window updatedUpdated context menu description of some windows</td></tr><tr><td>3.26</td><td>1</td><td>220125</td><td>AD</td><td>Chapter Elf.GetFileClass added</td></tr><tr><td>3.26</td><td>0</td><td>211129</td><td>AD</td><td>Updated to revision 3.26.Chapter Minidumps updated.Chapter Disassembly Plugin updated.Chapter RTOS Awareness Plugins updated.Chapter Compatibility with Embedded Studio updated.Chapter Event Handler Functions updated.Chapter getInstInfo updated.Updated context menu description in chapter Source Viewer.Updated context menu description in chapter Console Window.</td></tr><tr><td>3.24</td><td>2</td><td>210913</td><td>AD</td><td>Added NuttX to list of supported RTOSes in chapter RTOS Awareness.Chapter TargetInterface.peekBytes updated.</td></tr><tr><td>3.24</td><td>1</td><td>210701</td><td>AD</td><td>Chapter Sampling Frequency updated.Chapter Timeline Window updated.</td></tr><tr><td>3.24</td><td>0</td><td>210617</td><td>AD</td><td>Updated to revision 3.24.</td></tr><tr><td>3.22</td><td>0</td><td>201204</td><td>JD</td><td>Updated to revision 3.22.</td></tr><tr><td>3.20</td><td>1</td><td>200901</td><td>JD</td><td>Updated chapters Appendix and Support.</td></tr><tr><td>3.20</td><td>0</td><td>200518</td><td>JD</td><td>Section Project Load Diagnostics Dialog added.Section Project Files updated.Chapter Graphical User Interface updated.Chapter Debug Information Windows updated.Chapter Debugging With Ozone updated.Chapter Appendix updated.</td></tr><tr><td>3.11</td><td>3</td><td>200326</td><td>JD</td><td>Broken document references fixed.</td></tr><tr><td>3.11</td><td>2</td><td>200320</td><td>JD</td><td>Section Find In Trace Dialog added.Chapter Graphical User Interface updated.Chapter Debug Information Windows updated.Chapter Appendix updated.</td></tr><tr><td>3.11</td><td>1</td><td>200204</td><td>JD</td><td>Chapter Appendix updated.</td></tr><tr><td>3.11</td><td>0</td><td>200203</td><td>JD</td><td>Section Startup Completion Point added.Section Export Actions added.Section Instruction Trace Window updated.Section Registers Window updated.Section Table Windows updated.Chapter Appendix updated.</td></tr><tr><td>3.10</td><td>0</td><td>191206</td><td>JD</td><td>Chapter Scripting Interface updated.Chapter Appendix updated.Multiple images updated.Multiple text improvements.</td></tr><tr><td>2.71</td><td>1</td><td>191029</td><td>JD</td><td>Chapter Disassembly Plugin added.Chapter Disassembly Window updated.Chapter Timeline Window rewritten.Chapter Appendix updated.Chapter Data Graph Window renamed Data Sampling Window.Chapter Power Graph Window renamed Power Sampling Window.</td></tr><tr><td>2.71</td><td>0</td><td>191007</td><td>JD</td><td>Chapter Appendix updated.</td></tr><tr><td>2.70</td><td>1</td><td>190923</td><td>JD</td><td>Section Register Initialization updated.</td></tr><tr><td>2.70</td><td>0</td><td>190830</td><td>JD</td><td>Section Quick Watch Dialog added.Section Project File updated.Section Project Script updated.Chapter Appendix updated.</td></tr><tr><td>2.63</td><td>2</td><td>190819</td><td>JD</td><td>Section Semihosting added.Section Semihosting Settings Dialog added.Chapter Appendix updated.</td></tr><tr><td>2.63</td><td>1</td><td>190808</td><td>JD</td><td>Section J-Link Control Panel removed.Chapter Appendix updated.</td></tr><tr><td>2.63</td><td>0</td><td>190718</td><td>JD</td><td>Section Debug Snapshots added.Section Snapshot Programming added.Section Snapshot Dialog added.Section Minidumps added.Chapter Debug Information Windows updated.Chapter Graphical User Interface updated.Chapter Appendix updated.</td></tr><tr><td>2.62</td><td>1</td><td>190409</td><td>JD</td><td>Section Appendix updated.</td></tr><tr><td>2.62</td><td>0</td><td>190405</td><td>JD</td><td>Section RTOS Window added.Section RTOS Awareness Plugin added.Section JavaScript Classes added.Section Quick Find Widget added.Section Features of Ozone updated.Section Timeline Window updated.Section Project Files updated.Section Working With Expressions updated.Section Find Dialog renamed Find In Files Dialog Chapter Appendix updated.Contact information updated.</td></tr><tr><td>2.61</td><td>1</td><td>181207</td><td>JD</td><td>Renamed user action category "View" to "Show".Section File Path Resolution Sequence updated.Chapter Appendix updated.</td></tr><tr><td>2.61</td><td>0</td><td>181026</td><td>JD</td><td>Version number updated.</td></tr><tr><td>2.60</td><td>2</td><td>181023</td><td>JD</td><td>Moved Section Expressions to Chapter Debugging With Ozone.Moved Section File Path Resolution to Chapter Debugging With Ozone.Chapter Appendix updated.</td></tr><tr><td>2.60</td><td>1</td><td>181019</td><td>JD</td><td>Chapter Appendix updated.</td></tr><tr><td>2.60</td><td>0</td><td>181008</td><td>JD</td><td>Section Instruction Trace Export Dialog added.Chapter Appendix updated.</td></tr><tr><td>2.57</td><td>4</td><td>180830</td><td>JD</td><td>Chapter Appendix updated.</td></tr><tr><td>2.57</td><td>3</td><td>180830</td><td>JD</td><td>Section Setting Up Trace added.Section Power Graph Window added.Section J-Link Control Panel added.Section Data Breakpoints added.Chapter Debugging With Ozone restructured.Section Timeline Window updated.Section Instruction Trace Window updated.Section Call Stack Window updated.Section Data Graph Window updated.Section Trace Settings Dialog updated.Section File Path Resolution Sequence updated.Section Features of Ozone updated.Section View Menu updated.Chapter Appendix updated.</td></tr><tr><td>2.57</td><td>2</td><td>180711</td><td>JD</td><td>Section Trace Settings Dialog updated.Chapter Appendix updated.</td></tr><tr><td>2.57</td><td>1</td><td>180227</td><td>JD</td><td>Section Trace Cache renamed to Setting Up The Instruction Cache.Section Trace.ExportCSV added.Section Errors and Warnings added.</td></tr><tr><td>2.57</td><td>0</td><td>180227</td><td>JD</td><td>Section Selective Tracing added.Section Environment Variables added.Section Working With Expressions updated.Chapter Appendix updated.The user manual was ported to emDoc.</td></tr><tr><td>2.56</td><td>1</td><td>180227</td><td>JD</td><td>Section Downloading Program Files added.Section Register Initialization added.Section Incorporating a Bootloader into Ozone's Startup Sequence added.Chapter Appendix updated.</td></tr><tr><td>2.56</td><td>0</td><td>180214</td><td>JD</td><td>Removed suffix "Co KG" from the company name.Section Memory Window updated.Section Tools Menu updated.</td></tr><tr><td>2.55</td><td>1</td><td>180129</td><td>JD</td><td>Added a new user action category Tools Actions.Updated the description of user action Script.Exec.</td></tr><tr><td>2.55</td><td>0</td><td>180122</td><td>JD</td><td>Section Supported Target Devices updated.Section Target Support Plugins added.Documented breakpoint callback functions.Section Action Tables updated.</td></tr><tr><td>2.54</td><td>0</td><td>171205</td><td>JD</td><td>Section Memory Usage Window updated.</td></tr><tr><td>2.53</td><td>1</td><td>171121</td><td>JD</td><td>Section Memory Usage Window added.</td></tr><tr><td>2.53</td><td>0</td><td>171113</td><td>JD</td><td>Section File.OpenRecent added.Section Type Casts added.Section Supported Target Devices updated.Section System Register Descriptor updated.</td></tr><tr><td>2.52</td><td>1</td><td>171029</td><td>JD</td><td>Improved the layout and readability of multiple sections.</td></tr><tr><td>2.52</td><td>0</td><td>171022</td><td>JD</td><td>Chapter Appendix updated.Section Newline Formats added.Section Code Profile Export Formats added.Section Memory Window updated.Section Terminal Window updated.</td></tr><tr><td>2.50</td><td>1</td><td>170918</td><td>JD</td><td>Section Supported Programming Languages added.</td></tr><tr><td>2.50</td><td>0</td><td>170911</td><td>JD</td><td>Updated the version number to 2.50.</td></tr><tr><td>2.47</td><td>0</td><td>170905</td><td>JD</td><td>Sections 4.1.12, 7.8.9.9 added.Sections 1.2, 3.9.7, 3.11.10, 4.7.13, 5.13.1.1, 7.3.1, 7.7.13 updated.Sections 3.11.11, 7.7.2, 7.8.2.3 removed.</td></tr><tr><td>2.46</td><td>0</td><td>170817</td><td>JD</td><td>Updated the version number to 2.46</td></tr><tr><td>2.45</td><td>1</td><td>170810</td><td>JD</td><td>Section Command Line Arguments updated.</td></tr><tr><td>2.45</td><td>0</td><td>170808</td><td>JD</td><td>Section Trace Cache added.Section Filter Bar added.</td></tr><tr><td>2.44</td><td>0</td><td>170712</td><td>JD</td><td>Section Command Line Arguments added.Section User Files added.Chapter Appendix updated.</td></tr><tr><td>2.42</td><td>0</td><td>170621</td><td>JD</td><td>Updated multiple figures and sections.</td></tr><tr><td>2.40</td><td>0</td><td>170515</td><td>JD</td><td>Updated multiple figures and sections.</td></tr><tr><td>2.32</td><td>0</td><td>170410</td><td>JD</td><td>Corrected spelling errors.Section Call Frames updated.Chapter Appendix updated.</td></tr><tr><td>2.31</td><td>0</td><td>170404</td><td>JD</td><td>Section Timeline Window added.Section Project.RelocateSymbols added.</td></tr><tr><td>2.30</td><td>0</td><td>170313</td><td>JD</td><td>Updated the version number to 2.30.</td></tr><tr><td>2.29</td><td>1</td><td>170306</td><td>JD</td><td>Added system variable VAR_TRACE_PORT_WIDTH.</td></tr><tr><td>2.29</td><td>0</td><td>170129</td><td>JD</td><td>Section Call Graph Window added.</td></tr><tr><td>2.22</td><td>3</td><td>170118</td><td>JD</td><td>Section Project.AddRootPath updated.</td></tr><tr><td>2.22</td><td>2</td><td>161123</td><td>JD</td><td>Section Advanced Program Analysis And Optimization Hints added.</td></tr><tr><td>2.22</td><td>1</td><td>161111</td><td>JD</td><td>Section Data Graph Settings Dialog added.Section User Actions updated.</td></tr><tr><td>2.22</td><td>0</td><td>161031</td><td>JD</td><td>Updated the version number to 2.22.</td></tr><tr><td>2.20</td><td>1</td><td>160928</td><td>JD</td><td>Section Project.SetJLinkLogFile added.</td></tr><tr><td>2.20</td><td>0</td><td>160915</td><td>JD</td><td>Updated the version number to 2.20.</td></tr><tr><td>2.18</td><td>0</td><td>160802</td><td>JD</td><td>Section Data Graph Window updated.</td></tr><tr><td>2.17</td><td>6</td><td>160718</td><td>JD</td><td>Renamed "User Guide" to "User Manual".</td></tr><tr><td>2.17</td><td>5</td><td>160623</td><td>JD</td><td>Correct spelling errors.</td></tr><tr><td>2.17</td><td>4</td><td>160622</td><td>JD</td><td>Integrated documentation about editable data breakpoints.Updated all content menu graphics and hotkey descriptions.Removed obsolete user actions.</td></tr><tr><td>2.17</td><td>3</td><td>160616</td><td>JD</td><td>Removed obsolete user actions.</td></tr><tr><td>2.17</td><td>2</td><td>160613</td><td>JD</td><td>Fixed spelling and grammatical errors.</td></tr><tr><td>2.17</td><td>1</td><td>160606</td><td>JD</td><td>Section System Register Descriptor added.</td></tr><tr><td>2.17</td><td>0</td><td>160520</td><td>JD</td><td>Section Data Graph Window added.Section Working With Expressions updated.</td></tr><tr><td>2.15</td><td>1</td><td>160427</td><td>JD</td><td>Section Live Watches added.Section Working With Expressions added.</td></tr><tr><td>2.15</td><td>0</td><td>160324</td><td>JD</td><td>Changed the product name to "Ozone - the J-Link Debugger".</td></tr><tr><td>2.12</td><td>2</td><td>160225</td><td>JD</td><td>Moved sections.</td></tr><tr><td>2.12</td><td>1</td><td>160215</td><td>JD</td><td>Section File Path Resolution Sequence added.Section Hardware Requirements updated.</td></tr><tr><td>2.12</td><td>0</td><td>160122</td><td>JD</td><td>Section Code Profile Window added.Section Instruction Trace Window updated.Section Watched Data Window updated.Section Source Viewer updated.</td></tr><tr><td>2.10</td><td>2</td><td>160115</td><td>JD</td><td>Fixed a typo in section Target Actions.</td></tr><tr><td>2.10</td><td>1</td><td>151208</td><td>JD</td><td>Section Directory Macros added.</td></tr><tr><td>2.10</td><td>0</td><td>151203</td><td>JD</td><td>Update the version number to 2.10.</td></tr><tr><td>1.79</td><td>0</td><td>151118</td><td>JD</td><td>Section Conditional Breakpoints added.Section Big Endian Support added.</td></tr><tr><td>1.72</td><td>0</td><td>150505</td><td>JD</td><td>Original version.</td></tr></table>

# About this document

# Assumptions

This document assumes that you already have a solid knowledge of the following: 

• The software tools used for building your application (assembler, linker, C compiler). 

• The C programming language. 

• The target processor. 

DOS command line. 

If you feel that your knowledge of C is not sufficient, we recommend The C Programming Language by Kernighan and Ritchie (ISBN 0–13–1103628), which describes the standard in C programming and, in newer editions, also covers the ANSI C standard. 

# How to use this manual

This manual explains all the functions and macros that the product offers. It assumes you have a working knowledge of the C language. Knowledge of assembly programming is not required. 

# Typographic conventions for syntax

This manual uses the following typographic conventions: 

<table><tr><td>Style</td><td>Used for</td></tr><tr><td>Body</td><td>Body text.</td></tr><tr><td>Keyword</td><td>Text that you enter at the command prompt or that appears on the display (that is system functions, file- or pathnames).</td></tr><tr><td>Parameter</td><td>Parameters in API functions.</td></tr><tr><td>Sample</td><td>Sample code in program examples.</td></tr><tr><td>Sample comment</td><td>Comments in program examples.</td></tr><tr><td>Reference</td><td>Reference to chapters, sections, tables and figures or other documents.</td></tr><tr><td>GUIElement</td><td>Buttons, dialog boxes, menu names, menu commands.</td></tr><tr><td>Emphasis</td><td>Very important sections.</td></tr></table>

# Table of contents

# 1 Introduction . .22

1.1 What is Ozone? . 23 

1.2 Features of Ozone . 24 

1.2.1 Fully Customizable User Interface .... 24 

1.2.2 Scripting Interface .... .24 

1.2.3 RTOS Awareness 24 

1.2.4 Code Profiling ... . 24 

1.2.5 Power Profiling .24 

1.2.6 Symbol Trace .24 

1.2.7 Instruction Trace 24 

1.2.8 Unlimited Flash Breakpoints 24 

1.2.9 Wide Range of Supported File Formats . .24 

1.2.10 Peripheral and System Register Support ... . 25 

1.2.11 Extensive Printf-Support .. .25 

1.2.12 Snapshots . 25 

1.2.13 Custom Instruction Support .. . 25 

1.2.14 Instruction Set Simulation . . 25 

1.2.15 SmartView .25 

1.2.16 GDB Client 25 

1.3 Requirements ... 26 

1.4 Supported Operating Systems 27 

1.5 Supported Target Devices 28 

1.5.1 ARM 28 

1.5.2 RISC-V 28 

1.5.3 Target Support Plugins ... .28 

1.6 Supported Debug Interfaces . 29 

1.7 Supported Programming Languages . 30 

# 2 Getting Started .31

2.1 Installation ... . 32 

2.1.1 Installation on Windows .... .32 

2.1.2 Uninstallation on Windows ..32 

2.1.3 Installation on Linux ... .32 

2.1.4 Uninstallation on Linux ... . 33 

2.1.5 Installation on macOS . 33 

2.1.6 Uninstallation on macOS . 34 

2.2 Using Ozone for the first time . 35 

2.2.1 Project Wizard .... . 35 

2.2.2 Starting the Debug Session .41 

# 3 Graphical User Interface .. . 42

# 3.1 User Actions ... .. 43

3.1.1 Action Tables 43 

3.1.2 Executing User Actions . 43 

3.1.3 Dialog Actions ..43 

# 3.2 Main Window .44

# 3.3 Menu Bar .. . 45

3.3.1 File Menu .. . 45 

3.3.2 View Menu ... . 46 

3.3.3 Find Menu . 46 

3.3.4 Debug Menu .47 

3.3.5 Tools Menu .47 

3.3.6 Window Menu .. 48 

3.3.7 Help Menu .... ..48 

# 3.4 Toolbars . 50

3.4.1 Showing and Hiding Toolbars .50 

3.4.2 Arranging Toolbars 50 

3.4.3 Docking and Undocking Toolbars ..... . 50 

3.4.4 Custom Toolbar .... .50 

# 3.5 Status Bar ... .51

3.5.1 Status Message ... .51 

3.5.2 Window Context Information . 51 

3.5.3 Connection State ..... .51 

# 3.6 Debug Information Windows . .52

3.6.1 Context Menu 52 

3.6.2 Standard Shortcuts ..... 52 

3.6.3 Window Layout ... 52 

3.6.4 Code Windows ... . 52 

3.6.5 Table Windows .52 

# 3.7 Code Windows . 53

3.7.1 Program Execution Point . . 53 

3.7.2 Code Line Highlighting .... . 53 

3.7.3 Breakpoints . 54 

3.7.4 Code Profile Information . 55 

3.7.5 Text Cursor Navigation Shortcuts . 56 

# 3.8 Table Windows .58

3.8.1 Member Rows 58 

3.8.2 Column Header ..... .58 

3.8.3 Display Format ... 58 

3.8.4 Filter and Total Value Bars . 59 

3.8.5 CSV Export ... 59 

3.8.6 Change Level Highlighting . 59 

3.8.7 Letter Key Navigation 60 

3.8.8 Table Window Preferences 60 

# 3.9 Window Layout . . 61

3.9.1 Opening and Closing Windows 61 

3.9.2 Undocking Windows ..61 

3.9.3 Docking and Stacking Windows . ..61 

# 3.10 Change Level Highlighting . 62

# 3.11 Dialogs ..63

3.11.1 Breakpoint Properties Dialog .63 

3.11.2 Code Profile Export Dialog .65 

3.11.3 Data Breakpoint Dialog 67 

3.11.4 Debug Settings Dialog 68 

3.11.5 Disassembly Export Dialog 69 

3.11.6 Find In Files Dialog .... .71 

3.11.7 Find In Trace Dialog 73 

3.11.8 Memory Dialog .75 

3.11.9 Instruction Trace Export Dialog 77 

3.11.10 Project Load Diagnostics Dialog . 78 

3.11.11 Snapshot Dialog . 79 

3.11.12 Semihosting Settings Dialog ..82 

3.11.13 System Variable Editor .. .. 83 

3.11.14 Trace Settings Dialog 84 

3.11.15 User Preference Dialog ... .. 86 

3.11.16 Quick Find Widget . 92 

3.11.17 Quick Watch Dialog .94 

# 4 Debug Information Windows . .95

# 4.1 Breakpoints/Tracepoints Window ... . 96

4.1.1 Breakpoint Properties 96 

4.1.2 Breakpoint Dialog .96 

4.1.3 Derived Breakpoints 97 

4.1.4 Vector Catches .97 

4.1.5 Context Menu ..... .. 97 

4.1.6 Editing Breakpoints and Vector Catches Programmatically ..... .. 98 

4.1.7 Table Window . . 98 

# 4.2 Call Graph Window .... .99

4.2.1 Overview .99 

4.2.2 Setup 99 

4.2.3 Table Columns . . 99 

4.2.4 Uncertain Values .... . 100 

4.2.5 Recursive Call Paths .... .. 100 

4.2.6 Function Pointer Calls ... .. 100 

4.2.7 Table Window .. 100 

4.2.8 Context Menu .... . 100 

4.2.9 Call Graph Window Preferences . .. 101 

# 4.3 Call Stack Window ..102

4.3.1 Overview ..102 

4.3.2 Table Columns . 102 

4.3.3 Call Site Parameter Values .... .102 

4.3.4 Instruction Based Call Stack Unwinding ..103 

4.3.5 Unwinding Stop Reasons ... . 103 

4.3.6 Active Call Frame . . 104 

4.3.7 Context Menu .... . 104 

4.3.8 Settings .. .. 104 

4.3.9 Table Window . 105 

# 4.4 Code Profile Window ..... ... 106

4.4.1 Setup ..106 

4.4.2 Overview .. 106 

4.4.3 Code Coverage . ..106 

4.4.4 Program Load ... . 107 

4.4.5 Execution Counters ..108 

4.4.6 Filters 108 

4.4.7 Context Menu .... . 109 

4.4.8 User Preference Settings ..... .. 110 

4.4.9 Selective Tracing ...... . 110 

4.4.10 Table Window ..110 

# 4.5 Console Window ... ..111

4.5.1 Command Prompt ..... ... 111 

4.5.2 Message Types ..111 

4.5.3 Message Colors .. .. 112 

4.5.4 Context Menu .. . 112 

4.5.5 Command Help ... . 112 

4.5.6 Console Window Preferences ... ..113 

# 4.6 Data Sampling Window . 114

4.6.1 Hardware Requirements .. . 114 

4.6.2 Sampling Frequency ... . 114 

4.6.3 Data Limit 114 

4.6.4 Window Layout . 114 

4.6.5 Setup View ... ..114 

4.6.6 Samples View . 116 

4.6.7 Timeline . 116 

4.6.8 Data Sampling Window Preferences ... 116 

# 4.7 Disassembly Window . .. . 117

4.7.1 Assembly Code . 117 

4.7.2 Execution Counters .. ..117 

4.7.3 Key Bindings .117 

4.7.4 Context Menu . 118 

4.7.5 Disassembly Plugin . .. 119 

4.7.6 Offline Disassembly . 120 

4.7.7 Code Window . ..120 

4.7.8 Disassembler Options . ..120 

4.7.9 Appearance Settings ... 120 

# 4.8 Find Results Window ... .121

4.8.1 Find Result Tabs ..121 

4.8.2 Supported Text Search Locations ..121 

4.8.3 Match Highlighting ..121 

4.8.4 Context Menu . 121 

# 4.9 Functions Window ... . 123

4.9.1 Function Properties ... .. 123 

4.9.2 Inline Expanded Functions . ..123 

4.9.3 Context Menu . 124 

4.9.4 Breakpoint Indicators ..124 

4.9.5 Function Display Names . . 124 

4.9.6 Table Window . 125 

# 4.10 Global Data Window 126

4.10.1 Table Window ..126 

4.10.2 Data Breakpoint Indicator ... ..126 

4.10.3 Context Menu .... .126 

# 4.11 Instruction Trace Window 128

4.11.1 Setup .. 128 

4.11.2 Instruction Row . 128 

4.11.3 Instruction Stack . 128 

4.11.4 Trace Blocks ..128 

4.11.5 Call Frames .129 

4.11.6 Backtrace Highlighting ..129 

4.11.7 Text Search 129 

4.11.8 Key Bindings ..130 

4.11.9 Context Menu . .130 

4.11.10 Instruction Trace Window Preferences ..131 

4.11.11 Selective Tracing ..131 

4.11.12 Limitations . 131 

# 4.12 Local Data Window .. 132

4.12.1 Overview . . 132 

4.12.2 Auto Mode . .. 132 

4.12.3 Data Breakpoint Indicator ..... ..132 

4.12.4 Context Menu ..132 

4.12.5 Table Window ..134 

# 4.13 Memory Window ... ..135

4.13.1 Window Layout ..135 

4.13.2 Base Address . 135 

4.13.3 Drag & Drop ... . 136 

4.13.4 Toolbar . .. 136 

4.13.5 Memory Dialog .. 137 

4.13.6 Change Level Highlighting ..137 

4.13.7 Periodic Update .. 137 

4.13.8 User Input .. 137 

4.13.9 Copy and Paste 137 

4.13.10 Context Menu .. ..137 

4.13.11 Multiple Instances .. 138 

4.14 Memory Usage Window .... .. 139 

4.14.1 Window Layout .... .139 

4.14.2 Setup ..140 

4.14.3 Interaction ..140 

4.14.4 Context Menu . ..141 

4.15 SmartView Window ..... ... 143 

4.15.1 SmartView Plugin Concept .. 143 

4.15.2 Selecting Pages . .. 144 

4.15.3 Context Menu . ..144 

4.16 Power Sampling Window .... ..145 

4.16.1 Hardware Requirements . 145 

4.16.2 Setup .. 145 

4.16.3 Sampling Frequency ..145 

4.16.4 Data Limit . 146 

4.16.5 Timeline 146 

4.16.6 Context Menu ..146 

4.16.7 Power Sampling Window Preferences .. . 146 

4.17 Registers Window .. 147 

4.17.1 SVD Files ..147 

4.17.2 Register Groups ..148 

4.17.3 Bit Fields .. 148 

4.17.4 Processor Operating Mode . 149 

4.17.5 Register Display . 149 

4.17.6 Context Menu . ..149 

4.17.7 Automatic Updates ..150 

4.17.8 Table Window ..150 

4.17.9 Multiple Instances ..150 

4.18 RTOS Window ... 151 

4.18.1 RTOS Plugin . ... ... 151 

4.18.2 RTOS Informational Views .... .151 

4.18.3 Task Context Activation . 152 

4.18.4 Context Menu . ..152 

4.18.5 Available RTOS Plugins .. 153 

4.19 Source Files Window ... .. 154 

4.19.1 Source File Information .. 154 

4.19.2 Unresolved Source Files ..154 

4.19.3 Context Menu .... ..155 

4.19.4 Table Window ..155 

4.20 Source Viewer ... ..156 

4.20.1 Supported File Types ... ..156 

4.20.2 Execution Counters .. 156 

4.20.3 Opening and Closing Documents .. .. 156 

4.20.4 Editing Documents . ..156 

4.20.5 Document Tab Bar .. .. 156 

4.20.6 Document Header Bar . ..157 

4.20.7 Symbol Tooltips .... ... 157 

4.20.8 Expression Tooltips . 157 

4.20.9 Expandable Source Lines . .. 158 

4.20.10 Key Bindings . 158 

4.20.11 Syntax Highlighting .. 158 

4.20.12 Source Line Numbers ... . 158 

4.20.13 Context Menu . ..158 

4.20.14 Font .... .. 160 

4.20.15 Code Window . . 161 

4.20.16 Source Viewer Preferences .. 161 

4.21 Terminal Window ... .. 162 

4.21.1 Supported IO Techniques ..162 

4.21.2 Terminal Input . .162 

4.21.3 Ansi Escape Sequences . 162 

4.21.4 Logging . 163 

4.21.5 Control Character Handling . . 163 

4.21.6 Terminal Window Limit ..... . 163 

4.21.7 Context Menu .... ..163 

4.21.8 Terminal Window Preferences . ... 164 

4.22 Timeline Window . 165 

4.22.1 Overview ... . 165 

4.22.2 Navigating the Window with the Mouse . .. 166 

4.22.3 Hardware Requirements . 166 

4.22.4 Setup .. 167 

4.22.5 Code Pane . 167 

4.22.6 Sample Cursor .... . 168 

4.22.7 Hover Cursor .. .. 169 

4.22.8 Time Reference Points ... ... 169 

4.22.9 Graph Legends ..... ... 169 

4.22.10 Toolbar . . 170 

4.22.11 Context Menu ... ... 170 

4.22.12 Settings ..173 

4.22.13 Clear Event .... ... 173 

4.22.14 Set Offset To Code ..... ..173 

4.23 Watched Data Window . 176 

4.23.1 Adding Expressions ..176 

4.23.2 Local Variables . 176 

4.23.3 Live Watches . ..176 

4.23.4 Quick Watches .... .. 177 

4.23.5 Context Menu ... ..177 

4.23.6 Multiple Instances ..178 

4.23.7 Table Window .... ..178 

5 Debugging With Ozone ..179 

5.1 Project Files .180 

5.1.1 Project File Example ..... . 180 

5.1.2 Opening Project Files ..... .. 180 

5.1.3 Creating Project Files .... ... 180 

5.1.4 Programmability .... . 180 

5.1.5 Project Settings ... ..180 

5.1.6 Project Load Diagnostics .... .. 181 

5.1.7 User Files .. 181 

5.2 Program Files .183 

5.2.1 Supported Program File Types ..183 

5.2.2 Symbol Information .... ... 183 

5.2.3 Opening Program Files ... .. 183 

5.2.4 Data Encoding ... .. 183 

5.3 Starting the Debug Session ..... ... 184 

5.3.1 Connection Mode .. 184 

5.3.2 Initial Program Operation ..... . 184 

5.3.3 Reprogramming the Startup Sequence ... . 185 

5.4 Register Initialization .... . 186 

5.4.1 Overview ... ... 186 

5.4.2 Register Reset Values .. 186 

5.4.3 Manual Register Initialization .. . 186 

5.4.4 Project-Default Register Initialization .... . 186 

5.5 Startup Completion Point .... ..188 

5.5.1 Specifying the Startup Completion Point ... ..188 

Symbol or PC to Stop Target during Startup ..... . 189 

5.6.1 Specifying the Symbol or PC to Stop Target during Startup ....... . 189 

Debugging Controls . 190 

5.7.1 Reset 190 

5.7.2 Step 190 

5.7.3 Resume ..191 

5.7.4 Halt . .. 191 

5.7.5 Run To ..... .. 191 

5.7.6 Set Next Statement ..191 

5.7.7 Set Next PC . ...191 

5.8 Breakpoints 192 

5.8.1 Source Breakpoints . ..192 

5.8.2 Instruction Breakpoints . 192 

5.8.3 Derived Breakpoints . ..192 

5.8.4 Advanced Breakpoint Properties .. 192 

5.8.5 Permitted Implementation Types . .. 192 

5.8.6 Flash Breakpoints .. 193 

5.8.7 Breakpoint Callback Functions .. 193 

5.8.8 Offline Breakpoint Modification ... .. 193 

5.9 Data Breakpoints .... .194 

5.9.1 Data Breakpoint Attributes . 194 

5.9.2 Editing Data Breakpoints .. 194 

5.10 Program Inspection ..195 

5.10.1 Execution Point .. ..195 

5.10.2 Static Program Entities ..195 

5.10.3 Data Symbols ...195 

5.10.4 Symbol Tooltips . .. 195 

5.10.5 Call Stack . . 196 

5.10.6 Target Registers . 196 

5.10.7 Target Memory ... .. 196 

5.10.8 Inspecting a Running Program . 196 

5.11 Downloading Program Files .. ... 198 

5.11.1 Download Behavior Comparison ..198 

5.11.2 Script Callback Behavior Comparison . ...198 

5.11.3 Avoiding Script Function Recursions .... .. 198 

5.11.4 Downloading Bootloaders . ..199 

5.11.5 Target Download Addresses . . 199 

5.12 Terminal IO ...200 

5.12.1 Real-Time Transfer . ..200 

5.12.2 SWO . 200 

5.12.3 Semihosting .200 

5.13 Semihosting .201 

5.13.1 Supported Architectures . 201 

5.13.2 Enabling Semihosting .201 

5.13.3 Supported Operations ..201 

5.13.4 Input Operations . 202 

5.13.5 Unsafe Operations . 203 

5.13.6 Semihosting Configuration . .. 203 

5.13.7 Starting and Stopping Semihosting . 203 

5.13.8 Generic Semihosting . 203 

5.14 Working With Expressions ..205 

5.14.1 Areas of Application .. 205 

5.14.2 Operands .205 

5.14.3 Operators . 205 

5.14.4 Type Casts .205 

5.15 Locating Missing Source Files .. 207 

5.15.1 Causes for Missing Source Files . ..207 

5.15.2 Missing File Indicators ..207 

5.15.3 File Path Resolution Sequence ... .. 207 

5.15.4 Operating System Specifics ..208 

5.16 Setting Up The Instruction Cache . . 209 

5.17 Setting Up Trace ..210 

5.17.1 Trace Features Overview . ..210 

5.17.2 Target Requirements . 210 

5.17.3 Debug Probe Requirements .. 210 

.. 210 

5.18 Selective Tracing . 212 

5.18.1 Overview . 212 

5.18.2 Hardware Requirements . 212 

5.18.3 Tracepoints . 212 

5.18.4 Scope ..212 

5.19 Advanced Program Analysis And Optimization Hints ..... .. 213 

5.19.1 Program Performance Optimization . .. 213 

5.20 Debug Snapshots . 215 

5.20.1 Use Cases ..215 

5.20.2 Supported Architectures . 215 

5.20.3 Default System Restore ..215 

5.20.4 Advanced System Restore .... ..215 

5.20.5 The Scope of Snapshots .. 216 

5.21 Remote Debugging ... . 217 

5.21.1 Remote Debugging Over LAN .. .. 217 

5.21.2 Remote Debugging Over The Internet .. 217 

5.22 Debugging via GDB Server ... . 219 

5.22.1 Automatically starting GDB Server .. .. 219 

5.22.2 3rd Party Debug Probe Support . ..220 

5.22.3 GDB Remote Protocol Log .... ..220 

5.22.4 GDB server types .. 220 

5.23 Messages And Notifications . 221 

5.23.1 Message Format . 221 

5.23.2 Message Codes ..221 

5.23.3 Logging Sinks . 221 

5.23.4 Debug Console . 221 

5.23.5 Application Logfile . ..221 

5.23.6 Other Logfiles 221 

5.24 File Path Arguments .... .222 

5.25 Other Debugging Activities .... ..223 

5.25.1 Finding Text Occurrences .. 223 

5.25.2 Saving And Loading Memory . .. 223 

5.25.3 Relocating Symbols .223 

5.25.4 Closing the Debug Session .. ..223 

5.25.5 Interworking with External Applications . 223 

6 Scripting Interface . 225 

6.1 Project Script . .226 

6.1.1 Script Language ... . 226 

6.1.2 Script Structure ..226 

6.1.3 Script Functions Overview . . 227 

6.1.4 Event Handler Functions . ..227 

6.1.5 User Functions .... . 228 

6.1.6 Debugger API Functions .... . 228 

6.1.7 Process Replacement Functions . .. 228 

6.1.8 Executing Script Functions . ..231 

6.2 Disassembly Plugin ... .. 232 

6.2.1 Script Language . .. 232 

6.2.2 Loading the Plugin ..232 

6.2.3 Script Functions Overview . . 232 

6.2.4 Debugger API . 232 

6.2.5 Writing the Disassembly Plugin . 233 

6.2.6 The Flags Parameter . ..236 

6.3 RTOS Awareness Plugin ..237 

6.3.1 Script Language . .. 237 

6.3.2 Loading the Plugin ..237 

6.3.3 Script Functions Overview 237 

6.3.4 Debugger API . 237 

6.3.5 Writing the RTOS Plugin . .. 238 

6.3.6 Compatibility with Embedded Studio .. 243 

6.4 SmartView Plugin .... ... 244 

6.4.1 Script Language . 244 

6.4.2 Loading the Plugin . ..244 

6.4.3 Script Functions Overview . 244 

6.4.4 Debugger API . .. 245 

6.4.5 Writing the SmartView Plugin ..245 

6.5 Snapshot Programming .. 255 

6.5.1 Snapshot Commands .. 255 

6.5.2 OnSnapshotSave . 255 

6.5.3 OnSnapshotLoad . 256 

6.6 Incorporating a Bootloader into Ozone's Startup Sequence .. ..259 

6.7 Automation Socket Interface ..262 

7 Appendix .. . 263 

7.1 Value Descriptors . 264 

7.1.1 Frequency Descriptor . .. 264 

7.1.2 Source Code Location Descriptor .... .. 264 

7.1.3 Color Descriptor . . 264 

7.1.4 Font Descriptor .... . 264 

7.1.5 System Register Descriptor . ..265 

7.2 System Constants . . 266 

7.2.1 Host Interfaces . 266 

7.2.2 Target Interfaces ... 266 

7.2.3 Boolean Value Constants .. 266 

7.2.4 Value Display Formats ... ..266 

7.2.5 Memory Access Widths ... ..266 

7.2.6 Access Types . 267 

7.2.7 Connection Modes . 267 

7.2.8 Reset Modes . 267 

7.2.9 Breakpoint Implementation Types ... ..267 

7.2.10 Disassembler Option Flags .. 268 

7.2.11 Trace Sources ..269 

7.2.12 Tracepoint Operation Types .. 269 

7.2.13 Newline Formats . ..269 

7.2.14 Trace Timestamp Formats ..... ..269 

7.2.15 Code Profile Export Options . 270 

7.2.16 Disassembly Export Options ..270 

7.2.17 Session Save Flags .. 270 

7.2.18 Snapshot Save Flags .. 270 

7.2.19 ELF Config Flags ..271 

7.2.20 Clear Events . 271 

7.2.21 Destination Address Ranges for Download .... ..271 

7.2.22 Unwinding Information Source .... ..271 

7.2.23 GDB Server Type ..... .272 

7.2.24 Font Identifiers ..272 

7.2.25 Color Identifiers ..272 

7.2.26 User Preference Identifiers .... .273 

7.2.27 System Variable Identifiers . . 277 

7.3 Command Line Arguments ..279 

7.3.1 Project Generation ..279 

7.3.2 Appearance and Logging ... . 279 

7.3.3 Configuration . 280 

7.4 Directory Macros . . 281 

7.4.1 Environment Variables . . 281 

7.5 Startup Sequence Flow Chart ..... ..282 

7.6 Errors and Warnings .. 283 

7.7 Minidumps ... . 289 

7.8 Action Tables 290 

7.8.1 Breakpoint Actions ..290 

7.8.2 Code Profile Actions .... ..290 

7.8.3 Debug Actions . ..291 

7.8.4 Edit Actions . 291 

7.8.5 ELF Actions ..292 

7.8.6 Export Actions .... . 292 

7.8.7 File Actions ..292 

7.8.8 Find Actions ..293 

7.8.9 Help Actions . 293 

7.8.10 J-Link Actions .. ..293 

7.8.11 OS Actions ..293 

7.8.12 Process Actions . . . 294 

7.8.13 Project Actions . 294 

7.8.14 Register Actions . 295 

7.8.15 Script Actions ..295 

7.8.16 Show Actions . 295 

7.8.17 Snapshot Actions .. 295 

7.8.18 Target Actions ... . 296 

7.8.19 Timeline Actions .. . 296 

7.8.20 Tools Actions .. 296 

7.8.21 Toolbar Actions ..297 

7.8.22 Trace Actions . . 297 

7.8.23 Utility Actions ..297 

7.8.24 Window Actions ..297 

7.8.25 Watch Actions . 298 

7.9 User Actions ... .. 299 

7.9.1 File Actions .. ..299 

7.9.2 Find Actions ..305 

7.9.3 Tools Actions .... ..307 

7.9.4 Edit Actions . . 308 

7.9.5 Export Actions ... . 311 

7.9.6 Window Actions ..314 

7.9.7 Toolbar Actions . . 319 

7.9.8 Utility Actions . 321 

7.9.9 Script Actions . 322 

7.9.10 Show Actions . 323 

7.9.11 Snapshot Actions . ..329 

7.9.12 Debug Actions .331 

7.9.13 Help Actions ..337 

7.9.14 Process Actions . . 339 

7.9.15 Project Actions .... . 340 

7.9.16 Code Profile Actions . .. 354 

7.9.17 Register Actions . 357 

7.9.18 Target Actions . 357 

7.9.19 Timeline Actions . . 363 

7.9.20 J-Link Actions .... ..364 

7.9.21 OS Actions ..365 

7.9.22 Breakpoint Actions . ..366 

7.9.23 ELF Actions .. .377 

7.9.24 Trace Actions . . 379 

7.9.25 Watch Actions . 381 

7.10 JavaScript Classes . 383 

7.10.1 Threads Class ..383 

7.10.2 Debug Class ..385 

7.10.3 TargetInterface Class ... ..386 

8 Support .. ..390 

9 Glossary . .. 391 

# Chapter 1

# Introduction

Ozone is SEGGER’s user-friendly and high-performance debugger for Arm and RISC-V Microcontroller programs. This manual explains the debuggers usage and functionality. The reader is welcome to send feedback about this manual and suggestions for improvement to support@segger.com. 

# 1.1 What is Ozone?

Ozone is a source-level debugger for embedded software applications written in C/C++ or Rust and running on embedded targets. It was developed with three design goals in mind: user-friendly, high performance and advanced feature set. Ozone is tightly coupled with SEGGER’s set of J-Link and J-Trace debug probes to ensure optimal performance and user experience. 

# 1.2 Features of Ozone

Ozone has a rich set of features and capabilities. The following list gives a quick overview. Each feature and its usage is explained in more detail in chapter 3 as well as later chapters of the manual. 

# 1.2.1 Fully Customizable User Interface

Ozone features a fully customizable multi-window user interface. All windows can be undocked from the Main Window and freely positioned and resized on the desktop. Fonts, colors, and toolbars can be adjusted according to the user’s preference. Content can be moved among windows via Drag&Drop. 

# 1.2.2 Scripting Interface

A C-language scripting interface enables users to reconfigure Ozone’s graphical user interface and most parts of the debugging workflow via script files. All actions that are accessible via the graphical user interface have an affiliated script command that can be executed from script code or from the debuggers console window. 

# 1.2.3 RTOS Awareness

Ozone’s RTOS Window displays RTOS-specific debug information and is controlled by a JavaScript plugin. By implementing new plugins, users are able to add support for any embedded operating system of their choice. Ozone ships with RTOS-awareness plugins for embOS, FreeRTOS, ChibiOS, NuttX and Zephyr out of the box. 

# 1.2.4 Code Profiling

Ozone’s code profiling features assist users in optimizing their code. The Code Profile Window displays CPU load and code coverage statistics selectively at a file, function or instruction level. Code profiles can be saved to disk in human-readable or in CSV format for further processing. Ozone’s code windows display code profile statistics inlined with the code. 

# 1.2.5 Power Profiling

Ozone’s Timeline Window displays the current drawn by the target relative to program execution flow. Power sampling resolutions of down to 5 us are supported. 

# 1.2.6 Symbol Trace

The values of program variables and arbitrary C-style expressions can be tracked at time resolutions of down to 100 us and visualized within the Timeline Window. 

# 1.2.7 Instruction Trace

Ozone’s Instruction Trace Window provides a history of executed machine instructions. The history is updated incrementally following each program halt or step and may display millions of instructions, limited by Host-PC RAM only. When an instruction is selected, its execution context is shown within all debug windows. 

# 1.2.8 Unlimited Flash Breakpoints

Ozone integrates SEGGER’s flash-breakpoints technology which allows users to set an unlimited number of software breakpoints in flash memory. 

# 1.2.9 Wide Range of Supported File Formats

Ozone supports a wide range of program and data file formats: 

• ELF or compatible files (*.elf, *.out, *.axf) 

Motorola s-record files (*.srec, *.mot) 

• Intel hex files (*.hex) 

Binary data files (*.bin) 

# 1.2.10 Peripheral and System Register Support

Ozone supports System View Description files that describe the memory-mapped (peripheral) register set of the target. Once an SVD file has been selected, its registers become accessible via the Registers Window and script commands. 

# 1.2.11 Extensive Printf-Support

Ozone can capture printf-output by the embedded application via SEGGER’s Real-Time Transfer (RTT) technology that provides extremely fast IO coupled with low MCU intrusion, the Cortex-M SWO capability, and ARM’s semihosting. 

# 1.2.12 Snapshots

Ozone enables users to save and restore the entire debug session, including advanced target state, to/from a session file called debug snapshot. 

# 1.2.13 Custom Instruction Support

Ozone features a powerful disassembler that can be extended and reprogrammed via a javascript plugin file. 

# 1.2.14 Instruction Set Simulation

Using J-Link’s instruction set simulation capability, Ozone achieves one of the fastest stepping performances of any debugger for embedded systems on the market. 

# 1.2.15 SmartView

The plugin-based SmartView window allows to present information from complex data structures in the target software in easy to comprehend, human readable tables. Users may implement new plugins tailored to their own needs, thus enabling the feature for virtually any embedded software component. 

# 1.2.16 GDB Client

Ozone integrates a GDB client which allows communication with debug probes via a GDB server. By that means Ozone is capable of targeting 3rd party debug probes. Depending on the capabilities of the respective GDB server, not all features offered by Ozone may be available. 

# 1.3 Requirements

To use Ozone, the following hardware and software requirements must be met: 

Windows 2000 or later operating system 

• 1 gigahertz (GHz) or faster 32-bit (x86) or 64-bit (x64) processor 

• 1 gigabyte (GB) RAM 

• 100 megabytes (MB) available hard disk space 

• J-Link or J-Trace debug probe 

• JTAG or SWD data cable to connect the target with the debug probe (not needed for J-Link OB) 

# 1.4 Supported Operating Systems

Ozone currently supports the following operating systems: 

Microsoft Windows 2000 

• Microsoft Windows XP 

• Microsoft Windows XP x64 

• Windows Vista Microsoft 

• Windows Vista x64 

• Windows 7 

• Windows 7 x64 

• Windows 8 

Windows 8 x64 

• Windows 10 

Linux 

• macOS/OS X 

# 1.5 Supported Target Devices

Ozone currently works in conjunction with microcontrollers (target devices) based on the following architecture profiles: 

# 1.5.1 ARM

ARM7 

• ARM9 

ARM11 

• Cortex-M 

Cortex-A 

Cortex-R 

# 1.5.2 RISC-V

RV32I 

# 1.5.3 Target Support Plugins

Ozone’s target support is based on a generic plugin API that simplifies the process of extending device support to new MCU architectures. 

# 1.6 Supported Debug Interfaces

Ozone communicates with the target via a debug probe. Direct communication with the debug probe is available only for SEGGER J-Link and J-Trace probes. This is the recommended use case providing the best debug experience for the end-user. 

J-Link/J-Trace probes support the following target interfaces: 

JTAG 

SWD 

cJTAG 

Ozone also offers a GDB client which allows communication with debug probes via a GDB server. By that means Ozone is capable of targeting a 3rd party debug probe. Depending on the capabilities of the respective GDB server, not all features offered by Ozone may be available. 

# 1.7 Supported Programming Languages

Ozone supports debugging of programs whose source language is: 

C 

. ${ \mathsf { C } } { + } { + }$ 

Rust 

Assembler 

Ozone offers source level debugging. This includes stepping through the code on a persource-line basis, setting breakpoints onto locations specified by filename and line number, evaluatig C-language expressions in the watched data window, syntax highlighting, and many more. 

It is likely that applications written in programming languages other than the ones listed above can be debugged satisfactory using Ozone, as ELF debugging information is stored in a mostly language-independent format. 

# Chapter 2

# Getting Started

This chapter contains a quick start guide. It covers the installation procedure and explains how to use the Project Wizard in order to create a basic Ozone project. The chapter completes by explaining how a debug session is entered. 

# 2.1 Installation

This section explains how Ozone is installed and uninstalled from the operating system. 

# 2.1.1 Installation on Windows

Ozone for Windows ships as an executable file that installs the debugger into a user-specified destination folder. The installer consists of four pages and guides the user through the installation process. The pages themselves are self-explanatory and users should have no difficulty following the instructions. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0002_2.1.1_Installation_on_Windows_146be9b7.jpg)



First page of the windows installer


After installation, Ozone can be started by double-clicking on the executable file that is located in the destination folder. Alternatively, the debugger can be started by executing the desktop or start menu shortcuts. 

# 2.1.1.1 Multiple Installed Versions

Multiple versions of Ozone can co-exist on the host system if they are installed into different folders. Application settings, such as user interface fonts, are shared among the installed versions. 

# 2.1.2 Uninstallation on Windows

Ozone can be uninstalled from the operating system by running the uninstaller’s executable file (Uninstall.exe) that is located in the installation folder. The uninstaller is very simple to use; it only displays a single page that offers the option to keep the debuggers application settings intact or not. After clicking the uninstall button, the uninstallation procedure is complete. 

# 2.1.3 Installation on Linux

Ozone for Linux ships as an installer (.deb or .rpm) or alternatively as a binary archive (.tgz). 

# 2.1.3.1 Installer

The Linux installer requires no user interaction and installs Ozone into folder /opt/ SEG-GER/ozone/<version>. A symlink to the executable file is copied to folder /usr/ bin. The installer automatically resolves unmet library dependencies so that users do not have to install libraries manually. 

SEGGER provides two individual Linux installers for Debian and RedHat distributions. Both installers behave exactly the same way and require an Internet connection. 

# 2.1.3.2 Binary Archive

The binary archive includes all relevant files in a single compacted folder. This folder can be extracted to any location on the file system. When using the binary archive to install Ozone, please also make sure that the host system satisfies all library dependencies (see Library Dependencies on page 33). 

# 2.1.3.3 Library Dependencies

The following libraries must be present on the host system in order to run Ozone: 

libfreetype6 2.4.8 or above 

libfontconfig1 2.8.0 or above 

• libext6 1.3.0 or above 

• libstdc++6 4.6.3 or above 

• libgcc1 4.6.3 or above 

. libc6 2.15 or above 

Please note that Ozone’s Linux installer automatically resolves unmet dependencies and installs library files as required. 

# 2.1.3.4 Multiple Installed Versions

Multiple versions of Ozone can co-exist on the host system if they are installed into different folders. Application settings, such as user interface fonts, are shared among the installed versions. 

# 2.1.4 Uninstallation on Linux

Ozone can be uninstalled from Linux either by using a graphical package manager such as synaptic or by executing a shell command (see Uninstall Commands on page 33). 

# 2.1.4.1 Uninstall Commands

# Debian

sudo dpkg -remove Ozone 

# RedHat

sudo yum remove Ozone 

# 2.1.4.2 Removing Application Settings

Ozone’s persistent application settings are stored within the hidden file "$Home/.config/SEGGER/Ozone.conf". In order to erase Ozone’s persistent application settings, delete this file and re-login to the OS. 

# 2.1.5 Installation on macOS

Ozone for macOS ships as an installer. 

The macOS-installer installs Ozone into the application folder. It provides a single installation option, which is the choice of the installation disk. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0003_Ozone_for_macOS_ships_as_an_installer_722252da.jpg)



MacOS Installer


# 2.1.5.1 Multiple Installed Versions

Installing multiple versions of Ozone is supported. Each version is installed into a dedicated directory in the Applications folder which incorporates the version number. Thus it is easily possible to select the desired version to be launched. 

In addtion, an alias to the version installed the latest is created in the Applications folder. 

# 2.1.6 Uninstallation on macOS

To uninstall Ozone from macOS, move its application folder to the trash bin. The application folder is "/applications/SEGGER/Ozone<version>". 

# 2.1.6.1 Removing Application Settings

Ozone’s persistent application settings are stored in the hidden file $Home/Library/Preferences/com.segger.Ozone.plist. In order to erase Ozone’s persistent application settings, delete this file and re-login to the OS. 

# 2.2 Using Ozone for the first time

When running Ozone for the first time, users are presented with a default user interface layout and the Project Wizard pops up. 

# 2.2.1 Project Wizard

The Project Wizard provides a graphical facility to specify the required settings needed to start a debug session. The wizard hosts a total of three settings pages that are described in more detail below. The user may navigate forward and backward through these pages via the next and back buttons. Note that the Project Wizard will continue to pop up on startup until the first project was created or opened. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0004_2.2.1_Project_Wizard_9a478c25.jpg)



First page of the Project Wizard


# Device

On the Project Wizard’s first page, the user is asked to specify details about the target device. By clicking on the dotted button of the device field, a complete list of MCU’s grouped by vendors is opened in a separate dialog from which the user can choose a target device. 

# Register Set

The dotted button of the register set description field is used to select an SVD file that describes the register set of the target device. An additional drop-down box enables users to select any of the standard SVD files shipped with Ozone. The selection made here governs which CPU registers will be accessible via the Registers Window and script commands. 

# Instruction Set Extension

By specifying the instruction set extension in use by the debuggee - if any - enhances the correctness of disassembly and other instruction-level information. The drop-down box lists all extensions which are natively supported by Ozone. Users may add support for further extensions by implementing disassembly plugins (see Disassembly Plugin on page 119). 

# Peripherals

The user may optionally specify an SVD file that describes the vendor-specific peripheral register set of the target. If a valid SVD is specified here, vendor-specific peripheral registers will become accessible via the debugger’s Registers Window and script commands. 

# Flash Banks

For some devices J-Link offers a choice of flash loaders which may be used for a flash bank. This table lists all the flash banks of a device and the flash loaders available for each bank. Initially, the default flash loaders are displayed, but the user may change that by changing the flash loader for one or more flash banks by selecting the desired flash loader from a drop-dwon menu. 

In case a flash bank does not support multiple flash loaders there is no drop-down menu for that bank. 

On the second page of the Project Wizard, connection settings are defined. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0005_Flash_Banks_352671e2.jpg)



Second page of the Project Wizard


# Target Interface

The target interface setting specifies how the J-Link/J-Trace debug probe is connected to the target. Ozone currently supports the JTAG and SWD target interfaces. 

# Target Interface Speed

The target interface speed parameter controls the communication speed with the target. The range of accepted values is 1 kHz to 50 MHz. Some MCUs require a low, others an adaptive target interface speed throughout the initial connection phase. Usually, the target interface speed can be increased after the initial connection, when certain peripheral registers of the target were initialized. In case the connection fails, it is advised to retry connecting at a low or adaptive target interface speed. 

# Host Interface

The host interface parameter specifies how the debug probe connected to the target is to be addressed by Ozone. All J-Link/J-Trace models provide a USB interface. For making use of that interface, select “USB” in the drop-down menu. 

Some J-Link/J-Trace models provide an additional Ethernet interface, which can be used for debugging an embedded application remotely (see Remote Debugging on page 217). Please select “IP” in case this connection is to be used. 

In case the debug probe is to be accessed via a GDB server, please select “GDB Server” in the drop-down menu (see Debugging via GDB Server on page 219). 

# Serial No. / IP Address

In case multiple debug probes are connected to the host-PC via USB, the user may enter the serial number of the debug probe he/she wishes to use. 

If Ethernet is selected as host interface, the caption of this field changes to IP Address and the user may either enter the IP address of the debug probe to connect to. For remote debugging, the credentials of a remote server are expected to be input here (see Remote Debugging on page 217). 

In case a GDB Server shall be connected, the caption of the field is set to IP Address as well and the user may enter the IP address and port number of the GDB server (see Debugging via GDB Server on page 219). 

On the third page of the Project Wizard, the user specifies the debuggee. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0006_Serial_No._IP_Address_f6796fa9.jpg)



Third page of the Project Wizard


# Program File

This input field specifies the program to debug. Please note that only ELF or compatible program files contain symbol information. When specifying a program file without symbol information, the debug features of Ozone are limited (see Symbol Information on page 183). 

On the last page of the Project Wizard, advanced project settings are defined. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0007_Program_File_492fae17.jpg)



Last page of the Project Wizard


# Initial PC

Indicates how the debugger is to set the initial value of the PC register. The first option is the default option. When the third option is checked, an Ozone expression denotes the memory location of the initial PC value (see Working With Expressions on page 205). When the fourth option is checked, an Ozone expression (constant) denotes the initial PC value. 

# Initial SP

Indicates how the debugger is to set the initial value of the SP register. The first option is the default option. When the third option is checked, an Ozone expression denotes the memory location of the initial SP value (see Working With Expressions on page 205). When the fourth option is checked, an Ozone expression (constant) denotes the initial SP value. 

# J-Link Script File

Sets the J-Link script which is to be executed upon target connection (see Project.SetJLinkScript on page 352. 

# J-Link Log File

Sets the log file that is to receive logging output of the J-Link library (see Project.SetJLinkLogFile on page 352. 

# Completing the Project Wizard

When the user completes the Project Wizard, a new project with the specified settings is created and the source file containing the program’s entry function is opened inside the Source Viewer. The debugger is still offline, i.e. a connection to the target has not yet been established. At this point, only windows whose content does not depend on target data are operational and already display content. To put the remaining windows into use and to begin debugging the program, the debug session must be started. 

# 2.2.2 Starting the Debug Session

The debug session is started by clicking on the green start button in the debug toolbar or by pressing the shortcut F5. After the startup procedure is complete, users may start to debug the program using the controls of the Debug Menu. The debugging workflow when using Ozone is described in detail in Chapter 5. 

# Chapter 3

# Graphical User Interface

This chapter provides a description of Ozone’s graphical user interface and its usage. The focus lies on a brief description of graphical elements. Chapter 5 will revisit the debugger from a functional perspective. 

# 3.1 User Actions

A user action (or action for short) is a particular operation within Ozone that can be triggered via the user interface or programmatically from a script function. Ozone provides a set of around 250 user actions. 

# 3.1.1 Action Tables

Section Action Tables on page 43 provides multiple tables that contain quick facts on all user actions. The action tables are particularly well suited as a reference when running the debugger from the command prompt or when writing script functions. 

# 3.1.2 Executing User Actions

User actions can (potentially) be executed in any of the ways listed below. 

<table><tr><td>Execution Method</td><td>Description</td></tr><tr><td>Menu</td><td>A user action can be executed by clicking on its menu item.</td></tr><tr><td>Toolbar</td><td>A user action can be executed by clicking on its tool button.</td></tr><tr><td>Hotkey</td><td>A user action can be executed by pressing its hotkey.</td></tr><tr><td>Command Prompt</td><td>A user action can be executed by entering its command into the Console Window&#x27;s command prompt.</td></tr><tr><td>Script Function</td><td>A user action can be executed by placing its command into a script function.</td></tr></table>

However, some user actions do not have an associated text command and thus cannot be executed from the command prompt or from a script function. On the other hand, some actions can only be executed from these locations, but have no affiliated user interface element. Furthermore, some actions do not provide a hotkey. Section User Actions on page 43 provides information about which method of execution is available for the different user actions. 

# 3.1.2.1 User Action Hotkeys

A user action that belongs to a particular debug window may share the same hotkey with another window-local user action. As a rule of thumb, a window-local user action can only be triggered via its hotkey when the window containing the action is visible and has the input focus. On the contrary, global user actions have unique hotkeys that can be triggered without restriction. 

# 3.1.3 Dialog Actions

Several user actions execute a dialog. The fact that a user action executes a dialog is indicated by three dots that follow the action’s name within user interface menus. 

# 3.2 Main Window

Ozone’s Main Window consists of the following elements, listed by their location within the window from top to bottom: 

Menu Bar 

• Tool Bar 

Content Area 

Status Bar 

These components will be explained further down this chapter. First, the Main Window is described: 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0008_Status_Bar_0560ec1d.jpg)



Main Window hosting debug information windows


In its center, the Main Window hosts the source code document viewer, or Source Viewer for short. The Source Viewer is surrounded by three content areas to the left, right and on the bottom. In these areas, users may arrange debug information windows as desired, as described in section Window Layout on page 52. The only window that cannot be undocked or repositioned is the Source Viewer itself. 

# 3.3 Menu Bar

Ozone’s Main Window provides a menu bar that categorizes all user actions into five functional groups. It is possible to control the debugger from the menu bar alone. The five menu groups are described below. 

# 3.3.1 File Menu

The File Menu hosts actions that perform file system and related operations (see File Actions on page 292). 

# New

This submenu hosts actions to create a new project and to run the Project Wizard (see Project Wizard on page 35). 

# Open

Opens a project-, program-, data- or source-file (see File.Open on page 301). 

# Open Folder...

A submenu with multiple entries to open a specific directory in the standard file explorer: 

Project Folder: opens the project file directory 

Application Folder: opens the directory containing the program file 

• Source Folder: opens the directory containing the active source document 

• Ozone Folder: opens the directory containing the Ozone executable 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0009_Open_Folder_459d1c87.jpg)


(see File.Open on page 301). 

# Edit Project File

Opens the project file within the Source Viewer. 

# Save Project as

Opens a dialog that lets users save the current project to the file system. 

# Save <file>

Saves all changes made to the active document, i.e. the document currently shown within the Source Viewer. 

# Save <file> As...

Opens a dialog that lets users save the active document under a new path to the file system. The active document will be closed and reopened from its new location. 

# Save Copy Of <file> As...

Opens a dialog that lets users save a copy of the active document to the file system. 

# Save All

Saves all modified Source Viewer documents and project files. 

# Recent Projects

The “Recent Projects” submenu contains a list of recently used projects. When an entry is selected, the associated project is opened. 

# Recent Programs

The “Recent Programs” submenu contains a list of recently opened program files. When an entry is selected, the associated program file is opened. 

# Export

A submenu that hosts an entry for each of Ozone’s data exports: 

<table><tr><td>Export</td><td>Dialog</td><td>Command</td></tr><tr><td>Code profile</td><td>Code Profile Export Dialog</td><td>Export.CodeProfile</td></tr><tr><td>Disassembly</td><td>Disassembly Export Dialog</td><td>Export.Disassembly</td></tr><tr><td>Instruction</td><td>Instruction Trace Export Dialog</td><td>Export.Trace</td></tr><tr><td>Power graphs</td><td>Power Sampling Window</td><td>Export.PowerGraphs</td></tr><tr><td>Data graphs</td><td>Data Sampling Window</td><td>Export.DataGraphs</td></tr></table>

# 3.3.2 View Menu

The View Menu contains an entry for each debug information window. By clicking on an entry, the corresponding window is added to the Main Window at the last used position (see Opening and Closing Windows on page 61). 

# embOS

If an RTOS awareness plugin has been loaded using action Project.SetOSPlugin, the entry for the RTOS Window (see RTOS Window on page 151) in the View Menu becomes active. 

# SmartView

If a SmartView plugin has been loaded using action Project.SetSmartViewPlugin, the entry for the SmartView Window (see SmartView Window on page 143) in the view menu becomes active. 

# Toolbars

This submenu hosts three checkable actions that define which toolbars are visible (see Toolbars on page 50). 

# Enter/Exit Full Screen

Enters or exit full screen mode. 

# 3.3.3 Find Menu

The Find Menu hosts actions that locate program symbols and text patterns. 

# Find...

Opens the Quick Find Widget in text search mode. 

# Find In Files...

Opens the Find In Files Dialog 

<table><tr><td>Find...</td><td>Ctrl+F</td></tr><tr><td>Find In Files...</td><td>Ctrl+Shift+F</td></tr><tr><td>Find In Trace...</td><td>Ctrl+Shift+T</td></tr><tr><td>Find Function...</td><td>Ctrl+M</td></tr><tr><td>Find Global Data...</td><td>Ctrl+J</td></tr><tr><td>Find Source File...</td><td>Ctrl+K</td></tr></table>

# Find In Trace...

Opens the Find In Trace Dialog 

# Find Function...

Opens the Quick Find Widget in function search mode. 

# Find Global Data...

Opens the Quick Find Widget in global data search mode. 

# Find Source Files...

Opens the Quick Find Widget in source file search mode. 

# 3.3.4 Debug Menu

The Debug Menu hosts actions that control program execution (Debug Actions on page 291). 

# Start/Stop Debugging

Starts the debug session, if it is not already started. Stops the debug session otherwise. 

# Continue/Halt

Resumes program execution, if the program is halted. Halts program execution otherwise. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0010_Continue_Halt_32206f99.jpg)


# Reset

Resets the program using the last employed reset mode. Other reset modes can be executed from the action’s submenu (see Reset on page 190). 

# Step Over

Steps over the current source code line or machine instruction, depending on the active code window (see Active Code Window on page 53 and Step on page 190). Context aware stepping is supported, if enabled. 

# Step Into

Steps into the current subroutine or performs a single instruction step, depending on the active code window (see Active Code Window on page 53 and Step on page 190). 

# Step Out

Steps out of the current subroutine (see Step on page 190). 

# Load/Save Snapshot

Opens the Snapshot Dialog (see Snapshot Dialog on page 79). 

# 3.3.5 Tools Menu

The Tools Menu hosts dialog actions that allow users to edit Ozone’s graphical and behavioral settings (see Tools Actions on page 296). 

# Debug Settings

Opens the Debug Settings Dialog that enables users to specify J-Link/J-Trace specific settings such as the target device and debug interface, including connection to a GDB server, to be used (see Debug Settings Dialog on page 68). 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0011_Debug_Settings_ba100c73.jpg)


# Trace Settings

Opens the Trace Settings Dialog that is provided to configure trace (see Trace Settings Dialog on page 84). 

# Semihosting Settings

Opens the Semihosting Settings Dialog that is provided to configure semihosting operations (see Semihosting Settings Dialog on page 82). 

# Preferences

Opens the User Preference Dialog that enables users to specify behavioral and visual preferences of the debugger (see User Preference Dialog on page 86). 

# System Variables

Opens the System Variable Editor that enables users to configure project-specific behavioral settings of the debugger (see System Variable Editor on page 83). 

# 3.3.6 Window Menu

The Window Menu lists all open windows and documents and provides actions to alter the window and document state. 

# Close Window

Closes the debug window that contains the input focus. 

# Close All Windows

Closes all debug windows. 

# Undock

Undocks the debug window that contains the input focus. 

# Window List

The list of open debug information windows. By selecting an item, the corresponding debug window is opened and gains the input focus. 

# Close Document

Closes the active source document. 

# Close All Documents

Closes all source documents. 

# Close All Unedited Documents

Closes all unedited source documents. 

# Document List

The list of open source documents is appended to the window menu. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0012_Document_List_ee053e3b.jpg)


# 3.3.7 Help Menu

User help related actions. 

# User Guide

Opens the user guide and reference manual. 

# Commands

Prints a description of all user actions to the Console Window 

# Release Notes

Shows the release notes within the web browser. 

# About Ozone

Opens the about dialog. 

# 3.4 Toolbars

Three of Ozone’s main menu groups − File, Debug and View − have affiliated toolbars that can be docked to the Main Window or positioned freely on the desktop. In addition, a breakpoint toolbar is provided as well as a toolbar for accommodating custom buttons. 

<table><tr><td>Category</td><td>Toolbar</td></tr><tr><td>File</td><td><img src="C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0013_3.4_Toolbars_cfaf40ef.jpg"/></td></tr><tr><td>Debug</td><td><img src="C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0014_3.4_Toolbars_f77879ec.jpg"/></td></tr><tr><td>View</td><td><img src="C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0015_3.4_Toolbars_0442eea1.jpg"/></td></tr><tr><td>Break-points</td><td><img src="C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0016_3.4_Toolbars_a8d4fb02.jpg"/></td></tr><tr><td>Custom</td><td><img src="C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0017_3.4_Toolbars_177eee77.jpg"/></td></tr></table>

# 3.4.1 Showing and Hiding Toolbars

Toolbars can be added to the Main Window via the toolbar menu (View → Toolbars) or by executing command Toolbar.Show using the toolbar’s name as parameter (e.g. Toolbar.Show("Debug")). Removing toolbars from the Main Window works the same way using action Toolbar.Close (see Toolbar.Close on page 319). 

# 3.4.2 Arranging Toolbars

Toolbars can be arranged either next to each other or above each other within the toolbar area as desired. To reposition a toolbar, pick the toolbar handle and drag it to the desired position. 

# 3.4.3 Docking and Undocking Toolbars

Toolbars can be undocked from the toolbar area and positioned anywhere on the desktop. To undock a toolbar, pick the toolbar’s handle and drag it outside the toolbar area. To hide an undocked toolbar, follow the instructions of section Showing and Hiding Toolbars on page 50. 

# 3.4.4 Custom Toolbar

In contrast to the other toolbars the custom toolbar can be populated by the user. The user may add buttons by means of the command Toolbar.AddCustomButton and when pressing the button, a user function (see User Functions on page 228) in the Ozone project file will be performed. In fact, pressing a button will have the same effect as invoking the function via Script.Exec in the Command Prompt in the Console Window or directly inside the Ozone project script (.jdebug). 

The command specified to be executed when pressing the button is not checked upon creation of the button. It is possible to specify a function call to a function that does not exist or add unsuitable parameters. When pressing the button with an invalid command, an error message will be displayed in the Console Window. If a legal command is passed, the output that is to be expected when manually issuing the command will be displayed in the Console Window. 

The custom tool bar allows to disable buttons by means of the command Toolbar.Disable-CustomButton and re-enable a button via Toolbar.EnableCustomButton. After creation a button is always enabled. Clicking onto a disabled button does not have any effect. 

A custom button may be removed by issuing the command Toolbar.RemoveCustomButton. 

# 3.5 Status Bar

Ozone’s status bar displays information about the debugger’s current state. The status bar is divided into three sections (from left to right): 

Status message and progress bar 

. Window context information 

Connection state 

Writing Memory... 

Ln 33 Ch 1Connected @ 100 kHz 

Status bar 

# 3.5.1 Status Message

On the left side of the status bar, a status message is displayed. The status message informs about the following objects, depending on the situation: 

# Program State

By default, the status message informs about the program state, e.g. “Program running”. 

# Operation Status

When the debugger performs a lengthy operation, the status message displays the name of the operation. In addition, a progress bar is displayed that indicates the progress of the operation. 

# Context Help

When hovering the mouse cursor over a user interface element, the status message displays a short description of the element. 

# 3.5.2 Window Context Information

The middle section of the status bar displays information about the active debug information window. 

# 3.5.3 Connection State

The right section of the status bar informs about the debugger’s connection state. When the debugger is connected to the target, the data transmission speed is displayed as well. 

# 3.6 Debug Information Windows

Ozone provides multiple debug information windows that cover different functional areas of the debugger. This section describes the common features shared by all debug information windows. An individual description of each debug information window is given in chapter Debug Information Windows on page 52. 

# 3.6.1 Context Menu

Each debug information window owns a context menu that provides access to the window’s options. The context menu can be opened by right-clicking on the window. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0018_3.6.1_Context_Menu_13c66b0f.jpg)


The state of switchable context menu options is maintained across sessions, i.e binary window options remain unchanged after Ozone was closed and restarted. 

# 3.6.2 Standard Shortcuts

Each debug information window supports the following set of standard hotkeys: 

<table><tr><td>Hotkey</td><td>Description</td></tr><tr><td>ESC</td><td>Moves the input focus to the Source Viewer.</td></tr><tr><td>F6</td><td>Moves the input focus to next debug information window.</td></tr><tr><td>Shift+F6</td><td>Moves the input focus to previous debug information window.</td></tr><tr><td>Alt+x</td><td>Closed the current debug information window.</td></tr></table>

# 3.6.3 Window Layout

Section Window Layout on page 52 describes how debug information windows are added to, removed from and arranged on the Main Window. 

# 3.6.4 Code Windows

Ozone includes two debug information windows that display the program’s source code and assembly code, respectively. The code windows share several common properties that are described in Code Windows on page 52. 

# 3.6.5 Table Windows

Several of Ozone’s debug information windows are based on a joint table layout that provides a common set of features. A shared description of the table-based debug information windows is given in Table Windows on page 52. 

# 3.7 Code Windows

Ozone includes two debug information windows that display program code: the Source Viewer and the Disassembly Window. These windows display the program’s source code and assembly code, respectively. Both windows share multiple properties which are described below. For an individual description of each window, refer to Source Viewer on page 156 and Disassembly Window on page 117. 

# 3.7.1 Program Execution Point

Ozone’s code windows automatically scroll to the position of the PC line when the user steps or halts the program. In case of the Source Viewer, the document containing the PC line is automatically opened if required. 

# 3.7.1.1 Active Code Window

At any point in time, either the Source Viewer or the Disassembly Window is the active code window. The active code window determines the debugger’s stepping behavior, i.e. whether the program is stepped per source code line or per machine instruction. 

# 3.7.1.2 Recognizing the Active Code Window

The active code window can be distinguished from the inactive code window by a higher color saturation level of the PC line (see the illustration below). 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0019_3.7.1.2_Recognizing_the_Active_Code_Window_7a5984a2.jpg)



Source Viewer (inactive, left) and Disassembly Window (active, right)


# 3.7.1.3 Switching the Active Code Window

A switch to the active code window occurs either manually or automatically. 

# Manual Switch

A manual switch of the active code window can be performed by clicking on one of the code windows. The selected window will become active while the other code window will become inactive. 

# Automatic Switch to the Disassembly Window

When the user steps or halts the program and the PC is not affiliated with a source code line via the program’s address mapping table, the debugger will automatically switch to the Disassembly Window. The user can hereupon continue stepping the program on a machine instruction level. 

# Automatic Switch to the Source Viewer

When the program was reset or halted and the PC is affiliated with a source code line, the debugger will switch to the Source Viewer as its active code window. 

# 3.7.2 Code Line Highlighting

Each code window applies distinct highlights to particular code lines. The table below explains the meaning of each highlight. Code line highlighting colors can be adjusted via the 

User Preference Dialog (see User Preference Dialog on page 86) or via the command Edit.Color (see Edit.Color on page 309). 

<table><tr><td>Highlight</td><td>Meaning</td></tr><tr><td>for (int i = 0) {</td><td>The code line contains the program execution point (PC).</td></tr><tr><td>Function(x,y);</td><td>The code line contains the call site of a function on the call stack.</td></tr><tr><td>for (int i = 0) {</td><td>The code line is the selected line.</td></tr><tr><td>for (int i = 0) {</td><td>The code line contains the instruction that is currently selected within the instruction trace window (see Backtrace Highlighting on page 129).</td></tr></table>

# 3.7.3 Breakpoints

Ozone’s code windows provide multiple options to set, clear, enable, disable and edit breakpoints. The different options are described below. 

# 3.7.3.1 Toggling Breakpoints

Both code windows provide the following options to set or clear breakpoints on the selected code line: 

<table><tr><td>Method</td><td>Set</td><td>Clear</td></tr><tr><td>Context Menu</td><td>Menu Item “Set Breakpoint”</td><td>Menu Item “Clear Breakpoint”</td></tr><tr><td>Hotkey</td><td>F9</td><td>F9</td></tr><tr><td>Breakpoint Bar</td><td>Single-Click</td><td>Single-Click</td></tr></table>

Breakpoints on arbitrary addresses and code lines can be toggled using the actions Break.Set, Break.SetOnSrc, Break.Clear and Break.ClearOnSrc (see Breakpoint Actions on page 290). 

# 3.7.3.2 Enabling and Disabling Breakpoints

The breakpoint on the selected code line can be enabled or disabled by pressing the hotkey Shift-F9. Breakpoints on arbitrary addresses and code lines can be enabled and disabled using actions Break.Enable, Break.Disable, Break.EnableOnSrc and Break.DisableOnSrc (see Breakpoint Actions on page 290). 

# 3.7.3.3 Editing Advanced Breakpoint Properties

Advanced breakpoint properties, such as the trigger condition or implementation type, can be edited via the Breakpoint Properties Dialog (see Breakpoint Properties Dialog on page 63) or via commands Break.Edit (see Break.Edit on page 370) and Break.SetType (see Break.SetType on page 367). 

# 3.7.3.4 Breakpoint Bar

Each code window hosts a breakpoint bar on its left side. The breakpoint bar displays distinct icons that provide additional information about code lines. The following table gives an overview. 

<table><tr><td>Icon</td><td>Meaning</td></tr><tr><td></td><td>The code line does not contain executable code.</td></tr><tr><td></td><td>The code line contains executable code.</td></tr><tr><td></td><td>A breakpoint is set on the code line.</td></tr><tr><td></td><td>The code line contains the PC instruction and will be executed next.</td></tr><tr><td></td><td>The code line contains a call site of a function on the call stack.</td></tr><tr><td></td><td>The code line contains the PC instruction and a breakpoint is set on the line.</td></tr><tr><td></td><td>The code line contains a call site and a breakpoint is set on the line.</td></tr><tr><td></td><td>The code line contains a tracepoint that starts trace.</td></tr><tr><td></td><td>The code line contains a tracepoint that stops trace.</td></tr></table>

The display of the breakpoint bar can be toggled from the User Preference Dialog (see User Preference Dialog on page 86) or via command Edit.Preference (see Edit.Preference on page 308). 

# 3.7.4 Code Profile Information

The code windows are able to display code profile information within a switchable sidebar area on the left side of the window. 

# 3.7.4.1 Hardware Requirements

The code profile features of Ozone require the employed hardware setup to support instruction tracing (see Instruction Trace Window on page 128). To use Ozone’s full set of trace features, a J-Trace PRO debug probe (see Streaming Trace on page 197) must be employed. 

# 3.7.4.2 Code Execution Counters

When code profiling features are supported by the hardware setup, the code windows display a counter next to each text line that contains executable code. The counter indicates how often the source code line or instruction was executed. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0020_3.7.4.2_Code_Execution_Counters_80402b57.jpg)


# Resetting Execution Counters

The execution counters are reset automatically at the same time the program is reset. A manual reset can be performed via context menu or command Profile.Reset. 

# Toggling Execution Counters

The display of execution counters can be toggled via the context menu. 

# 3.7.4.3 Execution Profile Tooltips

When hovering the mouse cursor over an execution counter, the execution profile of the affiliated source line or instruction is displayed within a tooltip: 

Fetched: number of times the instruction was fetched from memory. 

Executed: number of times the instruction was executed. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0021_3.7.4.3_Execution_Profile_Tooltips_62e4abb7.jpg)


Not-Executed: number of times the (conditional) instruction was fetched from memory but not executed. 

Load: number of times the instruction was fetched divided by the total amount of instructions fetched during program execution. 

The execution profile of a source line is identical to the execution profile of the first instruction of the source line. 

When user preference PREF_EXEC_PROFILE_RESPECTS_FILTERS is set, an instruction filtered from the code coverage statistic will not be accounted for when computing the execution profiles of source lines and instructions. (see Adding and Removing Coverage Filters on page 108). 

# 3.7.4.4 Execution Profile Color-Codes

The background of an execution counter is painted in a style which conveys the execution profile of the affiliated source line or instruction. The following styles are used: 


Conditional instructions:


<table><tr><td>Style</td><td>Description</td></tr><tr><td></td><td>instruction was never fetched for execution.</td></tr><tr><td></td><td>instruction has taken both execution paths.</td></tr><tr><td></td><td>instruction was always executed.</td></tr><tr><td></td><td>instruction was never executed.</td></tr></table>


Non-conditional instructions:


<table><tr><td>Style</td><td>Description</td></tr><tr><td></td><td>instruction was never fetched for execution.</td></tr><tr><td></td><td>instruction was executed.</td></tr></table>


Source lines:


<table><tr><td>Style</td><td>Description</td></tr><tr><td></td><td>no instruction of the source line was fetched for execution.</td></tr><tr><td></td><td>some instructions of the source line were fetched for execution, but not all.</td></tr><tr><td></td><td>all instructions of the source line were fetched for execution and at least one conditional instruction of the source lines was always executed.</td></tr><tr><td></td><td>all instructions of the source line were fetched for execution and at least one conditional instruction of the source lines was never executed.</td></tr><tr><td></td><td>all instructions of the source line were executed at least once and all conditional instructions have taken both execution paths.</td></tr></table>

# Changing Code Profile Colors

The colors used in the styles above can be adjusted via the User Preference Dialog (see User Preference Dialog on page 86) or via command Edit.Color (see Edit.Color on page 309). 

# 3.7.5 Text Cursor Navigation Shortcuts

Ozone’s code windows provide standard text navigation/selection hotkeys. The Shift key can be held together with any of the below keys to extend the text selection to the new cursor position. 

<table><tr><td>Arrow key</td><td>Moves the text cursor in the specified direction.</td></tr><tr><td>PgUp</td><td>Moves the text cursor one page up.</td></tr><tr><td>PgDn</td><td>Moves the text cursor one page down.</td></tr><tr><td>Home</td><td>Moves the text cursor to the start of the line.</td></tr><tr><td>End</td><td>Moves the text cursor to the end of the line.</td></tr><tr><td>Ctrl+Left</td><td>Moves the text cursor to the previous word.</td></tr><tr><td>Ctrl+Right</td><td>Moves the text cursor to the next word.</td></tr><tr><td>Ctrl+Home</td><td>Moves the text cursor to the start of the document.</td></tr><tr><td>Ctrl+End</td><td>Moves the text cursor to the end of the document.</td></tr><tr><td>Ctrl+PgUp</td><td>Moves the text cursor to the first visible line.</td></tr><tr><td>Ctrl+PgDn</td><td>Moves the text cursor to the last visible line.</td></tr></table>

# 3.8 Table Windows

Several of Ozone’s debug information windows are based on a joint table layout that provides a common set of features. The Global Data Window illustrated below is an example of a table-based debug information window. 

<table><tr><td colspan="6">Global Data</td></tr><tr><td>Name</td><td>Value</td><td>Location</td><td>Size</td><td>Type</td><td>Scope</td></tr><tr><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td></tr><tr><td>OS_TickStepTime</td><td>0</td><td>2000 14FC</td><td>4</td><td>volatile int</td><td>OS_Global.c</td></tr><tr><td>OS_TickStep</td><td>0 (&#x27;\\0&#x27;)</td><td>2000 1534</td><td>1</td><td>volatile uchar</td><td>OS_Global.c</td></tr><tr><td>OS_Status</td><td>OS_OK (0)</td><td>2000 1504</td><td>1</td><td>volatile enum</td><td>OS_Global.c</td></tr><tr><td>OS_sCopyright</td><td>0800 3A48 &quot;SEGO</td><td>2000 14D4</td><td>4</td><td>const char*</td><td>OS_Global.c</td></tr><tr><td>OS_Running</td><td>1 (&#x27;\\001&#x27;)</td><td>2000 151C</td><td>1</td><td>uchar</td><td>OS_Global.c</td></tr><tr><td>OS_pWDRoot</td><td>2000 1490</td><td>2000 1554</td><td>4</td><td>struct OS_WD_S&#x27;</td><td>OS_Global.c</td></tr><tr><td>pNext</td><td>2000 1478</td><td>2000 1490</td><td>4</td><td>struct OS_WD_S&#x27;</td><td>OS_Global.c::OS_WD_S</td></tr><tr><td>pNext</td><td>2000 1460</td><td>2000 1478</td><td>4</td><td>struct OS_WD_S&#x27;</td><td>OS_Global.c::OS_WD_S</td></tr><tr><td>Period</td><td>750</td><td>2000 147C</td><td>4</td><td>int</td><td>OS_Global.c::OS_WD_S</td></tr><tr><td>TimeDex</td><td>1 460</td><td>2000 1480</td><td>4</td><td>int</td><td>OS_Global.c::OS_WD_S</td></tr><tr><td>Period</td><td>1 000</td><td>2000 1494</td><td>4</td><td>int</td><td>OS_Global.c::OS_WD_S</td></tr><tr><td>TimeDex</td><td>1 605</td><td>2000 1498</td><td>4</td><td>int</td><td>OS_Global.c::OS_WD_S</td></tr><tr><td>OS_pTLS</td><td>2000 1934</td><td>2000 1544</td><td>4</td><td>void*</td><td>OS_Global.c</td></tr><tr><td>OS_pTickHookRoot</td><td>2000 1440</td><td>2000 1524</td><td>4</td><td>struct OS_TICK_</td><td>OS_Global.c</td></tr><tr><td>OS_pSemaRoot</td><td>2000 13C8</td><td>2000 1540</td><td>4</td><td>struct OS_SEMA</td><td>OS_Global.c</td></tr></table>

# 3.8.1 Member Rows

A table row that displays a button on its left side can be expanded to reveal its contained entries. A table window where multiple rows have been expanded attains a tree structure as illustrated on the right. 

# Member Display Limit

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0022_Member_Display_Limit_e938a84c.jpg)


The number of child entries that can be 

displayed for a table row can be limited via the User Preference Dialog. When table rows are not shown due to the display limit, an indication is displayed as shown on the right. 

# 3.8.2 Column Header

# Hiding Columns

Each table column has an entry in the context menu of the table header. When an entry is checked or unchecked, the corresponding table column is shown or hidden. The table header context menu can be opened by right-clicking on the table header. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0023_Hiding_Columns_5e8a8b3d.jpg)


# Sorting Columns

Table rows can be sorted according to the values displayed in a particular column. To sort a table according to a particular column, a left click on the column header suffices. A sort indicator in the form of a small arrow indicates the column according to which the table is currently sorted. The sort strategy depends on the data type of the column. 

# 3.8.3 Display Format

The table windows enable users to change the value display format of a particular (or all) value items. If supported, the value display format can be changed via the window’s context menu or via commands Window.SetDisplayFormat and Edit.DisplayFormat (see Window Actions on page 297). 

# 3.8.4 Filter and Total Value Bars

<table><tr><td colspan="5">Call Graph</td></tr><tr><td>Name</td><td>Stack Total</td><td>Stack Local</td><td>Code Total</td><td>Code Local</td></tr><tr><td>SEG</td><td>*</td><td>&gt; 10</td><td>*</td><td>* ①</td></tr><tr><td>Total : 2</td><td>72</td><td>72</td><td>228</td><td>2 228</td></tr><tr><td>SEGGER_RTT_WriteNoLock</td><td>40</td><td>40</td><td>160</td><td>160</td></tr><tr><td>SEGGER_RTT_Write</td><td>32</td><td>32</td><td>68</td><td>68</td></tr></table>

Each table window provides two distinct header rows that are always visible, regardless of the scroll bar positions. 

The filter bar (1) enables users to filter the table content. When a filter is set on a table column, only table rows whose column value matches the filter stay visible. 

The total value bar (2) informs about the aggregate value of a table column. The aggregate value is the sum of all values currently shown within the column. 

The display state of the filter and total value bars (shown or hidden) can be toggled via the context menu of the table window. 

# 3.8.4.1 Value Range Filters

Columns that display numerical data accept value range filter input. A value range filter is specified in any of the following formats: 

<table><tr><td>Format</td><td>Description</td></tr><tr><td>x-y</td><td>keep items whose column value is contained within the range [x,y].</td></tr><tr><td>&gt;x</td><td>keep items whose column value is greater than x.</td></tr><tr><td>≥x</td><td>keep items whose column value is greater than or equal to x.</td></tr><tr><td>&lt; x</td><td>keep items whose column value is less than x.</td></tr><tr><td>≤x</td><td>keep items whose column value is less than or equal to x.</td></tr></table>

# 3.8.4.2 Filter Bar Context Menu

In addition to the standard text interaction options, the filter bar context menu provides the following actions: 

# Clear All Filters

Clears all column filters. 

# Set Filter...

Opens the filter input dialog. 

# 3.8.5 CSV Export

All table windows provide a context menu entry that enables users to export the (filtered) table content to a comma-separated values file. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0024_3.8.5_CSV_Export_dd32f7f8.jpg)


# 3.8.6 Change Level Highlighting

Ozone User Guide & Reference Manual (UM08025) 

Multiple debug information windows highlight numeric values according to recency of their last change (see Change Level Highlighting on page 59). 

# 3.8.7 Letter Key Navigation

By repeatedly pressing a letter key within a table window, the table rows that start with the given letter are scrolled into view one after the other. 

# 3.8.8 Table Window Preferences

Section Table Window Settings on page 89 lists all user preference settings pertaining to table windows. 

# 3.9 Window Layout

This section describes how debug information windows can be added to, removed from and arranged on the Main Window. 

# 3.9.1 Opening and Closing Windows

# Opening Windows

Windows are opened by clicking on the affiliated view menu item (e.g. View → Breakpoints) or by executing the command Window.Show using the window’s name as parameter (e.g. Window.Show("Breakpoints")). When a window is opened, it is added to its last known position on the user interface. 

# Closing Windows Programmatically

Windows can be closed via command Window.Close using the window’s name as parameter. 

# 3.9.2 Undocking Windows

Windows can be undocked from the Main Window by dragging or double-clicking the window’s title bar. An undocked window can be freely positioned and resized on the desktop. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0025_3.9.2_Undocking_Windows_76433ea5.jpg)



Undocked disassembly window floating over the Main Window


# 3.9.3 Docking and Stacking Windows

Windows can be docked on the left, right or bottom side of the Main Window by dragging and dropping the window at the desired position. If a window is dragged and dropped over another window the windows are stacked. More than two windows can be stacked above each other. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0026_3.9.3_Docking_and_Stacking_Windows_04a63dda.jpg)



Stacked debug information windows


# 3.10 Change Level Highlighting

Ozone emphasizes changed values with a set of three different colors that indicate the recency of the change. The change level of a particular value is defined as the number of times the program was stepped since the value has changed. The table below depicts the default colors that are assigned to the different change levels. 

<table><tr><td>Change Level</td><td>Meaning</td></tr><tr><td>Level 1</td><td>The value has changed one program step ago.</td></tr><tr><td>Level 2</td><td>The value has changed two program steps ago.</td></tr><tr><td>Level 3</td><td>The value has changed three program steps ago.</td></tr><tr><td>Level 4 (and above)</td><td>The value has changed 4 or more program steps ago or does not display change levels.</td></tr></table>

Both foreground and background colors used for change level highlighting can be adjusted via the User Preference Dialog (see User Preference Dialog on page 86 or via command Edit.Color (see Edit.Color on page 309). 

# 3.11 Dialogs

This section describes the different dialogs that are employed within Ozone. 

# 3.11.1 Breakpoint Properties Dialog

The Breakpoint Properties Dialog enables users to edit advanced breakpoint properties such as the trigger condition and the implementation type. The dialog can be accessed via the context menu of the Source Viewer, Disassembly Window or Breakpoints/Tracepoints Window. Breakpoint properties can also be set programmatically using actions Break.Edit (see Break.Edit on page 370) and Break.SetType (see Break.SetType on page 367). 

# State

Enables or disables the breakpoint. 

# Permitted Implementation

Sets the breakpoint’s permitted implementation type (see Break.SetType on page 367). 

# Skip Count

Program execution can only halt each Skip-Count+1 number of times the breakpoint is hit. Furthermore, the remaining trigger conditions must be met in order for program execution to halt at the breakpoint. 

# Reload

When unchecked, the skip count condition is deactivated as soon as the program halts at the breakpoint for the first time. 

# Task

Specifies the RTOS task that must be running in order for the breakpoint to be triggered. The RTOS task that triggers the breakpoint can be specified either via its name or via its ID. When the field is left empty, the breakpoint is taskinsensitive. 

# Condition

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0027_Condition_3c1dd511.jpg)


An integer-type or boolean-type symbol expression that must be met in order for program execution to halt at the breakpoint. When option “trigger when true” is selected, the expression must evaluate to a non-zero value in order for the breakpoint to be triggered. When option “trigger when changed” is selected, the breakpoint is triggered each time the expression value changed since the last time the breakpoint was encountered. 

# Extra Actions

Specifies the additional actions that are performed when the breakpoint is hit. The provided options are a text message that is printed to the Console Window, a message that is displayed within a popup dialog and a script function that is executed (see Project Script on page 226). 

# Note

Due to hardware limitations, executing a script function is not supported for data break points. 

# 3.11.2 Code Profile Export Dialog

The Code Profile Export Dialog is provided to save the application’s code profile to a text or a CSV file (see Code Profile Window on page 106). 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0028_3.11.2_Code_Profile_Export_Dialog_cdaef65c.jpg)



Code Profile Export Dialog


# Report Scope

Functions to be covered by the output file. 

# Tree View

Allows users to select the functions to be covered by the output file. 

# Output Format

Output file format. The default option “Report” generates a human-readable text file. The alternate option “CSV” generates a comma-separated values file that can be used with table-processing software such as excel. 

# CSV Format

Available when output file format is “CSV”. Specifies which program entities within the selected report scope are to be exported. For example, if the report scope contains a single file and the selected CSV format is “Instructions”, then a code profile report about all instructions within the selected file is generated. 

# Export File Paths

Specifies if absolute file paths (checked) or file names (unchecked) are to be exported. 

# Output File

Output file path. 

# 3.11.2.1 Commands

The functionality of the code profile export dialog can be accessed from script functions using command Export.CodeProfile on page 311. 

# 3.11.2.2 Code Profile Report

Shown below is the content of a text file generated by the Code Profile Export Dialog. 

Ozone Code Profile Report 

```txt
Project: C:/Examples/Board_686_STM32F407IG_embOS_Percepio
Application: C:/Examples/Board_686_STM32F407IG_embOS_Percepio
Date: 23 Nov 2016 
```

Code Coverage Summary 

<table><tr><td>Module/Function</td><td colspan="3">Source Lines</td><td colspan="3">Instructions</td></tr><tr><td>core_cm4.h</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>NVIC_SetPriority</td><td colspan="2">3 / 5</td><td>60.0%</td><td colspan="2">23 / 33</td><td>69.7%</td></tr><tr><td>SysTick_Config</td><td colspan="2">7 / 8</td><td>87.5%</td><td colspan="2">25 / 28</td><td>89.3%</td></tr><tr><td>Main.c</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>main</td><td colspan="2">4 / 11</td><td>36.4%</td><td colspan="2">19 / 45</td><td>42.2%</td></tr><tr><td>Total</td><td colspan="2">14 / 24</td><td>58.3%</td><td colspan="2">67 / 106</td><td>63.2%</td></tr></table>

Code Profile Summary 

<table><tr><td>Module/Function</td><td>Run Count</td><td>Load</td></tr><tr><td>core_cm4.h</td><td></td><td></td></tr><tr><td>NVIC_SetPriority</td><td>2</td><td>48</td></tr><tr><td>SysTick_Config</td><td>1</td><td>26</td></tr><tr><td>Main.c</td><td></td><td></td></tr><tr><td>main</td><td>1</td><td>20</td></tr><tr><td>Total</td><td>4</td><td>94</td></tr></table>

Code Profile Report Example 

# 3.11.3 Data Breakpoint Dialog

The Data Breakpoint Dialog enables users to place data breakpoints on global program variables and individual memory addresses. Please refer to Data Breakpoints on page 194 for further information on data breakpoints in Ozone. 

The dialog can be accessed from the context menu of the Breakpoints/Tracepoints window (see Breakpoints/Tracepoints Window on page 96) or from the context menu of the data symbol windows. 

# Data Location

The data location pane enables users to specify the memory address(es) to be monitored for IO accesses. When field “From Expression” is checked, the memory address results from the evaluation of a symbol expression (see Working With Expressions on page 205. Otherwise, the memory address is specified manually. The Mask field specifies the bits of the input address which are ignored when evaluating the location condition. An address mask of 0 monitors exactly and only the input address for IO accesses. An address mask of 0xFFFFFFFF monitors all memory addresses. 

# Access Condition

The access condition pane enables users to specify the type and size of a memory access that triggers the data breakpoint. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0029_Access_Condition_80b653d1.jpg)


# Value Condition

The value condition pane enables users to specify the memory data value required to trigger the data breakpoint. The mask field specifies the bits of the memory data value which are to be ignored when evaluating the condition. A value mask of 0 performs an exact match against the value entered within the “Value” field. A value mask of 0xFFFFFFFF matches any value and has the same effect as selecting “Ignored”. The value condition can be disabled by checking the “Ignored” field. 

# 3.11.3.1 Applying Changes

By pressing the OK button, a data breakpoint with the specified attributes is set in target hardware and added to the Breakpoints/Tracepoints Window. In case the debugger is disconnected from the target, the data breakpoint is added to the Breakpoints/Tracepoints Window and scheduled to be set in target hardware when the debug session is started. 

# Note

Due to hardware limitations, executing a script function, as is available for source- or instruction breakpoints, is not supported for data break points. 

# 3.11.4 Debug Settings Dialog

The Debug Settings Dialog enables users to configure J-Link/J-Trace related settings, such as the target model and the debug interface. The choice of debug interfaces also includes the connection to a GDB server. Refer to Project Wizard on page 35 for a description of these settings. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0030_3.11.4_Debug_Settings_Dialog_2f09a3bf.jpg)



Debug Settings Dialog


# 3.11.4.1 Opening the Debug Settings Dialog

The Debug Settings Dialog can be opened from the Tools Menu or by executing the command Tools.DebugSettings. 

# 3.11.4.2 Applying Changes

# Save To Project

By clicking the “Save To Project” button, the selected Debug settings are written to the project file and thereby applied persistently. 

# OK

By clicking the Ok button, the selected Debug settings are applied to the current session only. 

# 3.11.5 Disassembly Export Dialog

The Disassembly Export Dialog is provided to save the disassembly of arbitrary memory address ranges, including source code and symbol information, to CSV and assembly code files. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0031_3.11.5_Disassembly_Export_Dialog_5d3b661e.jpg)



Disassembly Export Dialog


# CSV

Disassembly data is exported in CSV format. 

# Assembly Code

Disassembly data is exported to a single recompilable GNU-syntax assembly code file. This option is currently only available when debugging on Cortex-M. 

The interrupt vector table is created based on a heuristic detecting the location and size of the vector table from the information in the ELF file. In some cases this heuristic does not yield the correct result. In that case you may specify the base address and size of the vector table by means of the system variables VAR_VECTORTABLE_ADDR and VAR_VEC-TORTABLE_SIZE. 

# Entity / Function

Selects the address range to be exported. 

# Remove Trailing NOPs at the end of functions

Indicates if “no-operation” instructions, emitted by the compiler for function alignment purposes, are to be filtered from the output. 

# 3.11.5.1 Exemplary Output

Shown below is an excerpt of a CSV file that was generated using the Disassembly Export Dialog. 

<table><tr><td>Address</td><td>Encoding</td><td>Length</td><td>Type</td><td>Opcode</td><td>Operands</td><td>Label</td><td>Source</td></tr><tr><td>8001340</td><td>B480</td><td>2</td><td>THUMB</td><td>PUSH</td><td>{R7}</td><td>_Dolnit</td><td>static void</td></tr><tr><td>8001342</td><td>B083</td><td>2</td><td>THUMB</td><td>SUB</td><td>SP, SP, #12</td><td></td><td></td></tr><tr><td>8001344</td><td>AF00</td><td>2</td><td>THUMB</td><td>ADD</td><td>R7, SP, #0</td><td></td><td></td></tr><tr><td>8001346</td><td>4B21</td><td>2</td><td>THUMB</td><td>LDR</td><td>R3, [0x080013CE]</td><td>$t</td><td>p = &amp;_SEC</td></tr><tr><td>8001348</td><td>607B</td><td>2</td><td>THUMB</td><td>STR</td><td>R3, [R7, #+0x04]</td><td></td><td></td></tr><tr><td>0800134A</td><td>687B</td><td>2</td><td>THUMB</td><td>LDR</td><td>R3, [R7, #+0x04]</td><td></td><td>p-&gt;MaxNur</td></tr><tr><td>0800134C</td><td>2202</td><td>2</td><td>THUMB</td><td>MOV</td><td>R2, #2</td><td></td><td></td></tr><tr><td>0800134E</td><td>611A</td><td>2</td><td>THUMB</td><td>STR</td><td>R2, [R3, #+0x10]</td><td></td><td></td></tr><tr><td>8001350</td><td>687B</td><td>2</td><td>THUMB</td><td>LDR</td><td>R3, [R7, #+0x04]</td><td></td><td>p-&gt;MaxNur</td></tr><tr><td>8001352</td><td>2202</td><td>2</td><td>THUMB</td><td>MOV</td><td>R2, #2</td><td></td><td></td></tr></table>


CSV content generated by the Disassembly Export Dialog 


# 3.11.6 Find In Files Dialog

The Find In Files Dialog enables users to search for text patterns within multiple source code documents. 

# Find What

Defines the search pattern. The search pattern is either a plain text, an expression containing wild cards (see Use Unix Style Wildcards) or a regular expression (see Use Regular Expressions), depending on the type of the search below. 

# Look In

Selects the source code documents that are to be included in the search (see File Search Scope on page 72). 

# Search Inline Assembly Code

Also search within source-inline assembly code lines. 

# Match Case

Specifies if the letter casing of the search pattern is relevant. 

# Match Whole Word

Specifies if a match must start and end at word boundaries. 

This setting is mutual exclusive with using wild cards and regular expressions. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0032_Match_Whole_Word_4d0cb874.jpg)


# Use Unix Style Wildcards

Indicates if the search pattern is to be interpreted as an expression containing wildcards. 

This setting is mutual exclusive with matching whole words and using regular expressions. 

# Use Regular Expressions

Indicates if the search pattern is to be interpreted as a regular expression. In that case, the search is conducted on the basis of a regular expression pattern match. 

This setting is mutual exclusive with matching whole words and using wild cards. 

# Show File Paths

Indicates if the file path of matches should be included in the search result. The search result is displayed within the Find Results Window (see Find Results Window on page 121). 

# Find All

Finds all occurrences of the search pattern in the selected search scope. The search result is printed to the Find Results Window. 

# Find Next/Previous

Finds the next/previous occurrence of the search pattern in the selected search scope. When a match is found, it is highlighted within the Source Viewer. After closing the Find 

In Files Dialog, the next/previous occurrence of the search pattern can be located using shortcut F3/Shift+F3. 

In Addtion, shortcut Ctrl+F3 is provided to locate the next occurrence of the word under the cursor without the need to open the Find In Files Dialog. 

# 3.11.6.1 File Search Scope

Find in files can be conducted in one of three search scopes. The desired search scope can be specified via the “Look In” selection box of the Find In Files Dialog. 

<table><tr><td>Search Scope</td><td>Description</td></tr><tr><td>Current Document</td><td>The search is conducted within the active document.</td></tr><tr><td>All Open Documents</td><td>The search is conducted within all documents that are open within the Source Viewer.</td></tr><tr><td>Current Project</td><td>The search is conducted within all source files used to compile the debuggee.</td></tr></table>

# 3.11.7 Find In Trace Dialog

The Find In Trace Dialog enables users to search for text patterns within the content of the Instruction Trace Window (see Instruction Trace Window on page 128). 

# Find what

Defines the search pattern. The search pattern is either a plain text, an expression containing wild cards (see Use Unix Style Wildcards) or a regular expression (see Use Regular Expressions), depending on the type of the search below. 

# Look where

Defines the text columns to include within the search. When a match spans multiple text columns, the checkboxes of these text columns must be checked in order for the match to be accounted. 

# Address

Defines if the address text column is included within the search. 

# Encoding

Defines if the instruction encoding text column is included within the search. 

# Assembly Code

Defines if the assembly code text column (including mnemonics, operands and assembly comments) is included within the search. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0033_Assembly_Code_e9de69f4.jpg)


# Source Code

Defines if the source code text column is included within the search. 

# Function Header

Defines if call frame header titles are included within the text search (see Call Frames). 

# Match Case

Specifies if the letter casing of the search pattern is relevant. 

# Match Whole Word

Specifies if a match must start and end at word boundaries. 

This setting is mutual exclusive with using wild cards and regular expressions. 

# Use Unix Style Wildcards

Indicates if the search pattern is to be interpreted as an expression containing wildcards. This setting is mutual exclusive with matching whole words and using regular expressions. 

# Use Regular Expressions

Indicates if the search pattern is to be interpreted as a regular expression. In that case, the search is conducted on the basis of a regular expression pattern match. 

This setting is mutual exclusive with matching whole words and using wild cards. 

# Find All

Finds all occurrences of the search pattern within the selected text columns. The search result is printed to the Find Results Window. 

# Find Next/Previous

Finds the next/previous occurrence of the search pattern within the selected text columns. When a match is found, it is highlighted within the Instruction Trace Window. After closing the Find In Trace Dialog, the next/previous occurrence of the search pattern can be located using shortcut F3/Shift+F3. 

In Addtion, shortcut Ctrl+F3 is provided to locate the next occurrence of the word under the cursor without the need to open the Find In Trace Dialog. 

# 3.11.8 Memory Dialog

The Memory Dialog is a multi-functional dialog that is used to: 

• Dump target memory data to a binary file 

• Download data from a binary file to target memory 

• Fill a target memory area with a specific value 

All values entered into the Memory Dialog are interpreted as hexadecimal numbers, even when not prefixed with “0x”. 

# 3.11.8.1 Save Memory Data

In its first application, the Memory Dialog is used to save target memory data to a binary file. 

# File

The destination binary file (*.bin) into which memory data should be stored. By clicking on the dotted button, a file dialog is displayed that lets users select the destination file. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0034_File_d486e9f8.jpg)


# Address

The addresses of the first byte stored to the destination file. Size The number of bytes stored to the destination file. 

# 3.11.8.2 Load Memory Data

In its second application, the Memory Dialog is used to write data from a binary file to target memory. 

# File

The binary file (*.bin) whose contents are to be written to target memory. By clicking on the dotted button, a file dialog is displayed that lets users choose the data file. 

# Address

The download address, i.e. the memory address that should store the first byte of the data content. 

# End Address / Size

The number of bytes that should be written to target memory starting at the download address. 

# 3.11.8.3 Fill Memory

In its third application, the Memory Dialog is used to fill a memory area with a specific value. 

# Fill Value

The fill value. 

# Width

The word width (i.e. the number of bytes) the fill value consumes. Sup-

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0035_Width_f7e1e4b8.jpg)


ported values are 1, 2, 3, 4 and 8 bytes. This allows for memory being filled byte- wordor double-word wise, and also supports filling frame buffers encoding a color in 3 bytes. 

# Address

The start and end addresses (inclusive) of the memory area. 

# End Address / Size

The size of the memory area. 

# 3.11.9 Instruction Trace Export Dialog

The Instruction Trace Export Dialog is provided to save the current instruction trace record to a CSV file. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0036_3.11.9_Instruction_Trace_Export_Dialog_3c17d0e6.jpg)



Instruction Trace Export Dialog


# Maximum Instruction Count

Maximum number of instructions to export. 

# Output File

Output file. 

# 3.11.9.1 Exemplary Output

Shown below is an excerpt of a CSV file that was generated using the Instruction Trace Export Dialog. 

<table><tr><td>Address</td><td>Encoding</td><td>Length</td><td>Type</td><td>Opcode</td><td>Operands</td><td>Label</td><td>Source</td></tr><tr><td>8001340</td><td>B480</td><td>2</td><td>THUMB</td><td>PUSH</td><td>{R7}</td><td>_Dolnit</td><td>static void</td></tr><tr><td>8001342</td><td>B083</td><td>2</td><td>THUMB</td><td>SUB</td><td>SP, SP, #12</td><td></td><td></td></tr><tr><td>8001344</td><td>AF00</td><td>2</td><td>THUMB</td><td>ADD</td><td>R7, SP, #0</td><td></td><td></td></tr><tr><td>8001346</td><td>4B21</td><td>2</td><td>THUMB</td><td>LDR</td><td>R3, [0x080013CE]</td><td>$t</td><td>p = &amp;_SEC</td></tr><tr><td>8001348</td><td>607B</td><td>2</td><td>THUMB</td><td>STR</td><td>R3, [R7, #+0x04]</td><td></td><td></td></tr><tr><td>0800134A</td><td>687B</td><td>2</td><td>THUMB</td><td>LDR</td><td>R3, [R7, #+0x04]</td><td></td><td>p-&gt;MaxNur</td></tr><tr><td>0800134C</td><td>2202</td><td>2</td><td>THUMB</td><td>MOV</td><td>R2, #2</td><td></td><td></td></tr><tr><td>0800134E</td><td>611A</td><td>2</td><td>THUMB</td><td>STR</td><td>R2, [R3, #+0x10]</td><td></td><td></td></tr><tr><td>8001350</td><td>687B</td><td>2</td><td>THUMB</td><td>LDR</td><td>R3, [R7, #+0x04]</td><td></td><td>p-&gt;MaxNur</td></tr><tr><td>8001352</td><td>2202</td><td>2</td><td>THUMB</td><td>MOV</td><td>R2, #2</td><td></td><td></td></tr></table>


CSV content generated by the Instruction Trace Export Dialog 


# 3.11.10 Project Load Diagnostics Dialog

The Project Load Diagnostics Dialog notifies users about erroneous project settings and other project loading issues, such as syntax errors. This dialog is only shown when required, and only during loading of a project file. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0037_3.11.10_Project_Load_Diagnostics_Dialog_902c66be.jpg)



Project Load Diagnostics Dialog


# 3.11.10.1 Project Load Diagnostics

For each issue encountered during project loading, an entry is added to the load diagnostics table. This entry provides a basic description of the issue and an index into Ozone’s application message table. The application message table usually provides further information about the issue (see Errors and Warnings on page 283). 

# 3.11.10.2 Suggested Fix-Ups

For each issue that the debugger knows how to resolve automatically, an entry is added to the fix-ups table. 

# 3.11.10.3 Buttons

# Apply selected fix-ups

Applies the selected fix-ups and updates the project file. 

# Edit Project File

Closes the dialog, cancels project loading and opens the project file within the Source Viewer. 

# Reload Project

Closes the dialog and reloads the project file. 

# Continue

Closes the dialog and continues project file loading. 

# Cancel

Closes the dialog and unloads the project. 

# 3.11.11 Snapshot Dialog

The snapshot dialog enables users to save and load debug snapshots (see Debug Snapshots on page 215). The dialog has two display modes: a “save snapshot” and a “load snapshot” mode. 

# 3.11.11.1 Load Snapshot

When opened in load mode, the snapshot dialog informs about basic properties of the snapshot to be loaded, such as the employed target device and program file. The snapshot dialog can be opened in load mode from the Debug Menu or by executing command Debug.LoadSnapshot. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0038_3.11.11.1_Load_Snapshot_aea65b14.jpg)


# Snapshot Load Diagnostics

A requirement for the successful restoration of a debug session from a snapshot is that the snapshot settings match the project settings. In particular, the program file must binary-match the program file at the time the snapshot was saved. When any mismatches occur, the snapshot load diagnostics dialog will be shown to inform the user. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0039_Snapshot_Load_Diagnostics_e9d9ca90.jpg)


# 3.11.11.2 Save Snapshot

When opened in save mode, the snapshot dialog enables users to define what data will be saved to the snapshot. In particular, the dialog provides two sub-dialogs that allow to define what components of the system state, i.e. which target memory regions and registers, are to be saved. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0040_3.11.11.2_Save_Snapshot_57327444.jpg)


The snapshot dialog can be opened in save mode from the Debug Menu or by executing command Debug.SaveSnapshot. 

# 3.11.11.3 Memory Selection

The “Memory Selection” sub-dialog of the snapshot dialog enables users to define the target memory regions to be stored to the snapshot. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0041_3.11.11.3_Memory_Selection_23f215b5.jpg)


# Import

Adds the memory regions defined by an Embedded Studio memory map file to the list. 

# Restore Defaults

Resets to the default configuration, which is: 

• all FLASH and RAM region defined for the target by J-Link/J-Trace. 

• all ELF program data sections with the allocatable flag (A) set. 

# Save to Project

Applies changes persistently by writing them to the user file of the project. 

# Ok

Applies changes to the current session only. 

# 3.11.11.4 Register Selection

The “Register Selection” sub-dialog of the snapshot dialog enables users to define the target registers to be stored to the snapshot. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0042_3.11.11.4_Register_Selection_791cd584.jpg)


Users may save CPU registers and peripheral registers to the snapshot, although only CPU registers will be automatically restored when the snapshot is loaded (see Advanced System Restore on page 215). 

# Save to Project

Applies changes persistently by writing them to the user file of the project. 

# Ok

Applies changes to the current session only. 

# 3.11.12 Semihosting Settings Dialog

The semihosting settings dialog enables users to conveniently edit any of the semihosting settings described in section Project.ConfigSemihosting on page 345. The dialog can be opened from the tools menu or the context menu of the Terminal Window (see Terminal Window on page 162). An elaborate description of Ozone’s semihosting facility can be found in section Semihosting on page 200. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0043_3.11.12_Semihosting_Settings_Dialog_9544bb7d.jpg)


# Save to Project

Applies changes persistently by writing them to the user file of the project. 

# OK

Applies changes to the current session only. 

# 3.11.13 System Variable Editor

Ozone defines a set of system variables that control project-specific behavioral aspects of the debugger. The System Variable Editor lets users observe and edit these variables in a tabular fashion. A description of each system variable is provided by section System Variable Identifiers on page 277. 


System Variable Editor


# 3.11.13.1 Opening the System Variable Editor

The System Variable Editor can be opened from the Main Menu (Edit → System Variables) or by executing command Tools.SysVars. 

# 3.11.13.2 Editing System Variables Programmatically

The command Edit.SysVar on page 309 is provided to manipulate system variables within script functions or at the command prompt (see Command Prompt on page 111). 

# 3.11.13.3 Applying Changes

# Save To Project

By clicking the “Save To Project” button, the displayed system variable state is written to the project file and thereby applied persistently. 

# Ok

By clicking the Ok button, the selected J-Link settings are applied to the current session only. 

# 3.11.14 Trace Settings Dialog

The Trace Settings Dialog enables the user to configure the available trace input sources. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0044_3.11.14_Trace_Settings_Dialog_c6991bb1.jpg)


![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0045_3.11.14_Trace_Settings_Dialog_03e543c4.jpg)


# Trace Source

Selects the trace source to be used: 

<table><tr><td>Trace Source</td><td>Description</td></tr><tr><td>Trace Pins</td><td>Instruction Trace (ETM) data is read realtime-continuously from the target&#x27;s trace pins and supplied to Ozone&#x27;s Trace Windows. This option requires a J-Trace debug probe to be employed (see Streaming Trace on page 197).</td></tr><tr><td>Trace Buffer</td><td>Instruction Trace (ETM) data is read from the target&#x27;s trace data buffer and supplied to Ozone&#x27;s Trace Windows.</td></tr><tr><td>SWO</td><td>&quot;Printf-type&quot; textual application (ITM) data is read via the SWO channel and supplied to Ozone&#x27;s Terminal Window on page 162.</td></tr></table>

For detailed information on ETM and ITM trace and how to set up your hardware and software accordingly, please consult the J-Link User Guide . 

# Note

The simultaneous use of multiple trace sources in Ozone is currently not supported. 

# Timestamps (Trace Pins, SWO)

Specifies if the target is to output cycle counters (instruction execution timestamps) multiplexed with the pin trace. The cycle counters are employed by various debug windows to present users with information about the CPU time spend inside individual program entities. 

# CPU Frequency (Trace Pins)

Specifies the constant conversion factor to use when converting cycle counters to time values and vice versa. 

# Trace Port Width (Trace Pins)

Specifies the number of trace pins comprising the target’s trace port (see Project.SetTracePortWidth on page 348). 

# Maximum Instruction Count (Trace Pins)

The maximum number of instructions that are read from the selected trace source before readout is stopped. 

# Trace Timing (Trace Pins)

Specifies the software delays to be applied to the individual trace port data lines. This essentially performs a software phase correction of the trace port’s data signals (see Project.Set-TraceTiming on page 348). 

# CPU frequency (SWO)

Specifies the core frequency of the target in Hz. (see Project.ConfigSWO on page 349). 

# SWO Frequency (SWO)

Specifies the signal frequency of the SWO trace interface in Hz. (see Project.ConfigSWO on page 349). 

# Data from stimulus ports (SWO)

Specifies the stimulus ports that are used for transferring SWO data. (see Edit.SysVar using argument VAR_SWO_PORTMASK). 

# 3.11.14.1 Opening the Trace Settings Dialog

The Trace Settings Dialog can be opened from the Main Menu (Edit → Trace Settings) or by executing command Tools.TraceSettings. 

# 3.11.14.2 Applying Changes

# Save To Project

By clicking the “Save To Project” button, the selected trace settings are written as Ozone commands to the project file and thereby applied persistently. 

# Ok

By clicking the Ok button, the selected trace settings are applied to the current session only. 

# 3.11.15 User Preference Dialog

The User Preference Dialog provides multiple user-specific options. In particular, fonts, colors and switchable items such as line numbers and sidebars can be customized. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0046_3.11.15_User_Preference_Dialog_6aa5cb59.jpg)



User preference dialog


# 3.11.15.1 Opening the User Preference Dialog

The User Preference Dialog can be opened from the Main Menu (Edit → Preferences) or by executing command Tools.Preferences (see Tools.Preferences on page 307). 

# 3.11.15.2 Dialog Components

# Page Navigator

The Page Navigator on the left side of the User Preference Dialog displays the available settings pages grouped into two categories: general and appearance. Each settings page applies to a single or multiple debug information windows, as indicated by the page name. 

# Settings Pane

The Settings Pane on the right side of the User Preference Dialog displays the settings associated with the selected page. 

# 3.11.15.3 General Application Settings

This settings page lets users adjust general application settings. 

<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Open the most recent project on startup</td><td>When set, the most recent project is opened when the debugger is started. When unset, a welcome screen is displayed when the debugger is started.</td></tr><tr><td>Show a popup dialog when project settings are erroneous</td><td>When set, a popup dialog is displayed when the project file contains errors or inconsistent settings.</td></tr><tr><td>Show progress bar while running</td><td>When set, a moving progress bar is animated within Ozone's status bar area while the program is executing.</td></tr><tr><td>Show dialog option “Do not show again”</td><td>When set, popup-dialogs contain a checkbox that enables users to stop the dialog from popping up.</td></tr><tr><td>Reset all dialog options “do not show again”</td><td>When set, the users choice for all dialog options “Do not show again” is reset when the preference dialog is closed.</td></tr><tr><td>Show tooltips</td><td>Toggles the display of mouse-over tooltips.</td></tr><tr><td>Append type signatures to function names</td><td>When set, type signatures are appended to function names.</td></tr><tr><td>Prepend class names to C++ member functions</td><td>When set, C++ member functions are prefixed with the class name.</td></tr><tr><td>Allow automatic creation of output directory paths</td><td>When set, directory paths are automatically created as necessary for file output operations.</td></tr><tr><td>Disable target exception dialog</td><td>When set, a CPU fault does not cause the target exception dialog to pop up.</td></tr><tr><td>Block Separator</td><td>Separator character used to delimit blocks within the display texts of large integer numbers.</td></tr></table>

# 3.11.15.4 Call Stack Window Settings

<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Callstack layout</td><td>Selects if the current frame is displayed on top or at the bottom of the call stack.</td></tr><tr><td>Callstack depth limit</td><td>Maximum number of frames that are displayed within the Call Stack Window.</td></tr><tr><td>Show parameter names/values/types</td><td>When set, the display text of a call frame is augmented with the names/values/types of the parameters of the affiliated function.</td></tr></table>

# 3.11.15.5 Call Graph Window Settings

<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Group by root functions</td><td>When set, the call graph window contains an (expandable) entry for each root function of the program. When unset, the top level contains an entry for each program function.</td></tr></table>

# 3.11.15.6 Code Profile Window Settings

<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Highlight source code lines</td><td>When set, source code text is syntax-highlighted.</td></tr><tr><td>Highlight assembly code</td><td>When set, assembly code is syntax-highlighted.</td></tr><tr><td>Show instruction encodings</td><td>When set, instruction encodings are syntax-high-lighted.</td></tr><tr><td>Show source line numbers</td><td>When set, source line numbers are prefixed to source code text lines.</td></tr><tr><td>Show breakpoints</td><td>When set, breakpoint indicators are displayed.</td></tr></table>

# 3.11.15.7 Console Window Settings

<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Show timestamps</td><td>When set, all messages logged to the Console Window are prefixed with a time stamp.</td></tr></table>

# 3.11.15.8 Data Sampling Window Settings

<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Data limit</td><td>Data limit, in KB, of the data sampling window. When the data limit is surpassed, the oldest data is overwritten.</td></tr></table>

# 3.11.15.9 Disassembly Window Settings

<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Show source</td><td>When set, the assembly code is augmented with source code text to improve readability.</td></tr><tr><td>Show labels</td><td>When set, the assembly code is augmented with labels to improve readability.</td></tr><tr><td>Show breakpoint bar</td><td>Toggles the breakpoint bar (see Breakpoint Bar on page 54).</td></tr><tr><td>Show execution counters</td><td>Toggles instruction execution counters (see Code Execution Counters on page 55).</td></tr><tr><td>Show instruction encodings</td><td>Toggles instruction encodings.</td></tr><tr><td>Show pseudo instructions</td><td>When set, pseudo instruction syntax is preferred over normal syntax within disassembly.</td></tr><tr><td>Register name format</td><td>Selects the register name format.</td></tr><tr><td>Hide mapping symbol labels</td><td>Specifies if mapping symbol labels should be hidden from disassembly.</td></tr></table>

# 3.11.15.10 Instruction Trace Window Settings

<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Show instruction encodings</td><td>Toggles instruction encodings.</td></tr><tr><td>Timestamp Format</td><td>Selects the time stamp format (see Trace Time-stamp Formats on page 269).</td></tr><tr><td>Sync With Code</td><td>Specifies if the row selection is synchronized with the code windows (see Backtrace Highlighting on page 129).</td></tr></table>

# 3.11.15.11 Power Sampling Window Settings

<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Maximum sample count</td><td>Maximum number of samples than can be processed and displayed by the Power Sampling Window.</td></tr></table>


3.11.15.12 Source Viewer Settings


<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Show breakpoint bar</td><td>Toggles the breakpoint bar (see Breakpoint Bar on page 54).</td></tr><tr><td>Show expansion indicators</td><td>Toggles expansion indicators.</td></tr><tr><td>Show execution counters</td><td>Toggles execution counters (see Code Execution Counters on page 55).</td></tr><tr><td>Show instruction encodings</td><td>Toggles instruction encodings within inline assembly code text lines.</td></tr><tr><td>Lock header bar</td><td>When set, the header bar is visible at all times. When unset, the header bar is only visible when hovered with the mouse.</td></tr><tr><td>Indent inline assembly code</td><td>When set, inline assembly code text lines are in-dented in relation to the affiliated source statement.</td></tr><tr><td>Document editing restriction</td><td>Selects when editing of source code documents is disabled.</td></tr><tr><td>Line number frequency</td><td>Selects the frequency of source code text lines that display line numbers.</td></tr><tr><td>Tab Spacing</td><td>Number of white spaces drawn for each tabulator in the source text.</td></tr></table>


3.11.15.13 Table Window Settings


<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Show text value for...</td><td>By setting a data type&#x27;s option to yes, all symbols of this data type display their value in the format &quot;&lt;number&gt; (&quot;) instead of just &quot;.</td></tr><tr><td>Globally hide filter bars</td><td>When set, the display of table filter bars is globally disabled (see Filter and Total Value Bars on page 59).</td></tr><tr><td>Globally hide total value bars</td><td>When set, the display of total value bars is globally disabled (see Filter and Total Value Bars on page 59).</td></tr><tr><td>Symbol member count display limit</td><td>Maximum number of members that are displayed for complex-type symbols such as arrays.</td></tr><tr><td>String display limit</td><td>The maximum number of characters that are displayed for strings.</td></tr><tr><td>Hide C++ class member functions</td><td>Do not display C++ class member functions.</td></tr><tr><td>Resize column when item is expanded</td><td>Adjust the column size when a table item is expanded.</td></tr><tr><td>Resize column when item is collapsed</td><td>Adjust the column size when a table item is collapsed.</td></tr></table>


3.11.15.14 Terminal Window Settings


<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Suppress control characters</td><td>When set, non-printable and control characters are filtered from IO data prior to terminal output (see User Preference Identifiers on page 273).</td></tr><tr><td>Horizontal tabulator width</td><td>The tabulator width to be used when displaying tab characters in the terminal window.</td></tr><tr><td>Clear window when program is reset</td><td>When set, the window's text area is cleared following each program reset.</td></tr><tr><td>Data limit (KB)</td><td>Data limit, in KB, of the Terminal Window.</td></tr><tr><td>Zero-terminate input</td><td>When set, a string termination character (\0) is appended to terminal input before the input is sent to the debuggee.</td></tr><tr><td>Echo input</td><td>When set, each terminal input is appended to the terminal window's text area.</td></tr><tr><td>Newline input termination format</td><td>Selects the type of line break to be appended to terminal input before the input is send to the debuggee (see Newline Formats on page 269).</td></tr></table>

# 3.11.15.15 Timeline Window Settings

<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Cursor labels</td><td>Selects the cursor labels to be displayed</td></tr><tr><td>Mouse wheel action</td><td>Selects the action to be performed when the mouse wheel is scrolled (scroll time-axis, scroll Y-axis, zoom time-axis, zoom Y-axis, none)</td></tr><tr><td>Time origin</td><td>Selects the time origin (CPU halt, program start)</td></tr><tr><td>Auto scroll</td><td>Selects the auto-scrolling behavior(do not auto scroll, auto scroll while program is running)</td></tr><tr><td>Clear event</td><td>Selects the debug event upon which the timeline is cleared (see Clear Event).</td></tr></table>

# 3.11.15.16 Appearance Settings

On the appearance settings pages, fonts and colors of a particular window or window group can be adjusted. Within the window group “Application”, the default appearance settings for all windows and dialogs can be specified. 

# Fonts

Lets users adjust individual fonts of the window or window group. 

# Colors

Lets users adjust individual colors of the window or window group. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0047_Colors_5beff8fc.jpg)


# 3.11.15.17 Specifying User Preferences Programmatically

Each setting provided by the User Preference Dialog is affiliated with an user action. User preference actions allow users to change the preference from a script function or at the command prompt. The table below gives an overview of the available user preference actions. 

<table><tr><td>User Preference Category</td><td>Affiliated User Action(s)</td></tr><tr><td>General Settings</td><td>Edit.Preference (see Edit.Preference on page 308)</td></tr><tr><td>Appearance Settings</td><td>Edit.Color (see Edit.Color on page 309) and Edit.Font (see Edit.Font on page 310)</td></tr></table>

# 3.11.16 Quick Find Widget

The Quick Find Widget is a pop-up screen that facilitates locating program symbols and text patterns. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0048_3.11.16_Quick_Find_Widget_de5b572c.jpg)


![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0049_3.11.16_Quick_Find_Widget_9236ba0b.jpg)


Quick Find Widget in text mode (left) and symbol mode (right). 

# How to use the quick find widget

As letters are typed into the input box, the list of match suggestions updates and shrinks. The user selects the desired match via the arrow keys and upon pressing return, the selected match will be shown and highlighted within its containing debug window. 

# 3.11.16.1 Search Modes

The search mode of the Quick Find Widget can be selected using keyboard shortcuts or the toolbar at the top. 

<table><tr><td>Mode</td><td>Hotkey</td><td>Initial Match List Content</td></tr><tr><td>Find Text</td><td>Ctrl+F</td><td>All text lines of the active document.</td></tr><tr><td>Find Function</td><td>Ctrl+M</td><td>All functions.</td></tr><tr><td>Find Global Data</td><td>Ctrl+J</td><td>All global variables.</td></tr><tr><td>Find Source File</td><td>Ctrl+K</td><td>All source code files.</td></tr></table>

# 3.11.16.2 Text Search Options

When in text search mode, additional search options are provided via the toolbar below the find text line: 

<table><tr><td>Search Option</td><td>Description</td></tr><tr><td>Match case</td><td>The search is case sensitive.</td></tr><tr><td>Match whole word</td><td>Matching text must begin and end at word boundaries. This setting is mutual exclusive with using wild cards and regular expressions.</td></tr><tr><td>Use Unix Style Wildcards</td><td>The input text is interpreted as an expression containing wildcards. This setting is mutual exclusive with matching whole words and using regular expressions.</td></tr><tr><td>Use regular expression</td><td>The input text is interpreted as a regular expression. This setting is mutual exclusive with matching whole words and using wild cards.</td></tr><tr><td>Include inline assembly code</td><td>The search includes the active document’s inline assembly code lines.</td></tr></table>

Furthermore, text search mode provides two buttons to toggle the “Matches” and “Current Match” panes in the toolbar below the find text line. 

# 3.11.17 Quick Watch Dialog

The Quick Watch Dialog enables users to observe the value of the expression under the cursor (see Working With Expressions on page 205). 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0050_3.11.17_Quick_Watch_Dialog_3e2d14d7.jpg)


Quick Watch Dialog showing a symbol expression. 

# How to use the Quick Watch Dialog

The Quick Watch Dialog can be brought up by pressing hotkey Shift+F9 while the text cursor is over the expression/symbol to be evaluated. A recently evaluated expression can be select from the drop-down box. The values of symbols and member symbols can be edited by double-clicking on a table row or by pressing spacebar. 

# 3.11.17.1 Context Menu

The context menu of the Quick Watch Dialog provides options to select the display mode of all or individual items. In addition, the context menu of the table header row enables to toggle individual table columns. 

# Chapter 4

# Debug Information Windows

This chapter provides individual descriptions of Ozone’s debug information windows, starting with the Breakpoint Window. 

# 4.1 Breakpoints/Tracepoints Window

Ozone’s Breakpoints/Tracepoints Window lists all breakpoints, data breakpoints, tracepoints and vector catches that have been set by the user during the current debug session. 

<table><tr><td colspan="4">Break &amp; Tracepoints</td></tr><tr><td></td><td>Type</td><td>Location</td><td>Extras</td></tr><tr><td>✓</td><td>Code</td><td>OS_StartLEDBlink.c: 113</td><td>Task HP Task, Type=Flash, a = _FuncA(a, 0);</td></tr><tr><td>✓</td><td>Data</td><td>OS_Running</td><td>Write, Automatic</td></tr><tr><td>✓</td><td>Trace Start</td><td>OS_StartLEDBlink.c: 126</td><td></td></tr><tr><td>✓</td><td>Trace Stop</td><td>OS_StartLEDBlink.c: 127</td><td></td></tr><tr><td colspan="4"></td></tr><tr><td>✓</td><td>Vector Catch</td><td colspan="2">Description</td></tr><tr><td>✓</td><td>Reset</td><td colspan="2">Vector catch on core reset</td></tr><tr><td>☐</td><td>MemManage</td><td colspan="2">Vector catch on memory management faults</td></tr><tr><td>☐</td><td>UsageFault_Coprocessor</td><td colspan="2">Vector catch on fault access to coprocessor that is not present</td></tr><tr><td>✓</td><td>UsageFault_CheckingError</td><td colspan="2">Vector catch on usage fault enabled checking errors</td></tr><tr><td>☐</td><td>UsageFault_StateError</td><td colspan="2">Vector catch on usage fault state errors</td></tr><tr><td>☐</td><td>BusFault</td><td colspan="2">Vector catch on bus error</td></tr><tr><td>☐</td><td>HandlerFault</td><td colspan="2">Vector catch on interrupt/exception service errors</td></tr><tr><td>✓</td><td>HardFault</td><td colspan="2">Vector catch on hard fault</td></tr></table>

Breakpoints window showing the state of breakpoints (top) and vector catches (bottom). 

For reasons of simplicity, the terms breakpoint and tracepoint are used interchangeably in this section. 

# 4.1.1 Breakpoint Properties

The Breakpoint Window displays the following information about breakpoints: 

<table><tr><td>Column</td><td>Description</td></tr><tr><td>State</td><td>Indicates if the breakpoint is enabled or disabled.</td></tr><tr><td>Type</td><td>One of CODE, DATA, TRACE_START and TRACE_STOP.</td></tr><tr><td>Location</td><td>Source code or instruction address location of the breakpoint.</td></tr><tr><td>Extras</td><td>Lists all advanced breakpoint properties that are set to non-default values. Advanced breakpoint properties are summarized in Advanced Breakpoint Properties on page 192 and Data Breakpoint Attributes on page 194. Tracepoints do not carry advanced properties.</td></tr></table>

# 4.1.2 Breakpoint Dialog

The breakpoint dialog enables users to place breakpoints on: 

Machine instructions 

Source lines 

Functions and other code symbols such as assembly code labels 

# Source Line Input

Source code lines are specified in a predefined format (see Source Code Location Descriptor on page 264). 

# Opening the Breakpoint Dialog

The Breakpoint Dialog can be accessed via the con-

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0051_Opening_the_Breakpoint_Dialog_ca48094f.jpg)


text menu of the Breakpoint Window. 

# 4.1.3 Derived Breakpoints

Source breakpoints can be expanded in order to reveal their derived instruction breakpoints. 

# 4.1.4 Vector Catches

The list of supported vector catches and their states are shown within a separate table of the Breakpoint Window (see title figure). The context menu of this table hosts the following actions: 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0052_4.1.4_Vector_Catches_750f613c.jpg)


# Set/Clear

Sets or clears the selected vector catch. 

# Clear All

Clears all vector catches. 

# Vector Catches

Shows or hides the vector catch table. 

# 4.1.5 Context Menu

The Breakpoint Window’s context menu hosts the following actions (see Breakpoint Actions on page 290): 

# Clear

Clears the selected breakpoint. 

# Enable / Disable

Enables or disables the selected breakpoint. 

# Edit

Edits advanced properties of the selected Breakpoint such as its trigger condition (see Breakpoint Properties Dialog on page 63). 

# Show Source

Displays the source code line associated with the selected breakpoint. This action can also be triggered by double-clicking a table row. 

# Show Disassembly

Displays the assembly code line associated with the selected breakpoint. 

# Set Breakpoint...

Opens the Breakpoint Dialog (see Breakpoint Dialog on page 96). 

# Set Data Breakpoint...

Opens the Data Breakpoint Dialog (see Data Breakpoint Dialog on page 67). 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0053_Set_Data_Breakpoint_a9f10193.jpg)


# Set Tracepoint...

Opens the Tracepoint Dialog. 

# Enable All

Enables all breakpoints. The vector catches remain untouched. 

# Disable All

Disables all breakpoints. The vector catches remain untouched. 

# Clear All

Clears all breakpoints. 

# Filter Bar

Shows or hides the filter bar. 

# Vector Catches

Shows or hides the vector catch table. 

# Export

Opens a file dialog that enables users to export the table content to a CSV file. This action can also be executed from the project script using command Window.Export. 

# 4.1.6 Editing Breakpoints and Vector Catches Programmatically

Ozone provides multiple user actions that allow users to edit breakpoints from script code or from the command prompt (see Breakpoint Actions on page 290 and Trace Actions on page 297). 

User action Break.SetVectorCatch (see Break.SetVectorCatch on page 376) is provided to set and clear vector catches within script functions or plugins. 

# 4.1.7 Table Window

The Breakpoint Window shares multiple features with other table-based debug information windows (see Table Windows on page 58). 

# 4.2 Call Graph Window

Ozone’s Call Graph Window informs about function call paths and stack usages. 

<table><tr><td colspan="8">Call Graph</td></tr><tr><td>Name</td><td>Stack Total ▼</td><td>Stack Local</td><td>Code Total</td><td>Code Local</td><td>Depth</td><td>Called From</td><td>Call Site PC</td></tr><tr><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td></td></tr><tr><td>LCD_FillPolyLine</td><td>504</td><td>464</td><td>590</td><td>590</td><td>4</td><td></td><td></td></tr><tr><td>LCD_SetTextColor</td><td>8</td><td>8</td><td>26</td><td>26</td><td>0</td><td>stm324xg_eva</td><td>0800 B4A8</td></tr><tr><td>LCD_DrawLine</td><td>32</td><td>24</td><td>126</td><td>126</td><td>2</td><td>stm324xg_eva</td><td>0800 B632</td></tr><tr><td>LCD_SetCursor</td><td>8</td><td>8</td><td>28</td><td>28</td><td>1</td><td>stm324xg_eva</td><td>0800 B200</td></tr><tr><td>LCD_WriteRe</td><td>0</td><td>0</td><td>10</td><td>10</td><td>0</td><td>stm324xg_eva</td><td>0800 AF30</td></tr><tr><td>LCD_WriteRAM</td><td>0</td><td>0</td><td>12</td><td>12</td><td>0</td><td>stm324xg_eva</td><td>0800 B212</td></tr><tr><td>LCD_WriteRAM</td><td>0</td><td>0</td><td>8</td><td>8</td><td>0</td><td>stm324xg_eva</td><td>0800 B22B</td></tr><tr><td>PutPixel</td><td>40</td><td>8</td><td>40</td><td>40</td><td>3</td><td>stm324xg_eva</td><td>0800 B644</td></tr><tr><td>prvTimerTask</td><td>296+</td><td>56</td><td>2 216+</td><td>416</td><td>9 + FP</td><td></td><td></td></tr><tr><td>vTaskSuspendAll</td><td>0</td><td>0</td><td>22</td><td>22</td><td>0</td><td>timers.c:542</td><td>0800 100E</td></tr><tr><td>prvSampleTimeNov</td><td>240+</td><td>40</td><td>1 800+</td><td>184</td><td>8 + FP</td><td>timers.c:549,</td><td>0800 100E</td></tr><tr><td>xTaskGetTickCo</td><td>0</td><td>0</td><td>12</td><td>12</td><td>0</td><td>timers.c:628</td><td>0800 OF24</td></tr><tr><td>uxListRemove</td><td>0</td><td>0</td><td>42</td><td>42</td><td>0</td><td>timers.c:632</td><td>0800 OF4E</td></tr><tr><td></td><td>N/A</td><td>N/A</td><td>0</td><td>0</td><td>0</td><td>timers.c:632</td><td>0800 OF56</td></tr><tr><td>vListInsert</td><td>8</td><td>8</td><td>54</td><td>54</td><td>0</td><td>timers.c:632</td><td>0800 OF6E</td></tr></table>

# 4.2.1 Overview

Each table row of the Call Graph Window provides information about a single function call. The top-level rows of the call graph are populated with the program’s entry point functions. Individual functions can be expanded in order to reveal their callees. 

# 4.2.2 Setup

In order to obtain correct output when debugging applications that include custom instructions, a disassembly support plugin must have been loaded (see Project.SetDisassembly-Plugin on page 343). 

# 4.2.3 Table Columns

# Name

Name of the function. 

# Stack Total

The maximum amount of stack space used by any call path that originates at the function, including the function’s local stack usage. 

# Stack Local

The amount of stack space used exclusively by the function. 

# Code Total

The maximum code size of any call path that originates at the function, including the function’s local code size. 

# Code Local

The function’s code size, including code-inline data pools if present. 

# Depth

The maximum length of any non-recursive call path that originates at the function. 

# Called From

Source code location of the function call. 

# Call Site PC

Instruction memory location of the function call. 

# Note

Instruction-level information may not be accessible to Ozone before debug session startup completion (see Startup Completion Point on page 188). Ozone will display a warning sign next to table values which may be unavailable due to this reason. 

# 4.2.4 Uncertain Values

A plus (+) sign that follows a table value indicates that the value is not exact but rather a lower bound estimate of the true value. A trailing “R” or “FP” further indicates the reason for the uncertainty. R stands for recursion and FP stands for function pointer call. 

# 4.2.5 Recursive Call Paths

In order to obtain meaningful values for recursive call paths, the Call Graph Window only evaluates these paths up to the point of recursion. This means that the total stack usage and depth values obtained for recursive call paths are only lower bound estimates of the true values (see Uncertain Values on page 100). 

# 4.2.6 Function Pointer Calls

The Call Graph Window is able to detect function calls via function pointers. Currently, these calls are restricted to be leaf nodes of the call graph. A function pointer call is indicated by the display name “<fp-call>”. 

# 4.2.7 Table Window

The Call Graph Window shares multiple features with other table-based debug information windows provided by Ozone (see Table Windows on page 58). 

# 4.2.8 Context Menu

# Set/Clear Breakpoint

Sets or clears a breakpoint on the selected function. 

# Show Call Site

Displays the call location of the selected function within the Source Viewer (see Source Viewer on page 156). This action can also be triggered by double-clicking a table row. 

# Show Implementation

Displays the implementation of the se-

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0054_Displays_the_implementation_of_the_se-_a1804e35.jpg)


lected function within the Source Viewer (see Source Viewer on page 156). 

# Show path with max stack usage

Expands all table rows on the call path with the highest stack usage. 

# Expand All / Collapse All

Expands or collapses all top-level entry point functions. 

# Group By Root Functions

Indicates if the top-level shows root functions only, i.e. functions that are not called by any other functions. If unchecked, the top level shows all program functions. 

# Group Callees

Displays all calls made to the same function as a single table row. 

# Filter Bar / Total Value Bar

Toggles the named table header bar. 

# Export

Opens a file dialog that enables users to export the table content to a CSV file. This action can also be executed from the project script using command Window.Export. 

# 4.2.9 Call Graph Window Preferences

Section Call Graph Window Settings on page 87 lists all user preference settings pertaining to the Call Graph Window. 

# 4.3 Call Stack Window

Ozone’s Call Stack Window displays the function call sequence that led to the current program execution point. 

<table><tr><td colspan="5">Call Stack</td></tr><tr><td>Function</td><td>Stack Frame</td><td>Source</td><td>PC</td><td>Return Address</td></tr><tr><td>→ _FuncC (int c=1)</td><td>8 @ 1000 FED0</td><td>main.c:61:10</td><td>0800 0736</td><td>R14: 0800 074B</td></tr><tr><td>_FuncB (int b=1)</td><td>16 @ 1000 FED8</td><td>main.c:72:10</td><td>0800 0746</td><td>[1000 FEE4] : 080</td></tr><tr><td>_FuncA (int a=1)</td><td>16 @ 1000 FEE8</td><td>main.c:83:10</td><td>0800 0760</td><td>[1000 FEF4] : 080</td></tr><tr><td>SVC_Handler (void)</td><td>8 @ 1000 FEF8</td><td>main.c:132:7</td><td>0800 07B8</td><td>[1000 FEFC] : FFE</td></tr><tr><td></td><td>32 @ 1000 FFA8</td><td></td><td>FFFF FFFD</td><td>[1000 FFC0]+2: 0</td></tr><tr><td>_CallSupervisorIn0 (int Level=2)</td><td>8 @ 1000 FFC8</td><td>main.c:98:1</td><td>0800 077E</td><td>[1000 FFBC] : 080</td></tr><tr><td>_CallSupervisorIn1 (int Level=1)</td><td>16 @ 1000 FFD0</td><td>main.c:108:3</td><td>0800 0790</td><td>[1000 FFDC] : 080</td></tr><tr><td>_CallSupervisorIn2 (int Level=0)</td><td>16 @ 1000 FFE0</td><td>main.c:120:3</td><td>0800 07A8</td><td>[1000 FFEC] : 080</td></tr><tr><td>main (void)</td><td>16 @ 1000 FFF0</td><td>main.c:157:7</td><td>0800 07FC</td><td>[1000 FFFC] : 080</td></tr><tr><td>start()</td><td>0 @ 1001 0000</td><td>thumb_crt0.s:272</td><td>0800 028E</td><td></td></tr><tr><td colspan="5">Top of stack - no unwinding symbols at 0x0800028E</td></tr></table>

# 4.3.1 Overview

The topmost row of the Call Stack Window informs about the current program execution point. Each of the other rows display information about a function call that led to the current program execution point. In the illustration above, the second row informs about the call site where function _FuncB called function _FuncC. 

The preference “Callstack Layout” for the Call Stack Window allows to reverse the order of rows such that the current program execution point is displayed at the bottom, not the top. Changing that preference is also possible via the context menu of the call stack window. 

# 4.3.2 Table Columns

The Call Stack Window provides the following information about function call sites: 

<table><tr><td>Table Column</td><td>Description</td></tr><tr><td>Function</td><td>The calling function&#x27;s name.</td></tr><tr><td>Stack Info</td><td>Size and position of the stack frame of the calling function.</td></tr><tr><td>Source</td><td>Source code location of the function call.</td></tr><tr><td>PC</td><td>Instruction address of the function call.</td></tr><tr><td>Return Address</td><td>PC that will be attained when the program returns from the function call. This field is displayed as “location:value”, where “location” is the target data location of the return address.</td></tr></table>

# Note

A call site that the debugger cannot affiliate with a source code line is displayed as the address of the machine instruction that caused the branch to the called function. 

# 4.3.3 Call Site Parameter Values

The Call Stack Window may display the values and types of all local function parameters. This settings can be toggled via the window’s context menu and via the preferences for the Call Stack Window. 

# 4.3.4 Instruction Based Call Stack Unwinding

The debug information found in the ELF file provides so called unwinding information which describes where to find and how to interpret the information on the stack for finding the sequence of function calls that led to the currently executing code. This debug information also allows reconstruction of some of the register values that were valid inside a function. The format of such unwinding information is documented in the DWARF standard. 

Ozone uses that unwinding information for obtaining the sequence of function calls as well as the values of parameters passed in each call. 

In some ELF files the unwinding information is incomplete or missing. This may be caused by having configured the build tool chain incorrectly. There are also build tool chains which are incapable of creating the unwinding information according to the DWARF standard. 

In case the unwinding information is missing in the ELF file, Ozone offers deriving the unwinding information from an analysis of the instructions rather than from the ELF file. This can be enabled via the system variable “Unwinding information source”. 

The unwinding information in the ELF file normally contains information only for high-level language code, not for assembly language. Therefore the call stack displayed in the call stack window normally ends with the firsts function for which unwinding information is available. For applications without an RTOS this may be the main function, for applications incorporating an RTOS this is often a function inside the RTOS code. 

Instruction analysis, however, is oblivious of an instruction being part of high-level language code or assembly language code. Thus the analysis does not necessarily stop at main and may stretch into the startup or RTOS code. 

<table><tr><td colspan="6">Call Stack</td></tr><tr><td>Function</td><td>Stack Frame</td><td>Source</td><td>PC</td><td>Return Address</td><td>Stack Used</td></tr><tr><td>→ CallLvl7 (void)</td><td>0 @ 2001 FFB0</td><td>main.c:17:1</td><td>0800 0A6E</td><td>R14: 0800 0FCC</td><td>80</td></tr><tr><td>CallLvl6 (void)</td><td>8 @ 2001 FFB0</td><td>main.c:20:3</td><td>0800 0FC8</td><td>[2001 FFB4]: 0800 0FD4</td><td>80</td></tr><tr><td>CallLvl5 (void)</td><td>8 @ 2001 FFB8</td><td>main.c:24:3</td><td>0800 0FD0</td><td>[2001 FFBC]: 0800 0FDC</td><td>72</td></tr><tr><td>CallLvl4 (void)</td><td>8 @ 2001 FFC0</td><td>main.c:28:3</td><td>0800 0FD8</td><td>[2001 FFC4]: 0800 0FE4</td><td>64</td></tr><tr><td>CallLvl3 (void)</td><td>8 @ 2001 FFC8</td><td>main.c:32:3</td><td>0800 0FE0</td><td>[2001 FFCC]: 0800 0FEC</td><td>56</td></tr><tr><td>CallLvl2 (void)</td><td>8 @ 2001 FFD0</td><td>main.c:36:3</td><td>0800 0FE8</td><td>[2001 FFD4]: 0800 0FF4</td><td>48</td></tr><tr><td>CallLvl1 (void)</td><td>8 @ 2001 FFD8</td><td>main.c:40:3</td><td>0800 0FF0</td><td>[2001 FFDC]: 0800 0E9C</td><td>40</td></tr><tr><td>main (void)</td><td>32 @ 2001 FFE0</td><td>main.c:477:3</td><td>0800 0E98</td><td>[2001 FFFC]: 0800 00CA</td><td>32</td></tr><tr><td>_start()</td><td>0 @ 2002 0000</td><td>SEGGER_THUMB_Startup.s:187</td><td>0800 00C€</td><td></td><td>0</td></tr><tr><td colspan="6">Top of stack - invalid stack pointer location: N/A</td></tr></table>

Call stack window operating on instruction analysis 

For some branch instructions the destination address cannot be determined. If a function call takes place in a code sequence that is reached only by such a branch instruction, the call stack ends prematurely in that very place. Once the code execution leaves that code sequence, the call stack is displayed correctly. 

# Note

As of now, instruction based call stack unwinding is available only for 16/32-bit ARM architectures, it is not yet supported for RISC-V. 

# 4.3.5 Unwinding Stop Reasons

The reason why call stack unwinding stopped is displayed at the bottom of the stack. Normally, the reason “Top of stack - no unwinding symbols at <Address>” indicates a complete evaluation of the call stack. In case the system variable “Unwinding information source” is set to “Instruction Analysis” a regular call stack evaluation ends with “Invalid return address location: N/A”. The message “depth limit reached” is displayed if the number of call frames displayed in the window exceeds the preference “Callstack Depth Limit” for the Call Stack Window. In that case you may wish to increase the value for that preference. 

Any other message indicates missing or erroneous unwinding information in the ELF file. 

# 4.3.6 Active Call Frame

By selecting a table row within the Call Stack Window, the affiliated call frame becomes the active program execution point context of the debugger. At this point, the Register and Local Data Windows display content no longer for the current PC, but for the active call frame. The active frame can be distinguished from the other frames in the call stack by the preceding arrow dsiplayed left of the function name. 

# 4.3.7 Context Menu

The Call Stack Windows’s context menu hosts actions that navigate to a call site’s source code or assembly code line (see Show Actions on page 295). 

# Set/Clear Breakpoint

Sets or clears a breakpoint on the function of the selected frame. 

# Show Source

Displays the selected call site within the Source Viewer (see Source Viewer on page 156). This action can also be triggered by double-clicking a table row. 

# Show Disassembly

Displays the selected call site within the Disassembly Window (see Disassembly Window on page 117). 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0055_Show_Disassembly_62a6a1c9.jpg)


# Show Stack Frame

Displays the base of the selected call frame within the Memory Window (see Memory Window on page 135). 

# Parameter Names / Values / Types

Toggles the display of function parameter names / values / types. 

# Current Frame On Top

Selects the ordering of the frames on the call stack. 

# Filter Bar / Total Value Bar

Toggles the named table header bar. 

# Export

Opens a file dialog that enables users to export the table content to a CSV file. This action can also be executed from the project script using command Window.Export. 

# 4.3.8 Settings

The call stack window evaluates the following system variables settings: 

<table><tr><td>System Variable</td><td>Description</td></tr><tr><td>VAR_CALLSTACK_UNWIND_INFO_SRC</td><td>Unwinding information is obtained from the ELF file ("DWARF information"), by instruction analysis ("In-struction Analysis"), or the source is automatically chosen ("Automatic").</td></tr></table>

Section Call Stack Window Settings on page 87 lists all user preference settings pertaining to the call stack window. 

# 4.3.9 Table Window

The Call Stack Window shares multiple features with other table-based debug information windows (see Table Windows on page 58). 

# 4.4 Code Profile Window

Ozone’s Code Profile Window displays the program’s execution profile selectively at a file, function, source line or instruction level. 

# 4.4.1 Setup

Section Setting Up Trace on page 210 explains how to configure Ozone and the hardware setup for trace, thereby enabling the Code Profile Window. 

# Note

Instruction-level information may not be accessible to Ozone before debug session startup completion (see Startup Completion Point on page 188). Ozone will display a warning sign next to table values which may be unavailable due to this reason. 

# 4.4.2 Overview

Each table row displays the execution profile of a single program entity (PE). A program entity is either a source file, a function, an executable source line or a machine instruction. Table rows can be expanded to show their contained PEs. Table values continuously update while the program is running. 

# 4.4.3 Code Coverage

<table><tr><td>Function</td><td>Source Coverage</td><td>Inst. Coverage</td></tr><tr><td>+010 system_stm32f4xx.c</td><td>74.5% (41/55)</td><td>83.3% (195/234)</td></tr><tr><td>-010 OS_TraceDemo.c</td><td>66.7% (14/21)</td><td>77.3% (75/97)</td></tr><tr><td>+f main()</td><td>66.7% (6/9)</td><td>77.0% (47/61)</td></tr><tr><td>+f LPTask()</td><td>66.7% (4/6)</td><td>77.8% (14/18)</td></tr><tr><td>-f HPTask()</td><td>66.7% (4/6)</td><td>77.8% (14/18)</td></tr><tr><td>- C 49: OS_TASK_Delay(50);</td><td>100.0% (1/1)</td><td>100.0% (2/2)</td></tr><tr><td>0800 06FE BL OS_TASK_Delay ; 0</td><td>N/A</td><td>100.0% (1/1)</td></tr><tr><td>0800 06FC MOVS R0, #0x32</td><td>N/A</td><td>100.0% (1/1)</td></tr><tr><td>+ C 45: _Cnt1++;</td><td>100.0% (1/1)</td><td>100.0% (5/5)</td></tr><tr><td>+ C 44: BSP_ToggleLED(0);</td><td>100.0% (1/1)</td><td>100.0% (3/3)</td></tr><tr><td>+ C 42: static void HPTask(void) {</td><td>100.0% (1/1)</td><td>100.0% (1/1)</td></tr><tr><td>+ C 47: _Cnt1 = 0;</td><td>0.0% (0/1)</td><td>0.0% (0/3)</td></tr><tr><td>+ C 46: if (_Cnt1 == 100) {</td><td>0.0% (0/1)</td><td>75.0% (3/4)</td></tr><tr><td>+ 010 core_cm4.h</td><td>64.3% (9/14)</td><td>75.0% (42/56)</td></tr></table>

Code profile window displaying code coverage statistics. 

Table columns code coverage and instruction coverage provide information about the program’s code coverage. 

# Instruction Coverage

Percentage of machine instructions of the PE that have been covered since code profile data was reset. A machine instruction is considered covered if it has been “fully” executed. In the case of conditional instructions, “full execution” means that the condition was both met and not met. In the title figure, 77.0% or 47 of 61 machine instructions within function main were covered. 

# Source Coverage

Percentage of executable source code lines of the PE that have been covered since code profile data was reset. An executable source code line is considered covered if all of its machine instructions were fully executed. In the case of conditional instructions, “full execution” means that the condition was both met and not met. In the title figure, 66.7% or 6 of 9 executable source codes lines within function main were covered. 

# 4.4.3.1 Color Bars

<table><tr><td colspan="5">Code Profile</td></tr><tr><td>Function</td><td colspan="3">Source Coverage</td><td>Inst. Coverage</td></tr><tr><td>+ f main()</td><td>50.0% (2/4)</td><td></td><td></td><td>✓ 72.7% (8/11)</td></tr><tr><td></td><td>①</td><td>②</td><td>③</td><td></td></tr></table>

Table columns code coverage and instruction coverage display color bars to help identify PE’s whose code can potentially be optimized. 

A color bar is split vertically into a green (1), orange (2) and a white (3) segment. Each segment visualizes a percentage value. The percentage values of all 3 segments add up to 100. 

<table><tr><td>Segment</td><td>Source Coverage</td><td>Instruction Coverage</td><td>Prognosis</td></tr><tr><td><img src="C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0056_Table_columns_code_coverage_and_instruction_coverage_dis_34ffe8c6.jpg"/></td><td>Percentage of source lines that are fully covered. Identical to the value displayed within the table cell.</td><td>Percentage of instructions that are fully covered. Identical to the value displayed within the table cell.</td><td>Little to no potential for optimization</td></tr><tr><td><img src="C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0057_Table_columns_code_coverage_and_instruction_coverage_dis_8d23b6be.jpg"/></td><td>Percentage of source lines that are partially covered</td><td>Percentage of instructions that are partially covered</td><td>Good potential for optimization</td></tr><tr><td></td><td>Percentage of source lines that are not covered</td><td>Percentage of instructions that are not covered</td><td>Potential for removal</td></tr></table>

A source line or instruction is considered: 

• fully covered, if its execution profile color code is solid-green 

• partially covered, if its execution profile color code is orange or split orange-green 

• not covered, if its execution profile color code is gray 

Refer to Execution Profile Color-Codes on page 56. 

# 4.4.4 Program Load

Table columns Run Count, Fetch Count and Load inform about the CPU usage of PE’s. 

# Run Count

Number of times the PE was executed since code profile data was reset. 

# Load

Number of instruction fetches that occurred within the PE’s address range divided by the total number of instruction fetches that occurred since code profile data was reset. 

# Fetch Count

Number of instruction fetches that occurred within the address range of the PE. 

<table><tr><td>Function</td><td>Run Count</td><td>Fetch Count</td><td>Load</td></tr><tr><td>42: static void HPTask(void) {</td><td>1</td><td>1</td><td>0.00%</td></tr><tr><td>47: _Cnt1 = 0;</td><td>0</td><td>0</td><td>0.00%</td></tr><tr><td>46: if (_Cnt1 == 100) {</td><td>46</td><td>184</td><td>0.00%</td></tr><tr><td>core_cm4.h</td><td>3</td><td>64</td><td>0.00%</td></tr><tr><td>RTOSInit_STM32F4xx.c</td><td>190 438 266</td><td>190 625 354</td><td>99.70%</td></tr><tr><td>f OS_Idle()</td><td>190 435 986</td><td>190 435 986</td><td>99.60%</td></tr><tr><td>231: void OS_Idle(void) { // Idle loop</td><td>190 435 986</td><td>190 435 986</td><td>99.60%</td></tr><tr><td>0800 4E92 B OS_Idle ; 0x080</td><td>190 435 986</td><td>190 435 986</td><td>99.60%</td></tr><tr><td>f OS_InitHW()</td><td>1</td><td>76</td><td>0.00%</td></tr><tr><td>f SysTick_Handler()</td><td>2 279</td><td>189 292</td><td>0.10%</td></tr><tr><td>f OS_COM_Send1(unsigned char)</td><td>0</td><td>0</td><td>0.00%</td></tr><tr><td>f _OS_GetHWTimer_IntPending()</td><td>0</td><td>0</td><td>0.00%</td></tr></table>


Code profile window displaying PE load statistics. 


# 4.4.5 Execution Counters

Ozone also shows the program’s execution profile inlined with the code. For more information, refer to Code Profile Information on page 55. 

# 4.4.6 Filters

Individual PE’s can be filtered from the code profile statistic. In particular, there are two different type of filters that can be applied to PE’s, as described below. 

# Profile Filter

When a profile filter is set on a PE, its CPU load is filtered from the code profile statistic. After filtering, the load column displays the distribution of the remaining CPU load across all none-filtered PE’s. 

# Coverage Filter

When a coverage filter is set on a PE, its code coverage value is filtered from the code profile statistic. After filtering, the code coverage columns displays coverage values computed as if the filtered PE does not exist. 

# 4.4.6.1 Adding and Removing Profile Filters

A profile filter can be set and removed via commands Profile.Exclude and Profile.Include (see Code Profile Actions on page 290). In Addition, the load column of the Code Profile Window provides a check box for each item that enables users to quickly set or unset the filter on the item. 

# 4.4.6.2 Adding and Removing Coverage Filters

A coverage filter can be set and removed via commands Coverage.Exclude and Coverage.Include (see Code Profile Actions on page 290). In Addition, the code coverage columns of the Code Profile Window provide a check box for each item that enables users to quickly set or unset the filter on the item. 

# 4.4.6.3 Filtering Code Alignment Instructions

Compilers may place alignment instructions into program code that have no particular operation and do never get executed. These so-called NOP-instructions can be filtered from the code coverage statistic via context menu entry “Exclude All Trailing NOPs” or via command Coverage.ExcludeNOPs (see Coverage.ExcludeNOPs on page 356). 

# 4.4.6.4 Observing the List of Active Filters

The Code Profile Filter Dialog can be accessed from the context menu and displays all filters that were set, alongside the affiliated user action commands that were executed. 

# 4.4.7 Context Menu

The context menu of the Code Profile Window provides the following actions: 

# Set/Clear Breakpoint

Sets or clears a breakpoint on the selected function, source line or instruction. 

# Show Source

Displays the selected item within the Source Viewer (see Source Viewer on page 156). 

# Show Disassembly

Displays the selected item within the Disassembly Window (see Disassembly Window on page 117). 

# Include/Exclude from

Filters or unfilters the selected item from the load, code coverage or both statistics. 

# Exclude All Trailing NOPs

Excludes all “no operation” (code alignment) instructions, which trail the function’s code body, from the code coverage statistic. 

# Exclude (Dialog)

Moves multiple items to the filtered set (see Profile.Exclude on page 355). 

<table><tr><td>Set Breakpoint</td><td>F9</td></tr><tr><td>Show Source</td><td>Ctrl+U</td></tr><tr><td>Show Disassembly</td><td>Ctrl+D</td></tr><tr><td>Exclude from Load &amp; Code Coverage</td><td>Del</td></tr><tr><td>Excluded From Code Coverage</td><td></td></tr><tr><td>Excluded From Load</td><td></td></tr><tr><td>Exclude All Trailing NOPs</td><td></td></tr><tr><td>Exclude...</td><td></td></tr><tr><td>Include...</td><td></td></tr><tr><td>Remove All Filters</td><td>Alt+Del</td></tr><tr><td>Show Filters...</td><td></td></tr><tr><td>Reset Data</td><td></td></tr><tr><td>Execution Counters in Source</td><td></td></tr><tr><td>Execution Counters in Disassembly</td><td></td></tr><tr><td>Group By Files</td><td></td></tr><tr><td>Sort Respects Filters</td><td></td></tr><tr><td>Parent-Relative Load</td><td></td></tr><tr><td>Filter Bar</td><td></td></tr><tr><td>Total Value Bar</td><td></td></tr><tr><td>Export...</td><td></td></tr></table>

# Include (Dialog)

Removes multiple items from the filtered set (see Profile.Include on page 355). 

# Remove All Filters

Removes all filters. 

# Show Filters

Opens a dialog that displays an overview of the currently active filters. 

# Reset Execution Counters

Resets all execution counters (see Code Execution Counters on page 55). 

# Reset Data

Resets the session’s trace and sampling data. This action can also be executed from the project script using command Timeline.Reset (see Timeline.Reset on page 363). 

# Execution Counters in Source

Displays execution counters within the Source Viewer (see Source Viewer on page 156). 

# Execution Counters in Disassembly

Displays execution counters within the Disassembly Window (see Disassembly Window on page 117). 

# Group by Files

Groups all functions into expandable source file nodes. 

# Sort Respects Filters

When this option is checked, filtered items are moved to the bottom of the table. 

# Parent Relative Load

When this option is checked, the CPU load of a table item is calculated as the total number of instructions executed within the item divided by the total number of instructions executed within the parent item. Otherwise, the total number of instructions executed is used as the divisor. 

# Filter Bar / Total Value Bar

Toggles the named table header bar. 

# Export

Opens a file dialog that enables users to export the table content to a CSV file. This action can also be executed from the project script using command Window.Export. 

# 4.4.8 User Preference Settings

The User Preference Dialog allows users to specify appearance-related settings of the Code Profile Window. The available settings are listed in section Code Profile Window Settings on page 87. 

# 4.4.9 Selective Tracing

Ozone can instruct the target to constrain trace data output to individual address ranges (see Tracepoints on page 212). When selective tracing is active, it acts as a hardware prefilter of code profile data. 

# 4.4.10 Table Window

The Code Profile Window shares multiple features with other table-based debug information windows (see Table Windows on page 58). 

# 4.5 Console Window

Ozone’s Console Window displays application- and user-induced messages. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0058_4.5_Console_Window_3303e640.jpg)


# 4.5.1 Command Prompt

The Console Window displays a command prompt below its text area that enables users to execute any user action that has a command (see User Actions on page 43). It is possible to control the debugger from the command prompt alone. 

# 4.5.2 Message Types

The type of a console message depends on its origin. There are three different message sources and hence there are three different message types. The message types are described below. 

# 4.5.2.1 Command Feedback Messages

When a user action is executed − be it via the Console Window’s command prompt or any of the other ways described in Executing User Actions on page 43 − the action’s command text is added to the Console Window. This process is termed command feedback. For actions that query a value, the returned value is displayed in a trailing comment. 

```javascript
Target.GetReg("PC"); // returns 0x8000284 
```

# 4.5.2.2 Error Messages

When an unexpected condition occurs and depending on the severity of the condition, an error or warning message is logged to the Console Window. Most error and warning messages are accompanied by a message code. The message code is an index into table Errors and Warnings on page 283, which provides additional information about the exception. 

```kotlin
Target.GetReg("ProgramCounter"): unknown register "ProgramCounter". 
```

# 4.5.2.3 J-Link/J-Trace Messages

Control and status messages emitted by the debug probe API are a distinct message type. 

```txt
J-Link: Device STM32F13ZE selected. 
```

# 4.5.2.4 Script Messages

Messages emitted from script functions are a distinct message type. 

```txt
Executing Script Function "BeforeTargetConnect". 
```

The commands Util.Log (see Util.Log on page 321) and TargetInterface.message (see TargetInterface.message on page 388) can be employed within project scripts and JavaScript plugins, respectively, to log a message to the Console Window. Command Util.Error (see 

Util.Error on page 321) is provided to display an error message box and stop the debug session. 

# 4.5.3 Message Colors

Messages printed to the Console Window are colored according to their type. 

The message colors can be adjusted via command Edit.Color (see Edit.Color on page 309) or via the User Preference Dialog (see User Preference Dialog on page 86). The default coloring scheme is depicted above. 

# 4.5.4 Context Menu

The context menu of the Console Window provides the following actions: 

# Copy

Copies the selected text to the clipboard. 

# Select All

Selects all text lines. 

# Clear

Clears the Console Window. 

# List Commands

Prints the command help. 

# Timestamps

Toggles the display of message timestamps. 

# Export

Opens a file dialog that enables users to export the content of the console window to a CSV file. This action can also be executed from the project script using command Window.Export. 

# 4.5.5 Command Help

When command Help.Commands is executed, a quick facts table on all user actions including their commands, hotkeys, and purposes is printed to the Console Window (see Help.Commands on page 339). The command help can be triggered from the Console Window’s context menu or from the main menu (Help → Commands). 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0059_4.5.5_Command_Help_28232f1d.jpg)


<table><tr><td>Command</td><td>Arguments</td><td>Description</td></tr><tr><td>Break.Clear</td><td>Address</td><td>Clears a breakpoint</td></tr><tr><td>Break.ClearAll</td><td></td><td>Clears all breakpoints</td></tr><tr><td>Break.ClearAllOnData</td><td></td><td>Clears all data breakpoints</td></tr><tr><td>Break.ClearOnData</td><td>Symbol/Address</td><td>Clears a data breakpoint</td></tr><tr><td>Break.ClearOnSrc</td><td>SrcLoc</td><td>Clears a breakpoint on a source li</td></tr><tr><td>Break.ClearOnSymbol</td><td>Symbol</td><td>Clears a data breakpoint on a symb</td></tr><tr><td>Break.Disable</td><td>Address</td><td>Disables a breakpoint</td></tr><tr><td>Break.DisableOnData</td><td>Symbol/Address</td><td>Disables a data breakpoint</td></tr><tr><td>Break.DisableOnSrc</td><td>SrcLoc</td><td>Disables a breakpoint on a source</td></tr><tr><td>Break.DisableOnSymbol</td><td>Symbol</td><td>Disables a data breakpoint on a sy</td></tr><tr><td>Break.Edit</td><td>Parameters</td><td>Edits a breakpoint</td></tr><tr><td>Break.EditOnData</td><td>Parameters</td><td>Edits a data breakpoint</td></tr><tr><td>Break.EditOnSymbol</td><td>Parameters</td><td>Edits a data breakpoint on a symbol</td></tr><tr><td>Break Enable</td><td>Address</td><td>Enables a breakpoint</td></tr></table>


Command help displayed within the Console Window


# 4.5.6 Console Window Preferences

Section Console Window Settings on page 88 lists all user preference settings pertaining to the Console Window. 

# 4.6 Data Sampling Window

Ozone’s Data Sampling Window employs SEGGER’s High-Speed Sampling (HSS) API to trace the values of user-defined expressions at time resolutions of down to 100 us (see Working With Expressions on page 205 and J-Link User Guide ). 

<table><tr><td colspan="4">Data Sampling Setup Samples</td></tr><tr><td>Index</td><td>Time</td><td>NumLEDs</td><td>Cnt % 5</td></tr><tr><td>134</td><td>0.135 000 s</td><td>2</td><td>0</td></tr><tr><td>135</td><td>0.136 000 s</td><td>2</td><td>0</td></tr><tr><td>136</td><td>0.137 000 s</td><td>2</td><td>1</td></tr><tr><td>137</td><td>0.138 000 s</td><td>2</td><td>4</td></tr><tr><td>138</td><td>0.139 000 s</td><td>2</td><td>1</td></tr><tr><td>139</td><td>0.140 000 s</td><td>2</td><td>0</td></tr><tr><td>140</td><td>0.141 000 s</td><td>2</td><td>4</td></tr><tr><td>141</td><td>0.142 000 s</td><td>2</td><td>1</td></tr><tr><td>142</td><td>0.143 000 s</td><td>2</td><td>3</td></tr><tr><td>143</td><td>0.144 000 s</td><td>2</td><td>4</td></tr><tr><td>144</td><td>0.145 000 s</td><td>2</td><td>1</td></tr></table>

# 4.6.1 Hardware Requirements

The Data Sampling Window requires the target to support background memory access (BMA). 

# 4.6.2 Sampling Frequency

The sampling request of all expressions that are added to the Data Sampling Window is sent to the debug probe at the same time. This common sampling frequency can be adjusted via the context menu or via command Edit.SysVar using argument VAR_HSS_SPEED. A sampling frequency of 0 disables data sampling. 

The sampling frequency can be assigned persistently to the project by placing its command into project script function OnProjectLoad. 

The sampling of expressions starts automatically each time the program is resumed and stops automatically each time the program halts. 

# 4.6.3 Data Limit

User preference PREF_DATA_SAMPLING_DATA_LIMIT sets the data limit of the data sampling window. The default data limit is 16MB. When the data limit is reached, data acquisition will continue but the oldest data will be overwritten. 

# 4.6.4 Window Layout

The Data Sampling Window provides two content panes − or views − which can be switched by selecting the corresponding tab within the tab bar. 

# 4.6.5 Setup View

The Setup View enables users to assemble the list of expressions whose values are to be traced while the program is running. An expression can be added to the list in any of the following ways: 

• via context menu entry Add Expression. 

• via command Window.Add (see Window.Add on page 316). 

via the last table row that acts as an input field. 

• by dragging a symbol from a symbol window or the Source Viewer onto the Setup View. 

and removed from the list via: 

context menu entry Remove. 

command Window.Remove (see Window.Remove on page 317). 

A traced expression must satisfy the following constraints: 

• the expression must evaluate to a numeric value of size less or equal to 8 bytes. 

• all symbol operands of the expression must be either static variables or constants. 

<table><tr><td colspan="9">Data Sampling Setup Samples</td></tr><tr><td>Expression △</td><td>Type</td><td>Value</td><td>Min</td><td>Max</td><td>Average</td><td># Changes</td><td>Min. Change</td><td>Max. Change</td></tr><tr><td>Cnt % 5</td><td>long 1c</td><td>1</td><td>0</td><td>4</td><td>2.02</td><td>446</td><td>-4</td><td>4</td></tr><tr><td>NumLEDs</td><td>volatil</td><td>0</td><td>0</td><td>3</td><td>1.5569</td><td>29</td><td>-1</td><td>1</td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>

Setup view of the Data Sampling Window. 

The setup view’s toolbar provides quick access to the sample frequency. The toolbar can be shown and hidden via the context menu entry “Toolbar”. If this entry is checked, the toolbar is shown, if it is unchecked, the toolbar is hidden. 

# 4.6.5.1 Signal Statistics

Next to its editing functionality, the Setup View provides basic signal statistics for each traced expression. The meanings of the displayed values are explained below. 

Min, Max, Average 

Minimum, maximum and average signal values. 

#Changes 

The number of times the signal value has changed between two consecutive samples. 

Min. Change 

The largest negative change between two consecutive samples of the symbol value. 

Max. Change 

The largest positive change between two consecutive samples of the symbol value. 

# 4.6.5.2 Context Menu

The context menu of the Setup View provides the following actions: 

Remove 

Removes an expression from the window. 

Display (All) As 

Allows users to change the display format of the selected expression or all expressions. 

Sampling Frequency 

Selects the data sampling frequency. 

Add Expression 

Opens an input box that lets users add an expression to the window. 

Remove All 

Removes all expression from the window. Ozone User Guide & Reference Manual (UM08025) 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0060_Remove_All_6c5619bf.jpg)


# Reset Data

Resets the session’s trace and sampling data. This action can also be executed from the project script using command Timeline.Reset (see Timeline.Reset on page 363). 

# Toolbar

Toggles the display of the toolbar. 

# Filter Bar / Total Value Bar

Toggles the named table header bar. 

# Export

Opens a file dialog that enables users to export the table content to a CSV file. This action can also be executed from the project script using command Window.Export. 

# 4.6.6 Samples View

The Samples View displays the sampling data in a tabular fashion. Following two columns that displays the index and time stamp of a sample, the remaining columns display the values of each traced expression at the time the sample was taken. 

The samples view’s toolbar provides quick access to the sample frequency. The toolbar can be shown and hidden via the context menu entry “Toolbar”. If this entry is checked, the toolbar is shown, if it is unchecked, the toolbar is hidden. 

# 4.6.6.1 Context Menu

The context menu of the Samples View provides the following actions: 

# Sampling Frequency

Selects the data sampling frequency. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0061_Selects_the_data_sampling_frequency_f4dfa881.jpg)


# Goto Time

Opens an input dialog that enables users to scroll to a particular samples table row. 

# Export

Opens a file dialog that enables users to export the sampling data to a CSV file. This action can also be executed from the project script using command Export.DataGraphs. 

# Toolbar

Toggles the toolbar. 

# 4.6.7 Timeline

HSS sampling data, together with power and instruction trace data, is visualized in a combined signal plot (see Timeline Window on page 165). This enables users to establish a link between the values of selected variables and program execution. To further support this correspondence, the selected table row of the Data Sampling Window is synchronized with the sample cursor of the Timeline Window. 

# 4.6.8 Data Sampling Window Preferences

Section Data Sampling Window Settings on page 88 lists all user preference settings pertaining to the Data Sampling Window. 

# 4.7 Disassembly Window

Ozone’s Disassembly Window displays the assembly code interpretation of target memory. The window automatically scrolls to the position of the program counter when the program is stepped; this enables users to follow program execution on the machine instruction level. 

<table><tr><td colspan="5">Disassembly</td></tr><tr><td>896</td><td>0800297A</td><td>BD32</td><td>POP</td><td>{R1,R4-R5,PC}</td></tr><tr><td colspan="5">prvIsQueueFull</td></tr><tr><td colspan="5">{</td></tr><tr><td>537</td><td>0800297C</td><td>B538</td><td>PUSH</td><td>{R3-R5,LR}</td></tr><tr><td>537</td><td>0800297E</td><td>0004</td><td>MOV</td><td>R4, R0</td></tr><tr><td colspan="5">taskENTER_CRITICAL();</td></tr><tr><td>537</td><td>08002980</td><td>F7FE FCE3</td><td>BL</td><td>&lt;vPortEnterCritical&gt; ;800134A</td></tr><tr><td colspan="5">if( pxQueue-&gt;uxMessagesWaiting == pxQueue-&gt;uxLength )</td></tr><tr><td>537</td><td>08002984</td><td>6BA0</td><td>LDR</td><td>R0, [R4, #+0x38]</td></tr><tr><td>537</td><td>08002986</td><td>6BE1</td><td>LDR</td><td>R1, [R4, #+0x3C]</td></tr><tr><td>536</td><td>08002988</td><td>4288</td><td>CMP</td><td>R0, R1</td></tr><tr><td>0</td><td>0800298A</td><td>D102</td><td>BNE</td><td>&lt;prvIsQueueFull&gt;+0x16 ;8002992</td></tr><tr><td colspan="5">xReturn = pdTRUE;</td></tr><tr><td>536</td><td>0800298C</td><td>2001</td><td>MOV</td><td>R0, #1</td></tr></table>

# 4.7.1 Assembly Code

Each standard text line of the Disassembly Window displays information about a particular machine instruction. The instruction information is divided into 4 parts: 

<table><tr><td>Address</td><td>Encoding</td><td>Mnemonic</td><td>Operand</td></tr><tr><td>0800297C</td><td>B538</td><td>PUSH</td><td>{R3-R5,LR}</td></tr></table>

# Instruction Encoding

The encoding of a machine instruction is identical to the data stored at the instruction’s memory address. It is possible to toggle the display of instruction encodings via the context menu or permanently via the User Preference Dialog (see Disassembly Window Settings on page 88). 

# Syntax Highlighting

The Disassembly Window applies syntax highlighting to assembly code. The syntax highlighting colors can be adjusted via command Edit.Color (see Edit.Color on page 309) or via the User Preference Dialog (see User Preference Dialog on page 86). 

# 4.7.2 Execution Counters

The Disassembly Window may show the execution counts of individual instructions within its left sidebar area (see Code Execution Counters on page 55). 

# 4.7.3 Key Bindings

The disassembly window’s special-purpose key bindings are: 

<table><tr><td>Hotkey</td><td>Description</td></tr><tr><td>Enter</td><td>Navigates to the target address of the selected instruction.</td></tr><tr><td>Space</td><td>Show the selected instruction within the Source Viewer.</td></tr><tr><td>Alt+Left</td><td>Returns to the previous waypoint.</td></tr><tr><td>Alt+Right</td><td>Shows the next waypoint.</td></tr></table>

Next to these keyboard shortcuts, the disassembly window also supports the standard hotkeys provided by debug windows (see Standard Shortcuts on page 52) and code windows {see Text Cursor Navigation Shortcuts on page 56}. 

# 4.7.4 Context Menu

The Disassembly Window’s context menu provides the following actions: 

# Quick Watch

Opens the Quick Find Widget (see Quick Find Widget on page 92) for the text selection or word under the cursor. 

# Set/Clear/Edit Breakpoint

Sets/Clears or Edits a breakpoint on the selected machine instruction (see Instruction Breakpoints on page 192). 

# Set Tracepoint (Start/Stop)

Sets a tracepoint on the selected machine instruction (see Tracepoints on page 212). 

# Set Next PC

Specifies that the selected machine instruction should be executed next. Any instructions that would usually execute when advancing the program to the selected instruction will be skipped. 

# Run To Cursor

Advances the program execution point to the current cursor position. All code between the current PC and the cursor position is executed. 

# Show Definition

Jumps to the source code definition location of the symbol under the cursor. 

# Show Declaration

Jumps to the source code declaration location of the symbol under the cursor. 

# Show Source

Displays the first source code line that is associated with the selected machine instruction (as a result of code optimization during the compilation phase, a single machine instruction might be affiliated with multiple source code lines). 

# Show Data

Displays the selected data item within the Memory Window (see Memory Window on page 135). 

# Show Target Address

Navigates to the target address of the selected instruction. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0062_Show_Target_Address_1bf48470.jpg)


# Goto PC

Scrolls the viewport to the PC line. 

# Go Back

Returns to the previous waypoint. 

# Go Forward

Shows the next waypoint. 

# Go To

Sets the viewport to an arbitrary memory address. The address is obtained via an input dialog that pops up when executing this menu item. 

# Set Plugin

Sets the disassembly plugin to be used with the current project (see Disassembly Plugin on page 119). 

# Edit Plugin

Opens the script file of the loaded disassembly plugin within the Source Viewer. 

# Reload Plugin

Reloads the disassembly plugin. 

# Source Lines

Toggles the display of source lines. 

# Labels

Toggles the display of assembly labels. 

# Execution Counters

Toggles the display of Code Execution Counters (see Code Execution Counters on page 55). 

# Instruction Encodings

Toggles the display of instruction encodings. 

# Pseudo Instructions

Enables or disables pseudo-instruction display. 

# Find In Trace

Opens the Find In Trace Dialog with the word under the cursor (see Find In Trace Dialog on page 73). 

# Export

Opens the Disassembly Export Dialog (see Disassembly Export Dialog on page 69). 

# 4.7.5 Disassembly Plugin

The disassembly window can be extended to include the assembly code and code profiling information of custom instructions (see Disassembly Plugin on page 119). A disassembly plugin can be assigned to the project via context menu action Set Plugin or command Project.SetDisassemblyPlugin. 

# 4.7.6 Offline Disassembly

The disassembly window is functional even when Ozone is not connected to the target. In this case, machine instruction data is read from the program file. In fact, disassembly is only performed on target memory when the program file does not provided data for the requested address range. 

# 4.7.7 Code Window

The Disassembly Window shares multiple features with Ozone’s second code window, the Source Viewer. Refer to Code Windows (see Code Windows on page 53) for a shared description of these windows. 

# 4.7.8 Disassembler Options

Command Project.ConfigDisassembly (see Project.ConfigDisassembly on page 353) is provided to control behavioral aspects of the disassembler. 

# 4.7.9 Appearance Settings

Section Disassembly Window Settings on page 88 lists all appearance-related settings pertaining to the disassembly window. 

# 4.8 Find Results Window

Ozone’s Find Results Window displays the results of previous text searches. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0063_4.8_Find_Results_Window_60014bc0.jpg)



Find Results Window displaying the results of a text search within the Instruction Trace Window.


# 4.8.1 Find Result Tabs

The Find Results Window adds a result tab for each text search that was performed. The result of the text search is displayed as a list of text lines that matched the search pattern. The search settings are displayed in the first row of the search result text. Tabs can be closed and rearranged freely. 

# 4.8.2 Supported Text Search Locations

Text searches are currently supported in the following locations: 

Source code documents 

Instruction Trace Window contents 

A new text search is performed using the: 

• Find In Files Dialog or 

• Find In Trace Dialog 

# 4.8.3 Match Highlighting

By double-clicking on a table row or by pressing Return, the match is selected within the Source Viewer or Instruction Trace Window. 

# 4.8.4 Context Menu

The Find Results Window’s context menu provides the following actions: 

Copies the selected text to the clipboard. 

# Clear

Clears the match list. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0064_Clears_the_match_list_1f7022dd.jpg)


# Show Source

Shows the selected match within the Source Viewer. Can also be performed by double-clicking on a match result. 

# Show Next Result

Displays the next match within the Source Viewer. 

# Show Previous Result

Displays the previous match within the Source Viewer. 

# 4.9 Functions Window

Ozone’s Functions Window lists all functions linked to assemble the debuggee, including external library functions. 

<table><tr><td colspan="5">Functions</td></tr><tr><td>Name</td><td>Address</td><td>Size</td><td>#Insts</td><td>Source</td></tr><tr><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td></tr><tr><td>TimelineTest</td><td>0000 0108</td><td>28</td><td>13</td><td>Main.c:222:6</td></tr><tr><td>inlined in: main</td><td>0000 0168</td><td>20</td><td>9</td><td>Main.c:275:5</td></tr><tr><td>TestFor</td><td>2000 0014</td><td>2</td><td>0</td><td>Main.c:198:6</td></tr><tr><td>SysTick_Handler</td><td>2000 0016</td><td>10</td><td>0</td><td>Main.c:235:6</td></tr><tr><td>PendSV_Handler</td><td>0000 0124</td><td>20</td><td>9</td><td>Main.c:244:6</td></tr><tr><td>main</td><td>0000 0138</td><td>96</td><td>38</td><td>Main.c:254:6</td></tr><tr><td>exit</td><td>0000 0236</td><td>4</td><td>1</td><td>lz77_init.c</td></tr><tr><td>_TestWhile</td><td></td><td>0</td><td>8</td><td>Main.c</td></tr><tr><td>inlined in: main</td><td>0000 016C</td><td>16</td><td>8</td><td>Main.c:275:5</td></tr><tr><td>inlined in: TimelineTest</td><td>0000 0110</td><td>16</td><td>8</td><td>Main.c:226:3</td></tr><tr><td>main</td><td>0000 022E</td><td>4</td><td>1</td><td>lz77_init.c</td></tr><tr><td>_exit</td><td>0000 023C</td><td>12</td><td>5</td><td>lz77_init.c</td></tr><tr><td>call_main</td><td>0000 0220</td><td>14</td><td>4</td><td>lz77_init.c</td></tr><tr><td>_low_level_init</td><td>0000 0232</td><td>4</td><td>2</td><td>lz77_init.c</td></tr></table>

# Note

When a function is missing from the Functions Window, it was not linked into the executable image of the debuggee. This is in most cases the result of a compiler/linker optimization. 

# 4.9.1 Function Properties

The Functions Window displays the following information about functions: 

<table><tr><td>Table Column</td><td>Description</td></tr><tr><td>Name</td><td>Name of the function.</td></tr><tr><td>Address</td><td>base address of the function&#x27;s machine code.</td></tr><tr><td>Size</td><td>Byte size of the function&#x27;s machine code.</td></tr><tr><td>#Insts</td><td>Number of instructions encompassed by the function.</td></tr><tr><td>Source</td><td>Source code implementation location of the function.</td></tr></table>

#Insts: instruction-level information may not be accessible to Ozone before debug session startup completion (see Startup Completion Point on page 188). Ozone will display a warning sign next to table values which may be unavailable due to this reason (see the title figure). 

# 4.9.2 Inline Expanded Functions

A function that is inline expanded in one or multiple other functions can be expanded and collapsed within the Functions Window to show or hide its expansion sites. As an example, consider the figure above. Function _TestWhile is inline-expanded within within functions main and TimelineTest. 

# 4.9.3 Context Menu

The Function Windows’ context menu hosts actions that navigate to a function’s source code or assembly code line (see Show Actions on page 295). 

# Set Clear Breakpoint

Sets or clears a breakpoint on the function’s first machine instruction. 

# Show Source

Displays the first source code line of the selected function within the Source Viewer (see Source Viewer on page 156). If an inline expansion site is selected, this site is shown instead. 

# Show Disassembly

Displays the first machine instruction of the selected function within the Disassembly Window (see Disassembly Window on page 117). If an inline expansion site is selected, this site’s first machine instruction is displayed instead. 

# Show Call Graph

Displays the call graph of the function within the Call Graph Window (see Call Graph Window on page 99). 

# Show In Memory Map

<table><tr><td>Set Breakpoint</td><td>F9</td></tr><tr><td>Show Source</td><td>Ctrl+U</td></tr><tr><td>Show Disassembly</td><td>Ctrl+D</td></tr><tr><td>Show Call Graph</td><td>Ctrl+H</td></tr><tr><td>Show in Memory Map</td><td>Ctrl+B</td></tr><tr><td>Filter Bar</td><td></td></tr><tr><td>Total Value Bar</td><td></td></tr><tr><td>Export...</td><td></td></tr></table>

Displays the function symbol within the Memory Usage Window (see Memory Usage Window on page 139). 

# Filter Bar / Total Value Bar

Toggles the named table header bar. 

# Export

Opens a file dialog that enables users to export the table content to a CSV file. This action can also be executed from the project script using command Window.Export. 

# 4.9.4 Breakpoint Indicators

A breakpoint icon proceeding a function name indicates that one or multiple breakpoints are set within the function’s address range. 

# 4.9.5 Function Display Names

The display of function names can be configured via the following user preferences (see User Preference Dialog on page 86): 

<table><tr><td>User Preference</td><td>Description</td></tr><tr><td>PREF_SHOW_FUNC_TYPE_SIGNATURES</td><td>Append the type signature to the function name.</td></tr><tr><td>PREF_PREFIX_FUNC_CLASS_NAMES</td><td>Prepend the class name to C++ member function names.</td></tr></table>

The above settings apply to the functions window and to all GUI elements that display function names. This includes debug windows, export dialogs and drop-down lists. 

# 4.9.6 Table Window

The Function Window shares multiple features with other table-based debug information windows (see Table Windows on page 58). 

# 4.10 Global Data Window

Ozone’s Global Data Window displays the list of global program variables used by the debuggee. 

<table><tr><td colspan="6">Global Data</td></tr><tr><td>Name</td><td>Value</td><td>Location</td><td>Size</td><td>Type</td><td>Scope</td></tr><tr><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td></tr><tr><td>OS_TickStepTime</td><td>0</td><td>2000 14FC</td><td>4</td><td>volatile int</td><td>OS_Global.c</td></tr><tr><td>OS_TickStep</td><td>0 (&#x27;\\0&#x27;)</td><td>2000 1534</td><td>1</td><td>volatile uchar</td><td>OS_Global.c</td></tr><tr><td>OS_Status</td><td>OS_OK (0)</td><td>2000 1504</td><td>1</td><td>volatile enum</td><td>OS_Global.c</td></tr><tr><td>OS_sCopyright</td><td>0800 3A48 &quot;SEGO</td><td>2000 14D4</td><td>4</td><td>const char*</td><td>OS_Global.c</td></tr><tr><td>OS_Running</td><td>1 (&#x27;\\001&#x27;)</td><td>2000 151C</td><td>1</td><td>uchar</td><td>OS_Global.c</td></tr><tr><td>OS_pWDRoot</td><td>2000 1490</td><td>2000 1554</td><td>4</td><td>struct OS_WD_S&#x27;</td><td>OS_Global.c</td></tr><tr><td>pNext</td><td>2000 1478</td><td>2000 1490</td><td>4</td><td>struct OS_WD_S&#x27;</td><td>OS_Global.c::OS_WD_S</td></tr><tr><td>pNext</td><td>2000 1460</td><td>2000 1478</td><td>4</td><td>struct OS_WD_S&#x27;</td><td>OS_Global.c::OS_WD_S</td></tr><tr><td>Period</td><td>750</td><td>2000 147C</td><td>4</td><td>int</td><td>OS_Global.c::OS_WD_S</td></tr><tr><td>TimeDex</td><td>1 460</td><td>2000 1480</td><td>4</td><td>int</td><td>OS_Global.c::OS_WD_S</td></tr><tr><td>Period</td><td>1 000</td><td>2000 1494</td><td>4</td><td>int</td><td>OS_Global.c::OS_WD_S</td></tr><tr><td>TimeDex</td><td>1 605</td><td>2000 1498</td><td>4</td><td>int</td><td>OS_Global.c::OS_WD_S</td></tr><tr><td>OS_pTLS</td><td>2000 1934</td><td>2000 1544</td><td>4</td><td>void*</td><td>OS_Global.c</td></tr><tr><td>OS_pTickHookRoot</td><td>2000 1440</td><td>2000 1524</td><td>4</td><td>struct OS_TICK_</td><td>OS_Global.c</td></tr><tr><td>OS_pSemaRoot</td><td>2000 13C8</td><td>2000 1540</td><td>4</td><td>struct OS_SEMA</td><td>OS_Global.c</td></tr></table>

# Note

When a variable is missing from the Global Data Window, it was not linked into the data image of the debuggee. This is in most cases the result of a compiler/linker optimization. 

# 4.10.1 Table Window

The Global Data Window shares multiple features with other table-based debug information windows provided by Ozone (see Table Windows on page 58). 

# 4.10.2 Data Breakpoint Indicator

A breakpoint icon preceding a global variable’s name indicates that a data breakpoint is set on the variable. 

# 4.10.3 Context Menu

The Global Data Window’s context menu provides the following actions: 

# Set/Clear/Edit Data Breakpoint

Sets/clears/edits a data breakpoint on the selected global variable (see Data Breakpoints on page 194). 

# Watch

Adds the selected global variable to the Watched Data Window. 

# Quick Watch

Shows the selected global variable within the Quick Watch Dialog. 

# Graph

Adds the selected global variable to the Data Sampling Window. 

# Show Value in Source

Displays the source code declaration location of the symbol pointed to within the Source Viewer. Only shown for pointer-type variables. 

# Show Value in Disassembly

Displays the disassembly location of the symbol pointed to within the Disassembly Window. Only shown for pointer-type variables. 

# Show Value in Data

Displays the memory location of the symbol pointed to within the Memory Window. Only shown for pointer-type variables. 

# Show Source

Displays the source code declaration location of the selected global variable within the Source Viewer (see Source Viewer on page 156). 

# Show Data

Displays the data location of the selected local variable in either the Memory Window (see Memory Window on page 135) or the Registers Window (see Registers Window on page 147). 

# Show In Memory Map

Displays the data location of the selected local variable within the Memory Usage Window (see Memory Usage Window on page 139). 

# Display (All) As

Changes the display format of the selected global variable or of all global variables (see Display Format on page 58). 

# Expand / Collapse All

Expands or collapses all top-level nodes. 

# Member Functions

Toggles the display of class member functions. 

# Filter Bar / Total Value Bar

Toggles the named table header bar. 

# Export

Opens a file dialog that enables users to export the table content to a CSV file. This action can also be executed from the project script using command Window.Export. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0065_Export_65bb4d83.jpg)


# 4.11 Instruction Trace Window

Ozone’s Instruction Trace Window displays the history of executed machine instructions. 

<table><tr><td colspan="6">CPU halt, Resuming</td></tr><tr><td colspan="6">Reset_Handler 7 cycles (5)</td></tr><tr><td>-942</td><td>08000340</td><td>4809</td><td>LDR</td><td colspan="2">R0, =RAM_segment_end_; [0x0800</td></tr><tr><td>-940</td><td>08000342</td><td>F020 0007</td><td>BIC</td><td>R0, R0, #7</td><td>bic r0, #0x7</td></tr><tr><td>-939</td><td>08000346</td><td>4685</td><td>MOV</td><td>SP, R0</td><td>mov sp, r0</td></tr><tr><td>-938</td><td>08000348</td><td>4808</td><td>LDR</td><td colspan="2">R0, =SystemInit ; [0x0800036C] =0x</td></tr><tr><td>-936</td><td>0800034A</td><td>4780</td><td>BLX</td><td>R0</td><td>blx r0</td></tr><tr><td colspan="6">+ SystemInit 58 cycles (35)</td></tr><tr><td colspan="6">+ Reset_Handler 17 cycles (10)</td></tr><tr><td colspan="6">+ _start 25 cycles (15)</td></tr><tr><td colspan="6">+ memory_copy 290 cycles (197)</td></tr><tr><td colspan="6">- start 5 cycles (4)</td></tr><tr><td>-545</td><td>0800021A</td><td>4830</td><td>LDR</td><td colspan="2">R0, =text_load_start_; [0x0800</td></tr><tr><td>-544</td><td>0800021C</td><td>4930</td><td>LDR</td><td colspan="2">R1, =text_start_; [0x080002E0]</td></tr><tr><td>-542</td><td>0800021E</td><td>4A31</td><td>LDR</td><td colspan="2">R2, =text_end_; [0x080002E4] =</td></tr><tr><td>-541</td><td>08000220</td><td>F000 F83D</td><td>BL</td><td>memory_copy ; 0x0800029E</td><td>bl memo</td></tr><tr><td colspan="6">- memory_copy 4 cycles (3)</td></tr><tr><td>-540</td><td>0800029E</td><td>4288</td><td>CMP</td><td>R0, R1</td><td>cmp r0, r1</td></tr><tr><td>-539</td><td>080002A0</td><td>D007</td><td>BEQ</td><td>0x080002B2</td><td>beq 2f</td></tr><tr><td>-537</td><td>080002B2</td><td>4770</td><td>BX</td><td>LR bx lr</td><td></td></tr><tr><td colspan="6">- start 5 cycles (4)</td></tr><tr><td>-536</td><td>08000224</td><td>4830</td><td>LDR</td><td colspan="2">R0, =fast_load_start_; [0x0800</td></tr><tr><td>-535</td><td>08000226</td><td>4931</td><td>LDR</td><td colspan="2">R1, =fast_start_; [0x080002EC]</td></tr><tr><td>-533</td><td>08000228</td><td>4A31</td><td>LDR</td><td colspan="2">R2, =fast_end_; [0x080002F0] =</td></tr><tr><td>-532</td><td>0800022A</td><td>F000 F838</td><td>BL</td><td colspan="2">memory_copy ; 0x0800029E bl memo</td></tr><tr><td colspan="6">- memory_copy 7 cycles (5)</td></tr><tr><td>-531</td><td>0800029E</td><td>4288</td><td>CMP</td><td>R0, R1 cmp rO, r1</td><td></td></tr></table>

# 4.11.1 Setup

Section Setting Up Trace on page 210 explains how to configure Ozone and the hardware setup for trace, thereby enabling the Instruction Trace Window. 

# 4.11.2 Instruction Row

The information displayed within a single text line of the Instruction Trace Window is partitioned in the following way: 

<table><tr><td>Timestamp</td><td>Address</td><td>Encoding</td><td>Mnemonic</td><td>Operands</td></tr><tr><td>0.000 100 005</td><td>0800297C</td><td>B538</td><td>PUSH</td><td>{R3-R5,LR}</td></tr></table>

# 4.11.3 Instruction Stack

The Instruction Trace Window displays the program’s instruction execution history as a stack of machine instructions. The instruction at the bottom of the stack has been executed most recently. The instruction at the top of the stack was executed least recently. 

# 4.11.4 Trace Blocks

The instruction stack is partitioned into trace blocks. A trace block contains the instructions that were executed between two consecutive program halt events. Each time the target halts on a new PC, an additional trace block is appended to the bottom of the instructions stack. 

A trace block may not contain all instructions that were executed between two consecutive halt events. This may be due to hardware limitations, such as a finite trace buffer capacity, or due to the software limit opposed by VAR_TRACE_MAX_INST_CNT. As a result, trace blocks may be disconnected. 

CPU halt at breakpoint, Stepping over 

Each trace block has got a header bar which acts as a visual separator between trace blocks. The trace block header informs about the debug event that caused the program to halt and also informs about the debug event that caused the program to resume. 

# 4.11.5 Call Frames

A trace block is partitioned into a set of call frames. Each call frame contains the set of instructions that were executed between entry to and exit from a program function. Call frames can be collapsed or expanded to hide or reveal the affiliated instructions. 

<table><tr><td>□ main</td><td>188 ns (3)</td></tr></table>

The header of a call frame informs about the function name, the number of instructions executed and the total CPU time spend in the call frame. 

# 4.11.6 Backtrace Highlighting

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0066_4.11.6_Backtrace_Highlighting_9f6fc542.jpg)


Both code windows highlight the instruction that is selected within the Instruction Trace Window. This enables users to quickly understand past program flow while key-navigating through instruction rows. The default color used for backtrace highlighting is yellow and can be adjusted via command Edit.Color (see Edit.Color on page 309) or via the User Preference Dialog (see User Preference Dialog on page 86). The backtrace highlighting feature can be toggled via the User Preference Dialog or via the context menu of the Instruction Trace Window. 

# 4.11.7 Text Search

Ozone provides the Find In Trace Dialog to perform text pattern searches within the data contents of the Instruction Trace Window. 

# 4.11.8 Key Bindings

The table below provides an overview of the Instruction Trace Window’s special-purpose key bindings. 

<table><tr><td>Hotkey</td><td>Description</td></tr><tr><td>+</td><td>Expands the selected call frame.</td></tr><tr><td>-</td><td>Collapses the selected call frame.</td></tr><tr><td>Alt+Up</td><td>Selects and scroll to the first (topmost) instruction of the call frame.</td></tr><tr><td>Alt+Down</td><td>Selects and scroll to the last (bottommost) instruction of the call frame.</td></tr><tr><td>Alt+Home</td><td>Selects and scroll to the first (topmost) instruction of the trace block.</td></tr><tr><td>Alt+End</td><td>Selects and scroll to the last (bottommost) instruction of the trace block.</td></tr></table>

Next to these keyboard shortcuts, the Instruction Trace Window also supports the standard hotkeys provided by debug windows (see Standard Shortcuts on page 52) and code windows {see Text Cursor Navigation Shortcuts on page 56}. 

# 4.11.9 Context Menu

The context menu of the Instruction Trace Window provides the following operations: 

# Copy

Copies the selected text to the clipboard. 

# Set / Clear Breakpoint

Sets or clears a breakpoint on the selected instruction. 

# Set Tracepoint (Start/Stop)

Sets a tracepoint on the selected machine instruction (see Tracepoints on page 212). 

# Show Source

Displays the source code line associated with the selected instruction in the Source Viewer (see Source Viewer on page 156) 

# Show Disassembly

Displays the selected instruction in the Disassembly Window (see Disassembly Window on page 117) 

# Toggle Reference

Toggles the time reference point on the selected instruction. 

# Clear All References

Clears all time reference points 

# Go To Reference

Scrolls to the time reference point preceding the 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0067_Go_To_Reference_bbbbc529.jpg)


selected instruction. 

# First in Function

Scrolls to the least recent instruction of the selected call frame. 

# Last in Function

Scrolls to the most recent instruction of the selected call frame. 

# First in Trace Block

Scrolls to the least recent instruction of the current trace block. 

# Last in Trace Block

Scrolls to the most recent instruction of the current trace block. 

# Expand/Collapse All

Expands/Collapses all call frame. 

# Instruction Encodings

Toggles the display of instruction encodings. 

# Timestamps

Selects the time stamp format (see Trace Timestamp Formats on page 269). 

# Reset Data

Resets the session’s trace and sampling data. This action can also be executed from the project script using command Timeline.Reset (see Timeline.Reset on page 363). 

# Find In Trace

Opens the Find In Trace Dialog with the word under the cursor (see Find In Trace Dialog on page 73). 

# Export

Opens a dialog that enables users to export the window contents to a CSV file. This action can also be executed from the project script using command Export.Trace. 

# 4.11.10 Instruction Trace Window Preferences

Section Instruction Trace Window Settings on page 88 lists all user preference settings pertaining to the Instruction Trace Window. 

# 4.11.11 Selective Tracing

Ozone can instruct the target to constrain trace data output to individual address ranges (see Tracepoints on page 212). When selective tracing is active, it acts as a hardware prefilter of trace data. 

# 4.11.12 Limitations

The Instruction Trace Window currently cannot be used in conjunction with the Terminal Window’s printf via SWO feature. 

# 4.12 Local Data Window

Ozone’s Local Data Window displays local variables and function parameters. 

<table><tr><td colspan="6">Local Data</td></tr><tr><td>Name</td><td>Value</td><td>Location</td><td>Size</td><td>Type</td><td>Scope</td></tr><tr><td>pucQueueStorage</td><td></td><td></td><td>4</td><td>uchar*</td><td>queue.c::xQueueGeneri</td></tr><tr><td>pxNewQueue</td><td>2000 00E8</td><td>R0</td><td>4</td><td>struct QueueDef_t</td><td>queue.c::xQueueGeneri</td></tr><tr><td>pcHead</td><td>6800 0130</td><td>2000 00E8</td><td>4</td><td>char*</td><td>queue.c::QueueDef_t</td></tr><tr><td>pcWriteTo</td><td>6F6C 6C61</td><td>2000 00EC</td><td>4</td><td>char*</td><td>queue.c::QueueDef_t</td></tr><tr><td>u</td><td></td><td>2000 00F0</td><td>8</td><td>union</td><td>queue.c::QueueDef_t</td></tr><tr><td>xTasksWaitingToSend</td><td></td><td>2000 00F8</td><td>20</td><td>struct xLIST</td><td>queue.c::QueueDef_t</td></tr><tr><td>uxNumberOfItems</td><td>1</td><td>2000 00F8</td><td>4</td><td>volatile ulong</td><td>queue.c::xLIST</td></tr><tr><td>pxIndex</td><td>2000 00F8</td><td>2000 00FC</td><td>4</td><td>struct xLIST_ITEM</td><td>queue.c::xLIST</td></tr><tr><td>xListEnd</td><td></td><td>2000 0100</td><td>12</td><td>struct xMINI_LIST_</td><td>queue.c::xLIST</td></tr><tr><td>xTasksWaitingToRece</td><td></td><td>2000 010C</td><td>20</td><td>struct xLIST</td><td>queue.c::QueueDef_t</td></tr><tr><td>uxMessagesWaiting</td><td>0</td><td>2000 0120</td><td>4</td><td>volatile ulong</td><td>queue.c::QueueDef_t</td></tr><tr><td>uxLength</td><td>1</td><td>2000 0124</td><td>4</td><td>ulong</td><td>queue.c::QueueDef_t</td></tr><tr><td>uxItemSize</td><td>1</td><td>2000 0128</td><td>4</td><td>ulong</td><td>queue.c::QueueDef_t</td></tr><tr><td>cRxLock</td><td>0 (&#x27;\o&#x27;)</td><td>2000 012C</td><td>1</td><td>volatile char</td><td>queue.c::QueueDef_t</td></tr><tr><td>cTxLock</td><td>0 (&#x27;\o&#x27;)</td><td>2000 012D</td><td>1</td><td>volatile char</td><td>queue.c::QueueDef_t</td></tr><tr><td>ucQueueType</td><td>232 (&#x27;è&#x27;)</td><td></td><td>1</td><td>const uchar</td><td>queue.c::xQueueGeneri</td></tr><tr><td>uxItemSize</td><td>4</td><td></td><td>4</td><td>const ulong</td><td>queue.c::xQueueGeneri</td></tr></table>

# 4.12.1 Overview

The Local Data Window enables users to inspect the local variables of any function on the call stack. To change the Local Data Window’s output to an arbitrary function on the call stack, the function must be selected within the Source Viewer or the Call Stack Window. Once the program is stepped, the output will switch back to the current function. 

# 4.12.2 Auto Mode

The Local Data Window provides an “auto mode” display option; when this option is active, the window displays all global variables referenced within the current function alongside the function’s local variables. Auto mode is inactive by default and can be toggled from the window’s context menu. 

# 4.12.3 Data Breakpoint Indicator

A breakpoint icon preceding a local variable’s name indicates that a data breakpoint is set on the variable. 

# 4.12.4 Context Menu

The Local Data Window’s context menu provides the following actions: 

# Set/Clear/Edit Data Breakpoint

Sets/clears/edits a data breakpoint on the selected symbol (see Data Breakpoints on page 194). 

# Watch

Adds the selected local variable to the Watched Data Window (see Watched Data Window on page 176). 

# Quick Watch

Shows the selected local variable within the Quick Watch Dialog (see Quick Watch Dialog on page 94). 

# Graph

Adds the selected local variable to the Data Sampling Window (see Data Sampling Window on page 114). 

# Show Value in Source

Displays the source code declaration location of the symbol pointed to within the Source Viewer. Only shown for pointer-type variables. 

# Show Value in Disassembly

Displays the disassembly location of the symbol pointed to within the Disassembly Window. Only shown for pointer-type variables. 

# Show Value in Data

Displays the memory location of the symbol pointed to within the Memory Window. Only shown for pointer-type variables. 

# Show Source

Displays the source code declaration location of the selected local variable in the Source Viewer (see Source Viewer on page 156). 

# Show Data

Displays the data location of the selected local variable in either the Memory Window (see Memory Window on page 135) or the Registers Window (see Registers Window on page 147). 

# Display (All) As

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0068_Display_(All)_As_ddde59be.jpg)


Changes the display format of the selected symbol or of all symbols (see Display Format on page 58). 

# Expand / Collapse All

Expands or collapses all top-level nodes. 

# Member Functions

Toggles the display of class member functions. This item is only visible when the debuggee’s source language is C++. 

# Auto Mode

Specifies whether the “auto mode” display option is active (see Auto Mode on page 132). 

# Filter Bar / Total Value Bar

Toggles the named table header bar. 

# Export

Opens a file dialog that enables users to export the table content to a CSV file. This action can also be executed from the project script using command Window.Export. 

# 4.12.5 Table Window

The Local Data Window shares multiple features with other table-based debug information windows provided by Ozone (see Table Windows on page 58). 

# 4.13 Memory Window

Ozone’s Memory Window enables users to observe and edit target memory content. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0069_4.13_Memory_Window_8f6a8907.jpg)


# 4.13.1 Window Layout

The memory window displays target memory content using the following layout: 

# Address Section

The data column on the left side of the Memory Window displays the row’s start address. 

# Hex Section

The central data column displays memory content as hexadecimal values. The value block size can be adjusted to 1, 2 or 4 bytes. In the illustration above, the display mode is set to 2 bytes per block value. 

# Text Section

The data column on the right side of the Memory Window displays the textual interpretation (Latin1-decoding) of target memory data. 

# 4.13.2 Base Address

The address of the first byte displayed within the Memory Window is referred to as the window’s base address. 

# 4.13.2.1 Setting the Base Address

The base address of the Memory Window can be set in any of the following ways: 

via command Show.Data. 

• via the goto-dialog accessible from the context menu. 

• via the toolbar’s input box. 

In each case, the following input formats are understood: 

<table><tr><td>Input Format</td><td>Example</td></tr><tr><td>Address</td><td>0x20000000</td></tr><tr><td>Address range</td><td>0x20000000, 0x200</td></tr><tr><td>Symbol</td><td>OS_Global</td></tr><tr><td>Register Name</td><td>SP</td></tr><tr><td>Expression</td><td>OS_Global-&gt;pTask + 0x4</td></tr></table>

For details on supported expressions, see Working With Expressions on page 205. When the base address input has a deducible byte size, the corresponding address range is selected and highlighted. 

# 4.13.3 Drag & Drop

The Memory Window accepts drops of symbol/register names. When an item is dropped onto the window, the item’s address range is highlighted and scrolled into view. 

# 4.13.4 Toolbar

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0070_4.13.4_Toolbar_36ae7e91.jpg)


The Memory Window’s toolbar provides quick access to the window’s options. All toolbar actions can also be accessed via the window’s context menu. 

The toolbar can be shown and hidden via the context menu entry “Toolbar”. If this entry is checked, the toolbar is shown, if it is unchecked, the toolbar is hidden. 

The toolbar elements are described below. 

# Address Box

The toolbar’s address box provides a quick way of modifying the base address, i.e. the memory address of the first byte that is displayed within the Memory Window. When a pointer expression is input into the address box, the Memory Window automatically scrolls to the address pointed to each time it changes. 

# Access Width

The blue tool buttons allow users to specify the memory access width. The access width determines whether memory is accessed in chunks of bytes (access width 1), half words (access width 2) or words (access width 4). 

# Display Mode

The red tool buttons let users choose the display mode. There are three display modes that correspond to the byte size of each hexadecimal value displayed within the hex section. The display mode can be set to 1, 2 or 4 bytes per value. 

# Fill Memory

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0071_Fill_Memory_cbd101ce.jpg)


Opens the Fill Memory Dialog (see Memory Dialog on page 75) 

# Save Memory Data

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0072_Save_Memory_Data_c12dd0a1.jpg)


Opens the Save Memory Dialog (see Memory Dialog on page 75) 

# Load Memory Data

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0073_Load_Memory_Data_22c37316.jpg)


Opens the Load Memory Dialog (see Memory Dialog on page 75) 

# Periodic Refresh

Specifies the periodic refresh interval while the program is running (see Periodic Update on page 137). 

# 4.13.5 Memory Dialog

The Fill Memory, Save Memory and Load Memory features of the Memory Window are implemented by means of the Memory Dialog (see Memory Dialog on page 137). 

# 4.13.6 Change Level Highlighting

The Memory Window employs change level highlighting (see Change Level Highlighting on page 137). 

# 4.13.7 Periodic Update

The Memory Window is capable of periodically updating the displayed memory area at a fixed rate. The refresh interval can be specified via the Auto Refresh Dialog that can be accessed from the toolbar or from the context menu. The periodic refresh feature is automatically enabled when the program is resumed and is deactivated when the program is halted. It is globally disabled by clicking on the dialog’s disable button. 

# 4.13.8 User Input

The current input cursor is shown as a blue box highlight. By pressing a text key, an edit box will pop up over the selected value that enables the value to be edited. Pressing enter will accept the changes and write the modified value to target memory. 

# 4.13.9 Copy and Paste

The Memory Window enables users to select memory regions and copy the selected content into the clipboard in one of multiple formats (see Context Menu on page 132). The current clipboard content can be pasted into a target memory by setting the cursor at the desired base address and then pressing hotkey Ctrl+V. 

# 4.13.10 Context Menu

The Memory Window’s context menu provides the following actions: 

# Copy

Copies the text selected within the hex-section to the clipboard. 

# Copy Special

A submenu with 4 entries: 

• Copy Text: copies the selected text-section content to the clipboard. 

• Copy Hex: copies the selected hexadecimals in textual format to the clipboard. 

Copy Hex As C-Initializer: copies the selected hexadecimals as comma separated list in textual format to the clipboard (e.g. “0xAB, 0x23, 0x00”) 

Copy Binary: copies the selected hexadecimals as octet-8 raw binary data to the clipboard. 

# Show Disassembly

Displays the address under the cursor within the Disassembly Window (see Disassembly Window on page 117). 

# Show Data

Sets the base address to the address under the cursor. 

# Display Mode

Sets the display mode to either 1, 2 or 4 bytes per hexadecimal block. 

# Access Mode

Sets the memory access width to either byte (1), half-word (2), word (4) or automatic (0) access. 

# Fill

Opens the Fill Memory Dialog (see Memory Dialog on page 137). 

# Save

Opens the Save Memory Dialog (see Memory Dialog on page 137). 

# Load

Opens the Load Memory Dialog (see Memory Dialog on page 137). 

# Go Back

Sets the base address to its previous value. 

# Go To

Opens an input dialog that enables users to change the base address (see Base Address on page 135). 

# Toolbar

Opens the Auto Refresh Dialog from which the window’s periodic update interval can be set (see Periodic Update on page 137). 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0074_Toolbar_29233f3b.jpg)


# Toolbar

Toggles the display of the window’s toolbar. 

# 4.13.11 Multiple Instances

Users may add as many Memory Windows to the Main Window as desired. 

# 4.14 Memory Usage Window

Ozone’s Memory Usage Window displays the type of target memory content. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0075_4.14_Memory_Usage_Window_8080ea95.jpg)


The Memory Usage Window’s main areas of application are: 

# Identifying invalid memory usage

A program data symbol may have been erroneously stored to a special-purpose RAM region such as a trace buffer. Another example would be a function that was downloaded to a nonexecutable memory area. 

# Identifying erroneous build settings

A linker may have placed program functions outside the target’s FLASH address range or program variables outside the RAM address range. 

# 4.14.1 Window Layout

Memory regions are grouped into three columns: segments, data sections, and symbols. 

# Segments

The first column shown within the Memory Usage Window displays the memory type. Usually, the target will have a flash and a RAM segment which are displayed here. When no memory segment information was made available to the window, the segment column will be invisible. 

# Data Sections

The central column of the Memory Usage Window displays the arrangement of ELF file data sections within the containing segment. 

# Symbols

The right-hand column of the Memory Usage Window displays the arrangement of program symbols (functions and variables) within the containing data section. 

# 4.14.2 Setup

Section and symbol regions are automatically initialized from ELF program file data when the program file is opened. Segment information must be supplied via a map file (see below). 

# 4.14.2.1 Supplying Memory Segment Information

Ozone obtains memory segment information from the memory map file that was set via command Target.LoadMemoryMap (see Target.LoadMemoryMap on page 362). Individual segments can be added to the memory map via command Target.AddMemorySegment (see Target.AddMemorySegment on page 363). 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0076_4.14.2.1_Supplying_Memory_Segment_Information_5381c46a.jpg)


Memory segments can also be specified using the Memory Regions dialog shown above, which can be accessed from the context menu. Button “Import” adds memory segments from an Embedded Studio memory map file. 

# 4.14.3 Interaction

This section describes how users can interact with the Memory Usage Window. 

# 4.14.3.1 Scrolling

The address range currently displayed within the Memory Usage Window can be scrolled in any of the following ways: 

• via the window’s scrollbars. 

• via the horizontal or vertical mouse wheel 

• by clicking somewhere and dragging the clicked spot to a new location. 

# 4.14.3.2 Zooming

The vertical scale of the memory usage plot is given as the number of bytes that fit into view. The vertical scale can be adjusted in the ways described below. 

# ROI Zooming

When the mouse cursor is moved over the memory usage plot while the left mouse button is held down, a selection rectangle is shown. Once the mouse button is released, the view will be scaled up (zoomed in) in order to match the selected region. The ROI selection process can be canceled using the ESC key. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0077_ROI_Zooming_80273d24.jpg)


# Mouse Zooming

The view can be scaled around the mouse cursor position by scrolling the vertical mouse wheel while holding down a control key. Using mouse wheel zooming, the region under the cursor will not change position while the plot’s zoom level is adjusted. 

# Zooming via Hotkey

The view can be zoomed in or out by pressing the plus or minus key. 

# Double-Click Zooming

A double-click on a region fits the region into view. 

# Zooming via slider control in toolbar

The toolbar of the memory usage window offers a slider allowing to control the zoom level. The toolbar can be shown and hidden via the context menu entry “Toolbar”. If this entry is checked, the toolbar is shown, if it is unchecked, the toolbar is hidden. 

# 4.14.4 Context Menu

The Memory Usage Window’s context menu provides the following actions: 

# Set/Clear Breakpoint

Sets or clears a breakpoint on the selected function. 

# Show Source

Shows the source code location of the selected memory region within the Source Viewer (see Source Viewer on page 156). 

# Show Disassembly

Shows the disassembly of with the selected memory region within the Disassembly Window (see Disassembly Window on page 117). 

# Show Data

Shows the selected memory region within the Memory Window (see Memory Window on page 135). 

# Zoom In

Increases the zoom level. 

# Zoom Out

Decreases the zoom level. 

# Show All Regions

Resets the zoom level so that all memory regions are fully visible. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0078_Show_All_Regions_1088b4de.jpg)


# Go To...

Opens an input dialog that enables users to input the address range or symbol name to scroll to. 

# Edit Regions

Opens the memory segment dialog (see Supplying Memory Segment Information on page 140). 

# Toolbar

Toggles the display of the toolbar. 

# 4.15 SmartView Window

The SmartView window allows an in-depth look into internal data structures of the application or the core by retrieving the information from the target and arranging it in an easy to comprehend table view. Linked lists, for example, can be examined inside the watched data window, each next pointer opening a new sub-tree containing the next element’s data, however this is a bit cumbersome. The SmartView window allows stepping through the whole list, extract all the information or just the information of interest, and display the data of all list elements in a table. 

Each plugin can provide multiple pages, allowing to focus on a different aspect of the respective target software. 

Multiple plugins can be loaded at the same time. This is handy for target applications consisting of multiple building blocks (such as the SEGGER middleware libraries). Once a script is written for a building block it can be used in all applications where this building block is used, alongside the scripts for the other building blocks present in the respective target software. 

Multiple SmartView windows may be opened at the same time. This allows for displaying multiple pages of multiple scripts at the same time. 

<table><tr><td colspan="8">SmartView 1 (emFile/Global)</td></tr><tr><td colspan="8">Plug-in/Page: emFile/Global</td></tr><tr><td colspan="2">Item</td><td colspan="6">Value</td></tr><tr><td colspan="2">Number of sector buffers</td><td colspan="6">4</td></tr><tr><td colspan="2">Max sector size</td><td colspan="6">2048 bytes</td></tr><tr><td colspan="2">Is inited</td><td colspan="6">Yes</td></tr><tr><td colspan="2">Is storage inited</td><td colspan="6">Yes</td></tr><tr><td colspan="2">Number of volumes</td><td colspan="6">4</td></tr><tr><td colspan="2">Write mode</td><td colspan="6">Safe</td></tr><tr><td colspan="2">File buffer size</td><td colspan="6">2048 bytes</td></tr><tr><td colspan="2">File buffer flags</td><td colspan="6">Read/write</td></tr><tr><td colspan="2">Copyright</td><td colspan="6">SEGGER emFile V51800u</td></tr><tr><td colspan="8">SmartView 2 (emFile/Global/File Handles)</td></tr><tr><td colspan="8">Plug-in/Page: emFile/Global/File Handles</td></tr><tr><td>Id</td><td>In Use</td><td>File Object</td><td>Access Mode</td><td>Cursor Pos</td><td>Last Error</td><td>File Buffer</td><td></td></tr><tr><td>0x1fff2450</td><td>Yes</td><td>diskpart:0:\File.txt</td><td>&quot;r&quot;</td><td>0</td><td>0</td><td>Position: 0, size: 2048 bytes, used: 0 bytes, dirty: No, flags: Read/write</td><td></td></tr><tr><td>0x1fff401c</td><td>Yes</td><td>diskpart:0:\FileCrypt.txt</td><td>&quot;w&quot;</td><td>13</td><td>0</td><td>Position: 0, size: 2048 bytes, used: 13 bytes, dirty: Yes, flags: Read/write</td><td></td></tr><tr><td>0x1fff4848</td><td>No</td><td>0x0</td><td>&quot;r&quot;</td><td>4</td><td>0</td><td>Position: 0, size: 2048 bytes, used: 4 bytes, dirty: No, flags: Read/write</td><td></td></tr><tr><td>0x1fff5074</td><td>Yes</td><td>diskpart:1:\File3.txt</td><td>&quot;w+&quot;</td><td>128</td><td>0</td><td>Position: 0, size: 2048 bytes, used: 0 bytes, dirty: No, flags: Read/write</td><td></td></tr><tr><td colspan="8">SmartView 3 (emFile/Global/File Objects)</td></tr><tr><td colspan="8">Plug-in/Page: emFile/Global/File Objects</td></tr><tr><td>Id</td><td>Status</td><td>File Name</td><td>Size</td><td>Volume</td><td>Partition</td><td>Encryption</td><td></td></tr><tr><td>0x1fff2468</td><td>Used by 1 handles</td><td>diskpart:0:\File.txt</td><td>4 bytes</td><td>Volume 1</td><td>FAT, Sector: 11, Position: 1</td><td>No encryption</td><td></td></tr><tr><td>0x1fff3ee4</td><td>Used by 1 handles</td><td>diskpart:1:\File3.txt</td><td>128 bytes</td><td>Volume 2</td><td>FAT, Sector: 11, Position: 1</td><td>No encryption</td><td></td></tr><tr><td>0x1fff58fc</td><td>Used by 1 handles</td><td>diskpart:0:\FileCrypt.txt</td><td>0 bytes</td><td>Volume 1</td><td>FAT, Sector: 11, Position: 3</td><td>Encryption size: 0 bytes, Context: MainTask._Context, By</td><td></td></tr></table>


Three SmartView Windows displaying emFile information. 


# 4.15.1 SmartView Plugin Concept

The SmartView window’s logic is provided by a JavaScript plugin. By implementing a new plugin following the rules laid out in section SmartView Plugin on page 244 support for a new building block can be added to Ozone. It is also possible to quickly implement a script allowing for displaying the content of a complex data structure in user code in a comprehensive, human-readable way. 

A plugin is loaded by means of the command Project.SetSmartViewPlugin on page 344. When this command is placed into project script function OnProjectLoad, the plugin will be loaded each time the project is opened. Refer to Project File Example on page 180 for further information. 

# 4.15.1.1 Available SmartView Plugins

<table><tr><td>Middleware</td><td>File Name</td></tr><tr><td>emFile</td><td>emFile.js</td></tr><tr><td>emNet</td><td>emNet.js</td></tr><tr><td>uKOS-X</td><td>uKOS.js</td></tr></table>

# 4.15.2 Selecting Pages

The page to be displayed in a dedicated SmartView window can be selected via the drop-down box on the right side of the toolbar. If the toolbar is not visible it can be shown via the context menu (see section Context Menu on page 141). 

The drop-down box displays all pages provided by all plugins which are currently loaded in the Ozone project. For each available page the plugin name precedes the page name. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0079_4.15.2_Selecting_Pages_364effd9.jpg)


# 4.15.3 Context Menu

# Refresh

Refreshes the content of the page currently displayed in the respective SmartView window. 

# Reload Plugin

Reloads the JavaScript plugin. This action must be triggered in order for changes to the script file to take effect. 

# Edit Plugin

Opens the JavaScript source code file within the Source Viewer, where it can be edited. 

# Toolbar

Shows or hides the toolbar. Allows gaining some space in the vertical dimension for content display on the cost of the ability to switch to a different page. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0080_Toolbar_dd26531e.jpg)


# Export...

Opens a file dialog that enables users to export the table content to a CSV file. This action can also be executed from the project script using command Window.Export. 

# 4.16 Power Sampling Window

Ozone’s Power Sampling Window employs SEGGER’s Power Trace (PTRACE) API to track the current drawn by the target. The resulting sampling data is displayed in a tabular fashion. 

<table><tr><td colspan="3">Power Sampling</td></tr><tr><td>Index</td><td>Time</td><td>Ch 0</td></tr><tr><td>0</td><td>0.468 031 s</td><td>61.974 mA</td></tr><tr><td>1</td><td>0.468 231 s</td><td>61.657 mA</td></tr><tr><td>2</td><td>0.468 431 s</td><td>61.560 mA</td></tr><tr><td>3</td><td>0.468 631 s</td><td>62.096 mA</td></tr><tr><td>4</td><td>0.468 831 s</td><td>61.682 mA</td></tr><tr><td>5</td><td>0.469 031 s</td><td>61.560 mA</td></tr><tr><td>6</td><td>0.469 230 s</td><td>61.755 mA</td></tr><tr><td>7</td><td>0.469 430 s</td><td>61.901 mA</td></tr><tr><td>8</td><td>0.469 630 s</td><td>62.218 mA</td></tr><tr><td>9</td><td>0.469 830 s</td><td>62.120 mA</td></tr><tr><td>10</td><td>0.470 030 s</td><td>61.901 mA</td></tr><tr><td>11</td><td>0.470 230 s</td><td>61.511 mA</td></tr><tr><td>12</td><td>0.470 430 s</td><td>62.193 mA</td></tr></table>

# 4.16.1 Hardware Requirements

The Power Sampling Window requires the target to be powered by J-Link/J-Trace, i.e. over the debug interface. It is to a high degree target-dependent if power supply via the target interface is supported. Please contact SEGGER if unsure about the capabilities of your device. 

In case your target does not support power via J-Link/J-Trace, you may still want to check out Ozone’s power profiling capabilities using SEGGER’s Cortex-M trace reference board. 

# 4.16.2 Setup

Power output of the debug probe to the target is switched off per default. Therefore, Ozone must be instructed to activate power output to the target before a target connection is established. To do this, system variable VAR_TARGET_POWER_ON is provided. The expected way to enable power output to the target is to add the statement 

```javascript
Edit.SysVar(VAR_TARGET_POWER_ON,1); 
```

to project script function OnProjectLoad (see Event Handler Functions on page 227). 

Power sampling also requires that a positive sampling rate is configured, see below. 

# 4.16.3 Sampling Frequency

The power sampling frequency can be adjusted via the context menu or via command Edit.SysVar using argument VAR_POWER_SAMPLING_SPEED. A sampling frequency of 0 disables power sampling. 

The sampling frequency can be assigned persistently to the project by placing its command into project script function OnProjectLoad. 

The sampling frequency can also be changed via the drop-down field in the toolbar. If the toolbar is not shown it can be made visibile via the context menu. 

Power sampling starts automatically each time the program is resumed and stops automatically each time the program halts. 

# 4.16.4 Data Limit

User preference PREF_MAX_POWER_SAMPLES sets the data limit of the power sampling window. The default data limit is 10M samples. When the data limit is reached, data acquisition will continue but the oldest samples will be overwritten. 

# 4.16.5 Timeline

Power sampling data, together with symbol and instruction trace data, is visualized in a combined signal plot (see Timeline Window on page 165). This enables users to establish a link between target power consumption and program execution. To further support this correspondence, the selected table row of the Power Sampling Window is synchronized with the sample cursor of the Timeline Window. 

# 4.16.6 Context Menu

The context menu of the Power Sampling Window provides the following actions: 

# Sampling Frequency

Selects the power sampling frequency. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0081_Selects_the_power_sampling_frequency_38b905d7.jpg)


# Goto Time

Opens an input dialog that enables users to scroll to a particular table row. 

# Export

Opens a file dialog that enables users to export the sampling data to a CSV file. This action can also be executed from the project script using command Export.PowerGraphs. 

# Reset Data

Resets the session’s sampling data. This action can also be executed from the project script using command Timeline.Reset (see Timeline.Reset on page 363). 

# Toolbar

Toggles the toolbar. 

# 4.16.7 Power Sampling Window Preferences

Section Power Sampling Window Settings on page 88 lists all user preference settings pertaining to the Power Sampling Window. 

# 4.17 Registers Window

Ozone’s Registers Window displays the state of the target’s core, system and peripheral registers. 

<table><tr><td colspan="4">Registers 1</td></tr><tr><td>Name</td><td>Value</td><td>Description</td><td>Address</td></tr><tr><td>CPU</td><td>643 Registers</td><td>CPU Registers</td><td></td></tr><tr><td>Core</td><td>27 Registers</td><td>All CPU Registers</td><td></td></tr><tr><td>FPU</td><td>33 Registers</td><td>FPU Registers</td><td></td></tr><tr><td>Peripherals</td><td>583 Registers</td><td>Memory-Mapped CPU Registers</td><td></td></tr><tr><td>FP</td><td>6 Registers</td><td>Floating-Point Extension</td><td>E000 EF34</td></tr><tr><td>FPCCR</td><td>C000 0000</td><td>Holds control data for the Floating Point Unit</td><td>E000 EF34</td></tr><tr><td>FPCAR</td><td>0000 0000</td><td>Holds the location of the unpopulated floating-po</td><td>E000 EF38</td></tr><tr><td>FPDSCR</td><td>0000 0000</td><td>Holds the default values for the floating-point sta</td><td>E000 EF3C</td></tr><tr><td>AHP</td><td>b&#x27;0</td><td>Default value for FPSCR.AHP</td><td>E000 EF3C</td></tr><tr><td>DN</td><td>b&#x27;0</td><td>Default value for FPSCR.DN</td><td>E000 EF3C</td></tr><tr><td>FZ</td><td>b&#x27;0</td><td>Default value for FPSCR.FZ</td><td>E000 EF3C</td></tr><tr><td>RMode</td><td>b&#x27;00</td><td>Default value for FPSCR.RMode</td><td>E000 EF3C</td></tr><tr><td>MVFR2</td><td>0000 0000</td><td>Describes the features provided by the floating-1</td><td>E000 EF48</td></tr><tr><td>ICB</td><td>2 Registers</td><td>Implementation Control Block</td><td>E000 E004</td></tr><tr><td>ITM</td><td>266 Registers</td><td>Instrumentation Macrocell</td><td>E000 0000</td></tr><tr><td>Peripherals</td><td>2588 Registers</td><td>Memory-Mapped Registers</td><td></td></tr><tr><td>AFEC</td><td>58 Registers</td><td></td><td></td></tr><tr><td>AFECO</td><td>29 Registers</td><td>Analog Front-End Controller</td><td>4003 C000</td></tr><tr><td>AFEC1</td><td>29 Registers</td><td>Analog Front-End Controller</td><td>4006 4000</td></tr><tr><td>MCAN</td><td>88 Registers</td><td></td><td></td></tr><tr><td>PIO</td><td>275 Registers</td><td></td><td></td></tr><tr><td>PWM</td><td>216 Registers</td><td></td><td></td></tr></table>


Registers window displaying Cortex-M peripherals. 


# 4.17.1 SVD Files

The Registers Window relies on System View Description files (*.svd) that describe the register set of the target. The SVD standard is widely adopted − many MCU vendors provide SVD register set description files for their models. 

# Architecture-specific SVD-Files

Ozone ships with an SVD file for each supported target architecture. These files provide descriptions of all architecture-defined CPU, system and peripheral registers. Users select the SVD file that matches their target on the first page of the Project Wizard (see Project Wizard on page 35). 

# Vendor-specific SVD-Files

The project wizard also enables users to select an additional vendor-specific SVD file which describes the vendor-specific peripheral register set of the target. Note that Ozone does not ship with vendor-specific SVD files out of the box; users have to obtain the file from their MCU vendor. 

# Assigning SVD files to the Project

The SVD file selection can be assigned to a project by making corresponding calls to command Project.AddSvdFile from project script function OnProjectLoad. These calls are added automatically to Project Wizard generated projects. 

# 4.17.2 Register Groups

The Registers Window partitions target registers into the following groups: 

# Core Registers (Now)

CPU registers that are in use given the current operating mode of the target. 

# Core Registers (All)

All CPU registers, i.e. the combination of all operating mode registers. 

# FP Registers

Floating-point registers. This category is only available when the target includes a floating point unit. 

# System Registers (e.g. CP-15)

Architecture-defined registers that monitor and control system functions, such as coprocessor-15 registers on Cortex-A/R. As a defining criteria, these registers are mapped to machine instructions and not to memory. System registers can be accessed using commands Target.SetReg (see Target.SetReg on page 357) and Target.GetReg (see Target.GetReg on page 358). 

# Peripheral Registers (CPU)

Architecture-defined special function registers. As a defining criteria, these registers are memory-mapped. This group is shown below the CPU node. 

# Peripheral Registers

Implementation (or vendor)-defined special function registers. As a defining criteria, these registers are memory-mapped. This group is only shown when a vendor-specific register set description file was specified (see SVD Files on page 147). 

Peripheral registers can be accessed using commands: 

Target.ReadU32 (see Target.ReadU32 on page 359) 

• Target.WriteU32 (see Target.WriteU32 on page 358) 

Target.GetReg (see Target.GetReg on page 358) 

Target.SetReg (see Target.SetReg on page 357) 

# 4.17.3 Bit Fields

A register that does not contain a single value but rather one or multiple bit fields can be expanded or collapsed within the Registers Window so that its bit fields are shown or hidden. Bit fields can be edited just like normal register values. 

# Flag Strings

A bit field register that contains only bit fields of length 1 (flags) displays the state of it’s flags as a symbol string. These symbol strings are composed in the following way: the first letter of a flag’s name is displayed uppercase when the flag is set and lowercase when it is not set. 

# Editable Registers and Bit-Fields

Both registers and bit fields that are not marked as read-only within the loaded SVD file can be edited. 

# 4.17.4 Processor Operating Mode

An ARM processor’s current operating mode is displayed as the value of the current CPU registers group (compare with the title figure). An ARM processor can be in any of 7 operating modes: 

<table><tr><td>USR</td><td>SVC</td><td>ABT</td><td>IRQ</td><td>FIQ</td><td>SYS</td><td>UND</td></tr><tr><td>User</td><td>Supervisor</td><td>Abort</td><td>Interrupt</td><td>Fast IRQ</td><td>System</td><td>Undefined</td></tr></table>

ARM processor operating modes 

# 4.17.5 Register Display

Accessible from the context menu, the Register Display dialog enables users to specify which registers and register groups are shown by the Registers Window and which ones are hidden from display. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0082_4.17.5_Register_Display_fdc8094a.jpg)


# 4.17.6 Context Menu

The Registers Windows’s context menu provides the following actions: 

# Show Source

Displays the source code line affiliated with the register value (interpreted as instruction address). 

# Show Disassembly

Displays the disassembly at the register value. 

# Show Data

Displays the memory at the register value (interpreted as a memory address). 

# Display (All) As

Sets the display format of the selected item or the whole window. 

# Refresh Rate

Selects the refresh rate which is used to sample all peripheral registers that are selected for periodic update. 

The refresh rate can also be specified via the drop-down-box in the toolbar. If the toolbar is not shown it may be enabled via the context menu. 

# Expand / Collapse All

Expands or collapses all top-level nodes. 

# Add SVD File

Opens a file dialog which enables users to add an extra SVD file to the debug session. The change is not persistent and will be lost when the project is closed. 

# Display Registers

Displays the Register Display dialog that enables users to define which registers are visible. 

# Toolbar / Filter bar

Toggles display of the toolbar or filter bar, respectively. 

# Export

Opens a file dialog that enables users to export the table content to a CSV file. This action can also be executed from the project script using command Window.Export. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0083_Export_97d50672.jpg)


# 4.17.7 Automatic Updates

Reading a register may alter the state of a peripheral or a subsystem in the target. Therefore, by default, the registers window content is refreshed only when the target stops. Still, Ozone offers to periodically update the peripheral registers while the target is running. The rate can be specified via the drop-down field in the window’s toolbar as well as the context menu. 

The user needs to specify the registers to be affected by the periodic update. This is done by checking the checkbox in the column “Auto” in the respective registers row. That column may be hidden and can be made visible via the context menu of the table head line, which offers a choice of all available columns. 

Once the checkbox is checked and the refresh rate is set, the window will periodically read the register contents from the target and refresh the window content accordingly. 

# 4.17.8 Table Window

The Registers Window shares multiple features with other table-based debug information windows provided by Ozone (see Table Windows on page 58). 

# 4.17.9 Multiple Instances

Users may add as many Registers Windows to the Main Window as desired. 

# 4.18 RTOS Window

Ozone’s RTOS Window displays RTOS-specific application information and enables users to set the execution context of any RTOS task as the current context displayed by the debugger. 

<table><tr><td colspan="7">Tasks</td></tr><tr><td>Name</td><td>Run Count</td><td>Priority</td><td>Status</td><td>Timeout</td><td>Stack Info</td><td>Id</td></tr><tr><td>HP Task</td><td>97</td><td>100</td><td>Delayed</td><td>1 (970)</td><td>128 / 512 @ 0x200000C0</td><td>0x20</td></tr><tr><td>MP Task</td><td>954</td><td>75</td><td>Delayed</td><td>1 (970)</td><td>164 / 512 @ 0x2000031C</td><td>0x20</td></tr><tr><td>Eval Task</td><td>13</td><td>65</td><td>Waiting for Task Event</td><td></td><td>132 / 512 @ 0x200007D4</td><td>0x20</td></tr><tr><td>LP Task</td><td>942</td><td>50</td><td>Executing</td><td></td><td>144 / 512 @ 0x20000578</td><td>0x20</td></tr><tr><td>Background Task 5</td><td>1</td><td>6</td><td>Waiting for message in Mailb</td><td></td><td>164 / 256 @ 0x200010FC</td><td>0x20</td></tr><tr><td>Background Task 4</td><td>1</td><td>5</td><td>Waiting for message in Queu</td><td></td><td>164 / 256 @ 0x20000FFC</td><td>0x20</td></tr><tr><td>Background Task 3</td><td>2</td><td>4</td><td>Waiting for Event Object 0x2</td><td></td><td>156 / 256 @ 0x20000EFC</td><td>0x20</td></tr><tr><td>Background Task 2</td><td>1</td><td>3</td><td>Waiting for Memory Pool 0x2</td><td></td><td>156 / 256 @ 0x20000DFC</td><td>0x20</td></tr><tr><td>Background Task 1</td><td>1</td><td>2</td><td>Waiting for Semaphore 0x20</td><td></td><td>156 / 256 @ 0x20000CFC</td><td>0x20</td></tr><tr><td>Background Task 0</td><td>1</td><td>1</td><td>Waiting for Mutex 0x200012</td><td></td><td>156 / 256 @ 0x20000BFC</td><td>0x20</td></tr><tr><td>Idle</td><td></td><td></td><td></td><td></td><td></td><td></td></tr></table>


RTOS Window displaying a task list.


# 4.18.1 RTOS Plugin

The RTOS Window’s application logic is provided by a JavaScript plugin. By implementing a new plugin following the rules laid out in section RTOS Awareness Plugin on page 237, support for a specific embedded operating system can be added to the RTOS Window. 

Command Project.SetOSPlugin on page 343 loads an RTOS plugin. When this command is placed into project script function OnProjectLoad, the plugin will be loaded each time the project is opened. Refer to Project File Example on page 180 for further information. 

Ozone ships with multiple RTOS-awareness plugins. See Available RTOS Plugins on page 153 for a complete list. 

# 4.18.2 RTOS Informational Views

<table><tr><td colspan="6">Tasks</td></tr><tr><td>Timers</td><td>Name</td><td>Timeout</td><td colspan="2">Hook</td><td>Period</td></tr><tr><td>0x2000121C</td><td>TimerShort</td><td>10 (600)</td><td colspan="2">0x80001F1 (_TimerShort_Callback)</td><td>20</td></tr><tr><td>0x200011FC</td><td>TimerLong</td><td>10 (600)</td><td colspan="2">0x80001C9 (_TimerLong_Callback)</td><td>200</td></tr><tr><td colspan="6"></td></tr><tr><td>Queues</td><td>Name</td><td>Messages</td><td>Buffer Address</td><td>Buffer Size</td><td>Waiting Tasks</td></tr><tr><td>0x20001334</td><td>Queue 0</td><td>0</td><td>0x20001368</td><td>96</td><td>0x20000B44 (Background Task 4)</td></tr><tr><td colspan="6"></td></tr><tr><td colspan="2">System Information</td><td colspan="4">Value</td></tr><tr><td colspan="2">System Status</td><td colspan="4">O.K.</td></tr><tr><td colspan="2">System Time</td><td colspan="4">590</td></tr><tr><td colspan="2">Current Task</td><td colspan="4">0x2000051C (LP Task)</td></tr><tr><td colspan="2">Active Task</td><td colspan="4">0x2000051C (LP Task)</td></tr><tr><td colspan="2">embOS Build</td><td colspan="4">Debug + Profiling (DP)</td></tr><tr><td colspan="2">embOS Version</td><td colspan="4">5.02a</td></tr></table>


RTOS window showing multiple RTOS informational views.


Users − or rather RTOS plugin code − may add multiple tables to the RTOS Window, allowing the display of multiple types of RTOS information and resources. For example, a task list may be shown in one table and a semaphore list in another. Section RTOS Awareness Plugin on page 237 describes the programming possibilities of the RTOS Window in detail. 

RTOS informational views are laid out vertically within the RTOS Window’s display area and can be resized freely. 

# 4.18.3 Task Context Activation

By activating a table row of the task list, the register set of the corresponding task is made the active execution context of the debugger. What this means is that: 

• the Registers Window will show the values of the core registers at the time the task was interrupted or suspended. 

• the Call Stack Window will show the function calling hierarchy at the execution point of the task. 

• the Local Data Window will show the local variables and parameters at the execution point of the task. 

# Identifying the Active Task

The active task can be identified by the arrow icon displayed at the left side of its table row. 

# 4.18.4 Context Menu

# Refresh

Refreshes all RTOS informational views currently visible. 

# Reload Plugin

Reloads the JavaScript RTOS plugin. This action must be triggered in order for changes to the script file to take effect. 

# Edit Plugin

Opens the JavaScript RTOS plugin within the Source Viewer, where it can be edited. 

# Export

Opens a file dialog that enables users to export the table content to a CSV file. This action can also be executed from the project script using command Window.Export. 

Since the RTOS window contains multiple views, each consisting of a table with a dedicated layout, the CSV file contains multiple tables. Each table is marked with the name of the view preceeded by a “#” character before the table header line. 

Only those views that are currently visible in the RTOS window are exported. 

# Views

The context menu of the RTOS Window shows an entry for each RTOS informational view. By toggling an item, the affiliated view is shown or hidden. 

<table><tr><td></td><td>Refresh</td></tr><tr><td></td><td>Reload Plugin</td></tr><tr><td></td><td>Edit Plugin</td></tr><tr><td></td><td>Export...</td></tr><tr><td></td><td>Event Objects</td></tr><tr><td></td><td>Mailboxes</td></tr><tr><td></td><td>Memory Pools</td></tr><tr><td></td><td>Mutexes</td></tr><tr><td></td><td>Queues</td></tr><tr><td></td><td>Readers-Writer Lock</td></tr><tr><td></td><td>Semaphores</td></tr><tr><td></td><td>System Information</td></tr><tr><td>√</td><td>Task List</td></tr><tr><td></td><td>Timers</td></tr><tr><td></td><td>Watchdogs</td></tr></table>

# 4.18.5 Available RTOS Plugins

<table><tr><td>RTOS</td><td>File Name</td></tr><tr><td>ChibiOS</td><td>ChibiOSPlugin.js</td></tr><tr><td>embOS</td><td>embOSPlugin.js</td></tr><tr><td>embOS Ultra</td><td>embOSUltraPlugin.js</td></tr><tr><td>FreeRTOS for Cortex-A</td><td>FreeRTOSPlugin_Cortex-A.js</td></tr><tr><td>FreeRTOS for Cortex-M</td><td>FreeRTOSPlugin_Cortex-M.js</td></tr><tr><td>FreeRTOS for Legacy-ARM</td><td>FreeRTOSPlugin_ARM.js</td></tr><tr><td>FreeRTOS for RISC-V</td><td>FreeRTOSPlugin_RISC-V.js</td></tr><tr><td>NuttX</td><td>NuttXPlugin.js</td></tr><tr><td>ThreadX</td><td>ThreadXPlugin.js</td></tr><tr><td>Zephyr</td><td>ZephyrPlugin.js</td></tr></table>

Following plugins are not maintained anymore and are left over for compatibility. They are subject to be removed in a future Ozone release. 

FreeRTOSPlugin_CA9.js 

FreeRTOSPlugin_CM0.js 

FreeRTOSPlugin_CM3.js 

FreeRTOSPlugin_CM4.js 

FreeRTOSPlugin_CM7.js 

A programming guide for RTOS plugins is provided by section RTOS Awareness Plugin on page 237. 

# 4.19 Source Files Window

Ozone’s Source Files Window lists the source files that were used to generate the debuggee. 

<table><tr><td colspan="5">Source Files</td></tr><tr><td>File</td><td>Status</td><td>Size</td><td>#Insts</td><td>Path</td></tr><tr><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td></tr><tr><td>SEGGER.h</td><td>included</td><td></td><td></td><td>C:/Examples/Testsuites/SEGGER_Ozone_embOS_Plugin.</td></tr><tr><td>SEGGER_SYSVIEW.h</td><td>included</td><td></td><td></td><td>C:/Examples/Testsuits/SEGGER_Ozone_embOS_Plugin.</td></tr><tr><td>stdarg.h</td><td>included</td><td></td><td></td><td>C:/Program Files/SEGGER/SEGGER Embedded Studio for</td></tr><tr><td>stdint.h</td><td>included</td><td></td><td></td><td>C:/Program Files/SEGGER/SEGGER Embedded Studio for</td></tr><tr><td>STM32F41x_Vectors.s</td><td>compiled</td><td>16</td><td>8</td><td>C:/Examples/Testsuits/SEGGER_Ozone_embOS_Plugin.</td></tr><tr><td>stm32f4xx.h</td><td>included</td><td></td><td></td><td>C:/Examples/Testsuits/SEGGER_Ozone_embOS_Plugin.</td></tr><tr><td>STM32F4xx_Startup.s</td><td>compiled</td><td>28</td><td>7</td><td>C:/Examples/Testsuits/SEGGER_Ozone_embOS_Plugin.</td></tr><tr><td>string.h</td><td>included</td><td></td><td></td><td>C:/Program Files/SEGGER/SEGGER Embedded Studio for</td></tr><tr><td>system_stm32f4xx.c</td><td>compiled</td><td>240</td><td>97</td><td>C:/Examples/Testsuits/SEGGER_Ozone_embOS_Plugin.</td></tr><tr><td>system_stm32f4xx.h</td><td>included</td><td></td><td></td><td>C:/Examples/Testsuits/SEGGER_Ozone_embOS_Plugin.</td></tr><tr><td>thumb_crt0.s</td><td>compiled</td><td>346</td><td>97</td><td>C:/Examples/Testsuits/SEGGER_Ozone_embOS_Plugin.</td></tr><tr><td>crossworks.h</td><td>included</td><td></td><td></td><td>c:/Tool/C/Segger/SES_V334/include/_crossworks.h</td></tr><tr><td>OS_ARMv7M_ISRCheckPr</td><td>external</td><td></td><td></td><td>C:/Work/embOS/embOS_CortexM_ES/CPU/OSSrcCPU/C</td></tr><tr><td>OS_EventObject.c</td><td>external</td><td></td><td></td><td>C:/Work/embOS/embOS_CortexM_ES/GenOSSrc/OS_EV</td></tr><tr><td>OS_Global.c</td><td>external</td><td></td><td></td><td>C:/Work/embOS/embOS_CortexM_ES/GenOSSrc/OS_Glo</td></tr><tr><td>OS_Info.c</td><td>external</td><td></td><td></td><td>C:/Work/embOS/embOS_CortexM_ES/GenOSSrc/OS_In</td></tr></table>

# 4.19.1 Source File Information

The Source Files Window displays the following information about source files: 

# File

Filename. An icon preceding the filename indicates the file status. 

# Status

Indicates how the compiler used the source file to generate the debuggee. A source file that contains program code is displayed as a “compiled” file. A source file that was used to extract type definitions is displayed as an “included” file. 

# Size

Byte size of the program machine code encompassed by the source file. 

# #Insts

The number of instructions encompassed by the source file. 

# Note

Instruction-level information may not be accessible to Ozone before debug session startup completion (see Startup Completion Point on page 188). Ozone will display a warning sign next to table values which may be unavailable due to this reason. 

# Path

File system path of the source file. 

# 4.19.2 Unresolved Source Files

A source file that the debugger could not locate on the file system is indicated by a warning sign within the Source Files Window. Ozone supplies users with multiple options to locate missing source files (see Locating Missing Source Files on page 207). The user may also edit and correct file paths directly within the Source Files Window. 

# 4.19.3 Context Menu

The context menu of the Source Files Window adapts to the selected file. 

# Show Source

Opens the selected file in the Source Viewer (see Source Viewer on page 156). The same can be achieved by double-clicking on the file. 

# Locate File

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0084_Locate_File_3405458c.jpg)


Opens a file dialog that lets users locate the 

selected file on the file system. This context menu is displayed when the selected source file is missing. 

# Select In File Explorer

Selects the file within the default file explorer of the operating system. 

# Filter Bar / Total Value Bar

Toggles the named table header bar. 

# Export

Opens a file dialog that enables users to export the table content to a CSV file. This action can also be executed from the project script using command Window.Export. 

# 4.19.4 Table Window

The Source Files Window shares multiple features with other table-based debug information windows (see Table Windows on page 58). 

# 4.20 Source Viewer

The Source Code Viewer (or Source Viewer for short) enables users to observe program execution on the source-code level, set source breakpoints and perform quick adjustment of the program code. Individual source code lines can be expanded to reveal the affiliated assembly code instructions. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0085_4.20_Source_Viewer_e90f545d.jpg)


# 4.20.1 Supported File Types

The Source Viewer is able to display text documents of any file extension. Syntax highlighting is limited to the following file types: 

• C source code files: *.c, *.cpp, *.h, *.hpp, *.cc 

• Assembly code files: *.s, *.asm, *.arm 

# 4.20.2 Execution Counters

Within a switchable sidebar on the left, the Source Viewer may display the execution counts of individual source lines and instructions (see Code Execution Counters on page 55). 

# 4.20.3 Opening and Closing Documents

Documents can be opened via the file dialog (see File Menu on page 45) or using commands File.Open and File.Close (see File Actions on page 292). 

# 4.20.4 Editing Documents

Ozone’s Source Viewer provides all standard text editing capabilities and keyboard shortcuts. Please refer to section Key Bindings on page 130 for an overview of the key bindings available for editing documents. It is advised to recompile the program following source code modifications as source-level debug information may otherwise be impaired. 

# 4.20.5 Document Tab Bar

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0086_4.20.5_Document_Tab_Bar_218e16be.jpg)


The document tab bar hosts a tab for each source code document that has been opened in the Source Viewer. The tab of the visible (or active) document is highlighted. Users can switch the active document by clicking on its tab or by selecting it from the tab bar’s dropdown button. The drop-down button is located on the right side of the tab bar. 

# 4.20.5.1 Tab Bar Context Menu

The tab bar’s context menu hosts actions that can be used to close documents, to select the active document within the operating system’s file explorer, and to reload the active document from disk. 

# 4.20.5.2 Tab Selection Widget

Shortcut Ctrl+Tab brings up the Source Viewer’s document tab selection widget. This widget facilitates the activation of document tabs. While the tab selection widget is visible, hotkeys Ctrl +Tab and Ctrl+Shift+Tab can be pressed to select the next or previous document tab, respectively. When the control key is released, the selected document is activated. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0087_4.20.5.2_Tab_Selection_Widget_5bf4fa0a.jpg)


# 4.20.6 Document Header Bar

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0088_4.20.6_Document_Header_Bar_2066f8e9.jpg)


The document header bar provides users with the ability to quickly navigate to a particular function within the active document. The header bar hosts two drop-down lists. The dropdown list on the left side contains all function scopes (namespaces or classes) present within the active document. The drop-down list on the right side lists all functions that are contained within the selected scope. When a function is selected, the corresponding source line is highlighted and scrolled into view. 

# 4.20.7 Symbol Tooltips

By hovering the mouse cursor over a variable, the variable’s value is displayed in a tooltip. Please note that this feature only works for local variables when the function that contains the local variable is the active function of the Local Data Window. A function can be activated by selecting it within the Call Stack Window. 

# 4.20.8 Expression Tooltips

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0089_4.20.8_Expression_Tooltips_0283ef10.jpg)


When text is selected within the Source Viewer, it is evaluated as an expression and the result is displayed in a tooltip (see Working With Expressions on page 205). 

# 4.20.9 Expandable Source Lines

Each text line of the active source code document that contains executable code can be expanded or collapsed to reveal or hide the affiliated machine instructions. Each such text line is preceded by an expansion indicator that toggles the line’s expansion state. Furthermore, when the PC Line is expanded, the debugger’s stepping behavior will be the same as if the Disassembly Window was the active code window (see Stepping Expanded Source Code Lines on page 190). 

# 4.20.10 Key Bindings

The table below provides an overview of the Source Viewer’s special-purpose key bindings. 

<table><tr><td>Hotkey</td><td>Description</td></tr><tr><td>Ctrl+Tab</td><td>Selects the next document in the list of open documents.</td></tr><tr><td>Ctrl+Shift+Tab</td><td>Selects the previous document in the list of open documents.</td></tr><tr><td>Ctrl+Plus</td><td>Expands the current line.</td></tr><tr><td>Ctrl+Minus</td><td>Collapses the current line.</td></tr><tr><td>Alt+Plus</td><td>Expands all lines within the current document.</td></tr><tr><td>Alt+Minus</td><td>Collapses all lines within the current document.</td></tr><tr><td>Alt+Left</td><td>Shows the previous location in the text cursor history.</td></tr><tr><td>Alt+Right</td><td>Shows the next location in the text cursor history.</td></tr><tr><td>Ctrl+Wheel</td><td>Adjusts the font size.</td></tr><tr><td>F3</td><td>Finds the next occurrence of the current search string.</td></tr><tr><td>Ctrl+F3</td><td>Finds the next occurrence of the word under the cursor.</td></tr></table>

Next to these keyboard shortcuts, the source viewer also supports the standard hotkeys provided by debug windows (see Standard Shortcuts on page 52) and code windows {see Text Cursor Navigation Shortcuts on page 56}. 

# 4.20.11 Syntax Highlighting

The Source Viewer applies syntax highlighting to source code. The syntax highlighting colors can be adjusted via command Edit.Color (see Edit.Color on page 309) or via the User Preference Dialog (see User Preference Dialog on page 86). 

# 4.20.12 Source Line Numbers

The display of source line numbers can be toggled by executing command Edit.Preference using parameter PREF_SHOW_LINE_NUMBERS (see Edit.Preference on page 308) or via the User Preference Dialog (see User Preference Dialog on page 86). 

# 4.20.13 Context Menu

The Source Viewer’s context menu provides the following actions: 

# Set / Clear / Edit Breakpoint

Sets, clears or edits a breakpoint on the selected source code line. 

# Break On Change

Sets a data breakpoint on the variable under the cursor. The breakpoint is triggered when the variable’s value changes. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0090_Break_On_Change_1fa9a7b3.jpg)


# Set Tracepoint (Start/Stop)

Sets a tracepoint on the selected source code line (see Tracepoints on page 212). 

# Set Next Statement

Sets the PC to the first machine instruction of the selected source code line. Any code between the current PC and the selected instruction will be skipped, i.e. will not be executed. 

# Run To Cursor

Advances program execution to the current cursor position. All code between the current PC and the cursor position is executed. 

# Show Value in Source

Displays the source code declaration location of the symbol pointed to within the Source Viewer. Only shown for pointer-type variables. 

# Show Value in Disassembly

Displays the disassembly location of the symbol pointed to within the Disassembly Window. Only shown for pointer-type variables. 

# Show Value in Data

Displays the memory location of the symbol pointed to within the Memory Window. Only shown for pointer-type variables. 

# Show Definition

Jumps to the source code definition location of the symbol under the cursor. 

# Show Declaration

Jumps to the source code declaration location of the symbol under the cursor. 

# Show Disassembly

Displays the first machine instruction of the selected source code line in the Disassembly Window (see Disassembly Window on page 117). 

# Show Data

Displays the data location of the symbol under the cursor within the Memory Window (see Memory Window on page 135). 

# Show Call Graph

Displays the call graph of the function under the cursor within the Call Graph Window (see Call Graph Window on page 99). 

# Show in Memory Map

Shows the symbol under the cursor within the Memory Usage Window (see Memory Usage Window on page 139). Call Graph Window (see Call Graph Window on page 99). 

# Watch

Adds the expression under the cursor to the Watched Data Window (see Watched Data Window on page 176). 

# Quick Watch

Shows the expression under the cursor within the Quick Watch Dialog (see Quick Watch Dialog on page 94). 

# Graph

Adds the expression under the cursor to the Data Sampling Window (see Data Sampling Window on page 114). 

# Goto PC

Displays the PC line. If the source code document containing the PC line is not open or visible, it is opened and brought to the front. 

# Goto Line

Scrolls the active document to the line number obtained from an input dialog. 

# Find

Opens the Quick Find Widget with the word under the cursor (see Quick Find Widget on page 92). 

# Find In Trace

Opens the Find In Trace Dialog with the word under the cursor (see Find In Trace Dialog on page 73). 

# Expand / Collapse All

Expands or Collapses all expandable lines within the current document. 

# Cut/Copy/Paste

Standard text editor actions. 

# Line Numbers

Displays a submenu that enables users to specify the line numbering frequency. 

# Execution Counters

Toggles the display of Code Execution Counters (see Code Execution Counters on page 55). 

# Instruction Encodings

Toggles the display of instruction encodings within inline assembly code. 

# Pseudo Instructions

Enables or disables pseudo-instruction display. 

# Export

Opens a file dialog that enables users to export the content of the current source window, including side bar information, to a CSV file. This action can also be executed from the project script using command Window.Export. 

# 4.20.14 Font

The Source Viewer’s font can be adjusted by executing command Edit.Font (see Edit.Font on page 310) or via the User Preference Dialog (see User Preference Dialog on page 86). 

# Quick Adjustment of the Font Size

The font size can be quick-adjusted by scrolling the mouse wheel while holding down the control key. This action will also bring up the font size selection widget shown to the right. The font size selection widget provides additional controls that facilitate font resizing. It can be used to save the selected font size session-persistently and to reset the font size to the last saved value. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0091_Quick_Adjustment_of_the_Font_Size_031e8e8e.jpg)


# 4.20.15 Code Window

The Source Viewer shares multiple features with Ozone’s second code window, the Disassembly Window. Refer to Code Windows on page 53 for a shared description of these windows. 

# 4.20.16 Source Viewer Preferences

Section Source Viewer Settings on page 89 lists all user preference settings pertaining to the source viewer. 

# 4.21 Terminal Window

Ozone’s Terminal Window provides text transmission of textual information from and to the debuggee. Text output generated by the debugee is displayed in the terminal window. 

Non-printable control characters are either removed or transformed into octal C-stringsequences. ANSI escape sequences carrying color information are supported. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0092_4.21_Terminal_Window_197d802e.jpg)


# 4.21.1 Supported IO Techniques

The Terminal Window supports three communication techniques for transmission of textual data from the debugger to the debuggee and vice versa that are described in Terminal IO on page 200. 

# 4.21.2 Terminal Input

A debuggee may request user input via the Semihosting or RTT technique. RTT input requests are answered over the terminal prompt, while Semihosting input requests can be answered over the terminal prompt or alternatively over a popup dialog. 

This common debugging technique enables users to manipulate the program state at application-defined execution points and to observe the resulting runtime behavior. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0093_4.21.2_Terminal_Input_02766089.jpg)


# 4.21.2.1 Terminal Prompt

The Terminal Window’s input text box is used to respond to user input requests via RTT. or semihosting. The terminal prompt is located at the bottom of the Terminal Window. 

# Input Termination

A string-termination character or a line break may be automatically appended to terminal input before the text is sent to the debuggee. Input termination behavior can be adjusted via the context menu or via command Edit.Preference (see Edit.Preference on page 308). 

# Asynchronous Input

Textual data can be send to the debuggee even when there is no pending input request. In this case, the text will be stored at the next free RTT memory buffer location. 

# 4.21.3 Ansi Escape Sequences

ANSI sequences for coloring text are supported. The following features the ANSI standard offers, are supported: 

• Standard color palette for foreground and background. 

High-intensity basic color palette for foreground and background. 

• 8-bit color ID palettes for selecting one of 256 entries from a color palette offering the standard colors, high-intensity colors, grayscale colors and 216 8-bit colors 

• 24-bit RGB-values for true color usage for foreground and background 

• Bold formatting leads to high-intensity foreground color when using the standard color palette. 

• Underline formatting leads to high-intensity background color when using the standard color palette. 

An ANSI escape sequence has the format 

```txt
<esc>"[ "<parameter 1>[ "; "<parameter 2>[ ... "; "<parameter n>]]"m". 
```

The sequence “<esc>[93;48;5;21m” will display subsequent text in bright yellow color on blue background. 

The following table describes the parameter values supported by Ozone: 

<table><tr><td>Parameter</td><td>Description</td></tr><tr><td>30 - 37</td><td>Set foreground color in one of the standard colors.</td></tr><tr><td>90 - 97</td><td>Set foreground color in one of the standard high-intensity colors.</td></tr><tr><td>40 - 47</td><td>Set background color in one of the standard colors.</td></tr><tr><td>100 - 107</td><td>Set background color in one of the standard high-intensity colors.</td></tr><tr><td>38;5</td><td>Set foreground color via Color ID.</td></tr><tr><td>48;5</td><td>Set background color via Color ID.</td></tr><tr><td>38;2</td><td>Set foreground color via RGB value.</td></tr><tr><td>48;2</td><td>Set background color via RGB value.</td></tr><tr><td>1</td><td>Set foreground to bold mode, which makes the foreground color bright.</td></tr><tr><td>4</td><td>Set underline mode, background color set to high-intensity.</td></tr><tr><td>24</td><td>Reset the underline mode, background set to normal intensity.</td></tr><tr><td>0</td><td>Reset, set default colors for foreground and background.</td></tr></table>

Other features the ANSI standard offers are not supported. 

# 4.21.4 Logging

In addition to displaying the data received from the debugee in the terminal window, Ozone can write the information into a log file. Logging can be enabled and the name of the log file can be specified by means of the command Project.SetTerminalLogFile. 

# 4.21.5 Control Character Handling

The terminal window’s handling of non-printable control characters can be controlled via the preference PREF_TERMINAL_NO_CONTROL_CHARS. This allows to either suppress the display of such control characters or transform it into an octal sequence as found in a C-string. 

# 4.21.6 Terminal Window Limit

The amount of data displayed in the terminal window can be limited. For that purpose there is the preference PREF_TERMINAL_DATA_LIMIT which specifies the amount of data up to which the terminal window will accept incoming data. Once that limit is reached, a message is displayed in the console window and additional incoming data is rejected. 

# 4.21.7 Context Menu

The Terminal Window’s context menu provides the following actions: 

# Copy

Copies the selected text to the clipboard. 

# Select All

Selects all text lines. 

# Clear

Clears the Terminal Window. 

# Clear On Reset

When checked, the window’s text area is cleared following each program reset. 

# Capture RTT

Indicates whether the Terminal Window captures text messages that are output by the debuggee via SEG-GER’s RTT technique. 

# Capture SWO

Indicates whether the Terminal Window captures text messages that are output by the debuggee via the SWO interface. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0094_Capture_SWO_4154753c.jpg)


# Zero-Terminate Input

Indicates if a string termination character (\0) is appended to user input before the input is sent to the debuggee. 

# Echo Input

When checked, each terminal input is appended to the terminal window’s text area. 

# End Of Line Input

Specifies the type of line break to be appended to terminal input before the input is send to the debuggee (see Newline Formats on page 269). 

# Semihosting Settings

Opens the Semihosting Settings Dialog (see Semihosting Settings Dialog on page 82). 

# Export

Opens a file dialog that enables users to export the window content to a CSV file. This action can also be executed from the project script using command Window.Export. 

# 4.21.8 Terminal Window Preferences

Section Terminal Window Settings on page 89 lists all user preference settings pertaining to the Terminal Window. 

# 4.22 Timeline Window

Ozone’s timeline window visualizes the supported trace and data sampling channels in a combined signal plot. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0095_4.22_Timeline_Window_746acd28.jpg)


# 4.22.1 Overview

The timeline provides multiple interactive features that allow users to quickly understand the time course of the displayed data both on a broad and on a narrow time scale. 

The timeline is subdivided into 3 data panes: 

<table><tr><td>Position</td><td>Pane</td><td>Description</td></tr><tr><td>Top</td><td>Data</td><td>Displays the graphs of recorded variables and expressions</td></tr><tr><td>Middle</td><td>Power</td><td>Displays the target&#x27;s power consumption</td></tr><tr><td>Bottom</td><td>Code</td><td>Displays the course of the program&#x27;s call stack</td></tr></table>

The visibility of each pane can be toggled via the toolbar or the context menu. 

All data panes share a common time axis, or timescale. This enables users to e.g: 

compare the target’s power consumption against code execution 

• observe selected data state at a particular program execution point 

In the title figure, the debuggee switched 3 LED’s on and off in short succession. Traced variable NumLEDs was incremented or decremented each time an LED was switched on or off. As can be seen, the target’s power consumption is directly proportional to the number of active LEDs. The code pane shows multiple call stack transitions (shown as spikes). Zooming into one of the call stack transitions presents the following view: 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0096_4.22.1_Overview_4a3234f1.jpg)


Timeline plot after zooming in 

confirming that each call stack transition corresponds to the toggling of an LED. 

# Instruction Ticks

The vertical ticks displayed in the figure above mark instruction boundaries. The instruction ticks help to understand relative instruction execution durations, for example the execution time difference of a load/store and an ALU instruction. 

# 4.22.2 Navigating the Window with the Mouse

Navigating the window with the mouse is quite intuitive: 

• Moving the mouse will move the Hover Cursor. 

• A single left mouse click will position the Sample Cursor. 

• Dragging the mouse will pan the selected pane vertically and all panes horizontally. 

Spinning the scroll wheel will perform the action specified in the preferences: pan horizontally, pan vertically, zoom horizontally, zoom vertically, or no action. Horizontal actions are performed on all panes, vertical actions only on the pane under the mouse cursor. 

Spinning the scroll wheel while [ctrl] is pressed will zoom the pane under the mouse cursor horizontally. 

Spinning the scroll wheel while [shift] is pressed will zoom the pane under the mouse cursor vertically. 

• Tilting the scroll wheel (or using the horizontal scroll wheel) will pan horizontally. 

# 4.22.3 Hardware Requirements

The timeline window has individual hardware requirements for each of the 3 data panes: 

<table><tr><td>Pane</td><td>Hardware Requirements</td></tr><tr><td>Data</td><td>Same as Data Sampling Window on page 114.</td></tr><tr><td>Power</td><td>Same as Power Sampling Window on page 145.</td></tr><tr><td>Code</td><td>Same as Instruction Trace Window on page 128.</td></tr></table>

In case your target does not satisfy all of the above hardware requirements, you may still want to check out all capabilities of the Timeline Window using SEGGER’s Cortex-M trace reference board. 

# 4.22.4 Setup

The timeline window is setup using project settings. Each data pane has an individual configuration requirement, as explained by this section. 

# Data

The list of traced expressions is setup using the Data Sampling Window on page 114. The data sampling rate is configured in any of the ways described in section Sampling Frequency on page 145. A data sampling rate of 0 disables data trace. 

# Power

The power sampling rate is configured in any of the ways described in section Sampling Frequency on page 145. A power sampling rate of 0 disables power trace. 

# Code

In order to obtain a consistent output when debugging multi-threaded applications, either: 

• an RTOS-awareness plugin must have been loaded (see Project.SetOSPlugin on page 343) or 

information about program code that performs a task switch must have been supplied (see OS.AddContextSwitchSymbol on page 366). 

For applications that include custom instructions, additionally: 

• a disassembly support plugin must have been loaded (see Project.SetDisassemblyPlugin on page 343). 

# 4.22.5 Code Pane

This section describes details of the code pane. 

# Call Frames

Each horizontal bar of the code pane represents a function invocation, or call frame. The left and right boundaries of a call frame denote the points in time when the program entered and exited the called function. 

# Exception Frames

An exception handler or interrupt service routine frame is painted with rounded corners and a deeper color saturation level (compare with SysTick_Handler in the figure below). 

The information whether a function is an interrupt service routine or not is determined by a heuristic from the ELF file. Sometimes this heuristic cannot retrieve the correct results, leading to an unexpected display in the code pane. In such a case the exact location and size of the vector table can be specified by means of the system variables VAR_VEC-TORTABLE_ADDR and VAR_VECTORTABLE_SIZE. 

# Frame Tooltips

When the mouse cursor hovers over a call frame of the timeline plot, a tooltip pops up that informs about frame properties such as the number of encompassed instructions. 

# Task Context Highlighting

Instruction blocks that were executed by different threads of the target application are distinguishable through the window background color. The task context highlighting feature requires an OS-awareness-plugin to have been set (see RTOS Awareness Plugin on page 237). 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0097_Task_Context_Highlighting_8fbd24d4.jpg)



Task context highlighting within the Timeline Window.


# 4.22.6 Sample Cursor

The sample cursor marks the program execution point that is currently set within the PC aware debug information windows. This enables users to get a complete view of the program execution context for any position of the timeline plot. Conversely, changing the selection within one of the PC-aware debug windows also causes the sample cursor to adjust. 

The default color used for execution point highlighting is yellow and can be adjusted via command Edit.Color (see Edit.Color on page 309) or via the User Preference Dialog (see User Preference Dialog on page 86). 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0098_4.22.6_Sample_Cursor_0cebc7d8.jpg)



The sample cursor is synchronized with Ozone’s execution point aware debug windows.


# 4.22.6.1 Positioning the Sample Cursor

The sample cursor can be positioned by single click, drag & drop or the keys shown in the table below. In this table, “sample” refers to the data sample or instruction of the pane which has the input focus. 

<table><tr><td>Key</td><td>Description</td></tr><tr><td>Left/Right</td><td>Moves the sample cursor 1/5 grid spacing left or right</td></tr><tr><td>Shift + Left/Right</td><td>Moves the sample cursor 1 grid spacing left or right</td></tr><tr><td>Up/Dn</td><td>Moves the sample cursor to the previous/next sample</td></tr><tr><td>Page Up</td><td>Moves the sample cursor 1 page left</td></tr><tr><td>Page Down</td><td>Moves the sample cursor 1 page right</td></tr><tr><td>Home</td><td>Moves the sample cursor to the least recent sample</td></tr><tr><td>End</td><td>Moves the sample cursor to the most recent sample</td></tr></table>

# 4.22.6.2 Pinning the Sample Cursor

The sample cursor can be pinned to a fixed window position via context menu entry “Cursor”. When pinned to the window, the sample cursor will always stay visible regardless of any view modification. 

# 4.22.7 Hover Cursor

The hover cursor is a vertical line displayed below the mouse cursor that follows the movements of the mouse. At the intersection point of the hover cursor with each graph, a value box is displayed that indicates the graph’s signal value at that position. The figure below and the title figure give examples for the hover cursor. 

# 4.22.8 Time Reference Points

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0099_4.22.8_Time_Reference_Points_351cc364.jpg)


To ease the measurement of time distances, the context menu provides an option to toggle a time reference at the position of the sample cursor. For each time reference, an additional label will be displayed next to the hover cursor that shows the time distance between the hover cursor and the time reference. 

# 4.22.9 Graph Legends

Each data pane provides a graph legend with a context menu: 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0100_4.22.9_Graph_Legends_a053f058.jpg)


![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0101_4.22.9_Graph_Legends_2dbaa017.jpg)


The graph legend enables users to: 

show or hide individual graphs 

assign colors to graphs 

assign a vertical scale factor to graphs 

A graph legend can be freely moved within a pane. 

# 4.22.10 Toolbar

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0102_4.22.10_Toolbar_d12b9b55.jpg)


The toolbar of the timeline window has the following layout, from left to right: 

• 3 buttons to toggle the display of the 3 data panes. 

a drop-down box which sets the debug event upon which timeline data is cleared (see Clear Event on page 173). 

• a drop-down box sets the time resolution of the timeline to discrete levels. 

• a slider which sets the time resolution of the timeline to continuous levels. 

The time resolution drop-down provides two special options: 

continuous: the time resolution is selected via the zoom slider. 

• data fit: the time resolution adapts to the data in order to fit all data into view. 

If the toolbar is not shown it can be made visible via the context menu. 

# 4.22.11 Context Menu

The panes of the timeline window provide individual context menus. The illustration below depicts the context menu of the code and power panes. The context menu of the data pane is identical to that of the power pane, with the exception of entries Show Average, Show Time Average and Show Names at Cursor. 

<table><tr><td>Fit Width</td><td>Ctrl+I</td><td>Fit Width</td><td>Ctrl+I</td></tr><tr><td>Fit Height</td><td>Ctrl+E</td><td>Fit Height</td><td>Ctrl+E</td></tr><tr><td>Go To Cursor</td><td>Ctrl+C</td><td>Go To Cursor</td><td>Ctrl+C</td></tr><tr><td>Go To Reference</td><td></td><td>Go To Reference</td><td></td></tr><tr><td>Go To Time...</td><td>Ctrl+G</td><td>Go To Time...</td><td>Ctrl+G</td></tr><tr><td>← Go To Start of HardFault_Handler</td><td>Ctrl+Left</td><td>Cursor</td><td>►</td></tr><tr><td>→ Go To End of HardFault_Handler</td><td>Ctrl+Right</td><td>Sampling Frequency</td><td>►</td></tr><tr><td>← Go To Previous execution of HardFault_Handler</td><td>Ctrl+Shift+Left</td><td>Time Scale</td><td>►</td></tr><tr><td>→ Go To Next execution of HardFault_Handler</td><td>Ctrl+Shift+Right</td><td>Clear Event</td><td>►</td></tr><tr><td>← Go To Previous function on level</td><td>Ctrl+Home</td><td>Show Average</td><td>►</td></tr><tr><td>→ Go To Next function on level</td><td>Ctrl+End</td><td>Show Time Average</td><td>►</td></tr><tr><td>Cursor</td><td></td><td>Toggle Reference</td><td>R</td></tr><tr><td>Time Scale</td><td></td><td>Clear All References</td><td></td></tr><tr><td>Clear Event</td><td></td><td>Set Offset To Code</td><td></td></tr><tr><td>Timestamps</td><td></td><td>Set Y-Axis Range...</td><td></td></tr><tr><td>Toggle Reference</td><td>R</td><td>Open Sampling Window</td><td></td></tr><tr><td>Clear All References</td><td></td><td>Reset Data</td><td></td></tr><tr><td>Open Instruction Trace Window</td><td></td><td>Auto Fit Height</td><td>Ctrl+A</td></tr><tr><td>Reset Data</td><td></td><td>Draw Points</td><td></td></tr><tr><td>Auto Fit Height</td><td>Ctrl+A</td><td>Uniform Sample Spacing</td><td></td></tr><tr><td>Auto Scroll</td><td></td><td>Auto Scroll</td><td></td></tr><tr><td>Data</td><td></td><td>Data</td><td></td></tr><tr><td>Power</td><td></td><td>Power</td><td></td></tr><tr><td>Code</td><td></td><td>Code</td><td></td></tr><tr><td>Legend</td><td></td><td>Legend</td><td></td></tr><tr><td>Toolbar</td><td></td><td>Toolbar</td><td></td></tr></table>

Context menus of the code pane (left) and power pane (right). 

# Common Actions

Context menu actions provided by all panes: 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Fit Width</td><td>Fits the selected data horizontally into view. When there is no selection, fits all data of the focused pane into view</td></tr><tr><td>Fit Height</td><td>Fits the selected data vertically into view. When there is no selection, fits all visible data of the focused pane into view</td></tr><tr><td>Go To Cursor</td><td>Scrolls the sample cursor into view</td></tr><tr><td>Go To Reference</td><td>Scrolls to the time reference nearest to the sample cursor</td></tr><tr><td>Go To Time</td><td>Shows an input dialog and scrolls to input plot position</td></tr><tr><td>Cursor</td><td>Pins the sample cursor at a fixed window position</td></tr><tr><td>Time Scale</td><td>Sets the time resolution of the timeline plot</td></tr><tr><td>Toggle Reference</td><td>Sets or clears a time reference at the sample cursor position</td></tr><tr><td>Clear All References</td><td>Removes all time references</td></tr><tr><td>Open Data Window</td><td>Opens the data sampling window affiliated with the pane</td></tr><tr><td>Reset Data</td><td>Resets the session's trace and sampling data and thereby all timeline panes.</td></tr><tr><td>Auto Fit Height</td><td>When checked, the zoom factor of the y-axis auto-adjusts to data in order to provide integer-valued grid labels. When unchecked, the zoom factor of the y-axis remains unchanged.</td></tr><tr><td>Data</td><td>Toggles the data pane</td></tr><tr><td>Power</td><td>Toggles the power pane</td></tr><tr><td>Code</td><td>Toggles the code pane</td></tr><tr><td>Legend</td><td>Toggles the pane's graph legend</td></tr><tr><td>Toolbar</td><td>Toggles the toolbar</td></tr></table>

# Sampling Pane Actions

Context menu actions provided by the data and power panes: 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Sampling Frequency</td><td>Sets the data sampling frequency. Entry “Off” (0) disables data sampling.</td></tr><tr><td>Set Offset To Code</td><td>Starts operation Set Offset To Code (see Set Offset To Code on page 173)</td></tr><tr><td>Draw Points</td><td>Displays sampling data as a point cloud instead of graphs</td></tr><tr><td>Uniform Sample Spacing</td><td>When checked, sample timestamps are computed by Ozone based on the sampling frequency. When unchecked, Ozone uses the sample timestamps provided by J-Link.</td></tr></table>

# Data Pane Actions

Context menu actions exclusive to the data pane: 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Show Names at Cursor</td><td>When checked, displays the expression or variable name together with the value in the boxes close to the hover cursor.</td></tr></table>

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0103_Context_menu_actions_exclusive_to_the_data_pane_7e4ab178.jpg)


# Power Pane Actions

Context menu actions exclusive to the power pane: 

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Show Average</td><td>Selects the sample width of the running-average filter used to compute the filtered power graph. The filtered power graph is displayed along with to the power graph within the power pane. A sample width of 0 disables the display of the filtered power graph.</td></tr><tr><td>Show Time Average</td><td>Selects the time range used to compute the average power value. The average power value is displayed within the data legend of the power pane. It is taken at the position of the hover cursor or the most recent data sample, when the hover cursor is not visible.</td></tr></table>

# Code Pane Actions

<table><tr><td>Action</td><td>Description</td></tr><tr><td>Set Breakpoint</td><td>Sets/clears a breakpoint on the function of the selected frame</td></tr><tr><td>Go To Start/End of</td><td>Sets the sample cursor on to the start/end of the selected frame</td></tr><tr><td>Go To Next/Previous execution of</td><td>Sets the sample cursor on to the next/previous execution of the selected frame</td></tr><tr><td>Go To Next/Previous function on level</td><td>Sets the sample cursor on to the next/previous function on the selected stack level</td></tr><tr><td>Time Stamps</td><td>Selects the time unit to use with frame tooltips.</td></tr></table>

# 4.22.12 Settings

The timeline window evaluates the following system variables settings: 

<table><tr><td>System Variable</td><td>Description</td></tr><tr><td>VAR_TRACE_MAX_INST_CNT</td><td>Maximum number of instructions that can be acquired from target and displayed within the code pane</td></tr><tr><td>VAR_TRACE_CORE_CLOCK</td><td>Conversion factor used to convert execution times between CPU cycles and time units</td></tr><tr><td>VAR_VECTORTABLE_ADDR</td><td>Used for identifying interrupt service routines. Not identifying all ISRs or assuming a function for an ISR that is not, may result in inappropriate display of the contents of the code pane.</td></tr><tr><td>VAR_VECTORTABLE_SIZE</td><td>Used for identifying interrupt service routines. Not identifying all ISRs or assuming a function for an ISR that is not, may result in inappropriate display of the contents of the code pane.</td></tr></table>

Section Timeline Window Settings on page 90 lists all user preference settings pertaining to the Timeline Window. 

# 4.22.13 Clear Event

The debug event upon which the session’s trace and sampling data is cleared can be specified via the toolbar, the context menu or command Edit.Preference. The possible values of user preference PREF_TIMELINE_CLEAR_EVENT are listed in section Clear Events on page 271. The clear event takes effect even when the timeline window is not open. In addition, timeline data can also be cleared from the project script using command Timeline.Reset (see Timeline.Reset on page 363). 

# Note

When the timeline is cleared, the data contents of the Instruction Trace Window, Code Profile Window, Data Sampling Window and Power Sampling Window are reset as well. 

# 4.22.14 Set Offset To Code

This feature allows specifying an offset on the time axis to the data and power panes with respect to the code pane. The intention is to change the alignment or fix a potential misalignment in the display of the repsective curves. 

Assume the following state: An application toggles a variable and sets an LED according to the new state of the variable. In the data pane we can see the graph going from 0 to 1 and the power graph also indicates an increase in power consumption caused by the LED now being active. The code that triggers that action is executed shortly beforehand at the cursor position. This can be seen in the subsequent graphic: 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0104_4.22.14_Set_Offset_To_Code_3ff841ea.jpg)


Adding an offset to the data graph’s position on the time axis allows aligning the rising edge with the code that changes the variable and toggles the LED. 

To do so, first set the cursor onto the rising edge in the power pane by clicking onto that rising edge. Once the cursor is in place, open the context menu of the data pane and select “Set Offset to Code”. A 2nd cursor, the offset cursor, will appear and the area between the two cursors will be highlighted. In addition, below the code pane, a text is displayed which shows the available options. 

Move the offset cursor to the respective place in the code pane. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0105_4.22.14_Set_Offset_To_Code_d040ebf6.jpg)


Once the offset cursor is in the correct place, press the [Enter] key. Now the offset will be applied to the data pane and the rising edge will be aligned with the respective code. Please note that the offset is applied only to the data graph since the context menu was opened for the data pane. In order to specify an offset for the power graph please follow the same steps but open the context menu for the power pane. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0106_4.22.14_Set_Offset_To_Code_b2b60847.jpg)


In order to abort the action, please press the [Esc] key. 

For removing the offset from a pane, open the pane’s context menu, select “Set Offset to Code” and press the [Del] key. 

Panning and zooming may be used for setting both the cursor and the offset cursor in order to precisely hit the correct spot in the respective pane. 

# 4.23 Watched Data Window

Ozone’s Watched Data Window tracks the values of C-style expressions that the user chose for explicit observation (see Working With Expressions on page 205). 

<table><tr><td colspan="7">Watched Data</td></tr><tr><td>Expression</td><td>Value</td><td>Location</td><td>Size</td><td>Refresh</td><td>Type</td><td>Scope</td></tr><tr><td>NumLEDs &gt;3</td><td>1</td><td>const</td><td>8</td><td>2 Hz</td><td>long long</td><td></td></tr><tr><td>+ (char*)0x20000000</td><td>2000 0000 &quot;LED</td><td>const</td><td>4</td><td>Off</td><td>char *</td><td></td></tr><tr><td>(_aLEINFO[0].PortPin) != false</td><td>1</td><td>const</td><td>8</td><td>Off</td><td>long long</td><td></td></tr><tr><td>- _aLEINFO</td><td></td><td>2000 0000</td><td>48</td><td>Off</td><td>struct _LE</td><td>BSP.c</td></tr><tr><td>- [0]</td><td></td><td>2000 0000</td><td>16</td><td>Off</td><td>struct _LE</td><td>BSP.c</td></tr><tr><td>PortPin</td><td>2044 454C</td><td>2000 0000</td><td>4</td><td>5 Hz</td><td>int</td><td>BSP.c::_LED_IN</td></tr><tr><td>+ pModeReg</td><td>6F6D 6544</td><td>2000 0004</td><td>4</td><td>Off</td><td>volatile u</td><td>BSP.c::_LED_IN</td></tr><tr><td>+ pReadReg</td><td>0801 1C00</td><td>2000 0008</td><td>4</td><td>Off</td><td>volatile u</td><td>BSP.c::_LED_IN</td></tr><tr><td>+ pSetReg</td><td>0xC0008</td><td>2000 000C</td><td>4</td><td>Off</td><td>volatile u</td><td>BSP.c::_LED_IN</td></tr><tr><td>- [1]</td><td></td><td>2000 0010</td><td>16</td><td>Off</td><td>struct _LE</td><td>BSP.c</td></tr><tr><td>PortPin</td><td>0801 25A4</td><td>2000 0010</td><td>4</td><td>Off</td><td>int</td><td>BSP.c::_LED_IN</td></tr><tr><td>+ pModeReg</td><td>0xC000C</td><td>2000 0014</td><td>4</td><td>Off</td><td>volatile u</td><td>BSP.c::_LED_IN</td></tr><tr><td>+ pReadReg</td><td>0801 2EA4</td><td>2000 0018</td><td>4</td><td>Off</td><td>volatile u</td><td>BSP.c::_LED_IN</td></tr></table>

# 4.23.1 Adding Expressions

An expression can be watched, i.e. added to the Watched Data Window, in any of the following ways: 

• via context menu entry Watch of any symbol window. 

• via command Window.Add (see Window.Add on page 316). 

• via context menu entry “Watch…” that opens an input dialog. 

• by entering an expression into the last table row, which acts as an input field. 

• by dragging a symbol or any other source of text mime data onto the window. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0107_4.23.1_Adding_Expressions_272c02a8.jpg)


The list of expressions can be reordered in any of the following ways: 

• By dragging an expression to a new position 

• By using the “up” and “down” buttons of the toolbar. If the toolbar is not shown it can be made visible via the context menu. 

• By using hotkeys “Ctrl+Up” and “Ctrl+Dn” 

# 4.23.2 Local Variables

The Watched Data Window supports expressions that contain local variables. An expression containing a local variable that is out of scope, i.e. whose parent function is not the current function, displays the location text “out of scope”. 

# 4.23.3 Live Watches

The Watched Data Window supports live updating of expressions while the program is running. Each expression can be assigned an individual update frequency via the windows context menu or via command Edit.RefreshRate (see Edit.RefreshRate on page 311). 

Note 

The live watches feature requires the target to support background memory access. 

# 4.23.4 Quick Watches

Where it suffices to evaluate a symbol expression momentarily, users can resort to the Quick Watch Dialog. 

# 4.23.5 Context Menu

The Watched Data Window’s context menu provides the following actions: 

# Remove

Removes an expression from the window. 

# Set/Clear/Edit Data Breakpoint

Sets/clears/edits a data breakpoint on the selected expression (see Data Breakpoints on page 194). 

# Graph

Adds the selected expression to the Data Sampling Window. 

# Show Value in Source

Displays the source code declaration location of the symbol pointed to within the Source Viewer. Only shown for pointer-type variables. 

# Show Value in Disassembly

Displays the disassembly location of the symbol pointed to within the Disassembly Window. Only shown for pointer-type variables. 

# Show Value in Data

Displays the memory location of the symbol pointed to within the Memory Window. Only shown for pointer-type variables. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0108_Show_Value_in_Data_69c314e7.jpg)


# Show Source

Displays the source code declaration location of the selected variable in the Source Viewer (see Source Viewer on page 156). 

# Show Data

Displays the data location of the selected variable in either the Memory Window (see Memory Window on page 135) or the Registers Window (see Registers Window on page 147). 

# Display (All) As

Changes the display format of the selected item or of all items (see Display Format on page 58). 

# Refresh Rate

Sets the refresh rate of the selected expression (see Live Watches on page 176). 

# Add

Opens the Watch Dialog (see Working With Expressions on page 205). 

# Remove All

Removes all items from the Watched Data Window. 

# Expand/Collapse All

Expands or collapses all top-level nodes. 

# Member Functions

Toggles the display of class member functions. This item is only visible when the debuggee’s source language is C++. 

# Tool Bar

Toggles display of the tool bar. 

# Filter Bar / Total Value Bar

Toggles the named table header bar. 

# Export

Opens a file dialog that enables users to export the table content to a CSV file. This action can also be executed from the project script using command Window.Export. 

# 4.23.6 Multiple Instances

Users may add as many Watched Data Windows to the Main Window as desired. 

# 4.23.7 Table Window

The Watched Data Window shares multiple features with other table-based debug information windows provided by Ozone (see Table Windows on page 58). 

# Chapter 5

# Debugging With Ozone

This chapter explains how to debug an embedded application using Ozone’s basic and advanced debug features. 

# 5.1 Project Files

An Ozone project file (.jdebug) stores settings that configure the debugger so that it is ready to debug a program on a particular hardware setup (microcontroller and debug interface). When a project file is opened or created, the debugger is initialized with the project settings. 

# 5.1.1 Project File Example

Illustrated below is an example project file that was created with the Project Wizard (see Project Wizard on page 35). As can be seen, project settings are specified in a C-like syntax and are placed inside a function. This is due to the fact that Ozone project files are in fact programmable script files. 

```txt
/******************************************************************************************
*
* OnProjectLoad
*
* Function description
* Executed when the project file is opened. Required.
*
******************************************************************************************
*/
void OnProjectLoad (void) {
    Project.SetDevice ("STM32F103ZE");
    Project.SetHostIF ("USB", "0");
    Project.SetTargetIF ("SWD");
    Project.SetTIFSpeed ("2 MHz");
    File.Open ("C:/Examples/Blinky_STM32F103_Keil/Blinky/RAM/Blinky.axf");
} 
```

# 5.1.2 Opening Project Files

A project file can be opened in any of the following ways: 

Main Menu (File → Open) 

Recent Projects List (File → Recent Projects) 

Hotkey Ctrl+O 

• User action File.Open (see File.Open on page 301) 

# 5.1.3 Creating Project Files

A project file can be created manually using a text editor or with the aid of Ozone’s Project Wizard (see Project Wizard on page 35). The Project Wizard creates minimal project files that specify only the required settings. 

# 5.1.4 Programmability

Users may reprogram key debug operations within the project file. This aspect of project files is covered in detail in section Project Script on page 226. 

# 5.1.5 Project Settings

Any user action that configures the debugger in some way is a valid project setting (see User Actions on page 43). Project settings are specified by inserting user action commands into the obligatory script function OnProjectLoad (compare with Project File Example on page 180). The most relevant project settings include: 

Program File 

Target Device 

Connection Settings 

RTOS Plugin 

• Source File Resolution Settings 

each of these settings are described in more detail below. 

# 5.1.5.1 Program File

The program to be debugged is specified using command File.Open. This command has a single file path argument which can be an absolute path or a path relative to the project file directory (see File.Open on page 301). Section Supported Program File Types on page 183 lists the supported program file types. 

# 5.1.5.2 Target Device

Command Project.SetDevice specifies the target device (see Project.SetDevice on page 340). 

# 5.1.5.3 Connection Settings

Commands Project.SetHostIF and Project.SetTargetIF specify in which way the debug probe is connected to the Host-PC and to the target device, respectively (see Project Actions on page 294). 

# 5.1.5.4 RTOS Plugin

Command Project.SetOSPlugin specifies the file path or name of the plugin that adds RTOS awareness to the debugger (see Project.SetOSPlugin on page 343). 

See Available RTOS Plugins on page 153 for the RTOS awareness scripts shipped with Ozone. A guide on programming RTOS plugins is given in section RTOS Awareness Plugin on page 237. 

# 5.1.5.5 Source File Resolution Settings

Settings that allow Ozone to find source files that have been moved to a new location after the program file was build are described in File Path Resolution Sequence on page 207. 

# 5.1.5.6 Required Project Settings

A valid project file must specify the following settings: 

<table><tr><td>Setting</td><td>Description</td></tr><tr><td>Project.SetDevice</td><td>The name of the target device.</td></tr><tr><td>Project.SetHostIF</td><td>Specifies how the J-Link/J-Trace debug probe is connected to the Host-PC.</td></tr><tr><td>Project.SetTargetIF</td><td>Specifies how the J-Link/J-Trace debug probe is connected to the target.</td></tr><tr><td>Project.SetTifSpeed</td><td>Specifies the data transmission speed.</td></tr></table>

# 5.1.6 Project Load Diagnostics

Each time a project file is opened, Ozone performs an integrity check of the project file and its settings. When issues are detected, the Project Load Diagnostics Dialog on page 78 is shown. 

# 5.1.7 User Files

When a project is closed, Ozone associates a user file (*.user) with the project and stores it next to the project file. The user file contains window layout information and other appearance settings in an editable format. The next time the project is opened, Ozone restores the user interface layout from the user file. User files may be shared along with project files in order to migrate the project-individual look and feel. 

# 5.2 Program Files

The program to be debugged is specified as part of the project settings or is opened manually from the user interface. 

# 5.2.1 Supported Program File Types

Ozone supports the following program file types: 

• ELF or compatible files (*.elf, *.out, *.axf) 

• Motorola s-record files (*.srec, *.mot) 

• Intel hex files (*.hex) 

Binary data files (*.bin) 

# 5.2.2 Symbol Information

Only ELF or compatible program files contain symbol information. When specifying a program or data file of different type, source-level debug features will be unavailable. In addition, all debugger functionality requiring symbol information − such as the variable or function windows − will be unavailable. 

# Debugging without Symbol Information

Ozone provides many facilities that allow insight into programs that do not contain symbol information. With the aid of the Disassembly Window, program execution can be observed and controlled on a machine code level. The target’s memory and register state can be observed and modified via the Memory and Registers Windows. Furthermore, many advanced debug features such as instruction trace and terminal IO are operational even when the program file does not provide symbol information. 

# Configuring the ELF Parser

Ozone provides command Elf.SetConfig to configure the ELF parser for optimal handling of special situations and corner cases. This command usually does not need to be employed. 

# 5.2.3 Opening Program Files

When the program file is not specified as part of the project settings (using action File.Open), it needs to be opened manually. A program file can be opened via the Main Menu (File → Open), or by entering command File.Open into the Console Window’s command prompt (see File.Open on page 301). 

# Effects of opening a Program File

When an ELF- or compatible program file is opened, the program’s main function is displayed within the Source Viewer. Furthermore, all debug information windows that display static program entities are initialized. Specifically, these are the Functions Window (see Functions Window on page 123), Source Files Window (see Source Files Window on page 154), Global Data Window (see Global Data Window on page 126) and Code Profile Window (see Code Profile Window on page 106). 

# 5.2.4 Data Encoding

When an ELF or compatible program file is opened, Ozone senses the program file’s data encoding (data endianness) and configures itself for that encoding. Additionally, the endianness mode of the attached target is set to the program file’s data encoding if supported by the target. The target’s endianness mode can also be specified independently via the Debug Settings Dialog (see Debug Settings Dialog on page 68) and action Target.SetEndianess (see Target.SetEndianess on page 362). 

# 5.3 Starting the Debug Session

After a project was opened or created and a program file was specified, the debug session can be started. The debug session is started via command Debug.Start (see Debug.Start on page 331). This action can be triggered from the Debug Menu or by pressing the hotkey F5. 

When the start-up procedure is complete, the debug information windows that display target data will be initialized and the code windows will display the program execution point (PC Line). 

# 5.3.1 Connection Mode

The operations that are performed during the startup sequence depend on the value of the connection mode parameter (see Debug.SetConnectMode on page 332). The different connection modes are described below. 

# 5.3.1.1 Download & Reset Program

The default connection mode “Download & Reset Program” performs the following startup operations: 

<table><tr><td>Startup Phase</td><td>Description</td></tr><tr><td>Phase 1: Connect</td><td>A connection to the target is established via J-Link/J-Trace.</td></tr><tr><td>Phase 2: Breakpoints</td><td>Pending (data) breakpoints that were set in offline mode are applied.</td></tr><tr><td>Phase 3: Reset</td><td>A hardware reset of the target is performed.</td></tr><tr><td>Phase 4: Download</td><td>The debuggee is downloaded to target memory.</td></tr><tr><td>Phase 5: Finish</td><td>The initial program operation is performed (see Initial Program Operation on page 184).</td></tr></table>

# Flow Chart

Section Startup Sequence Flow Chart on page 282 provides a flow chart of the Download & Reset Program startup sequence. This chart can be used as a reference when reprogramming the sequence via the scripting interface. 

# 5.3.1.2 Attach to Running Program

This connection mode attaches the debugger to the debuggee by performing phases 1 and 2 of the default startup sequence (see Download & Reset Program on page 184). 

# 5.3.1.3 Attach & Halt Program

This connection mode performs the same operations as “Attach To Running Program” and additionally halts the program. 

# 5.3.1.4 Setting the Connection Mode

The connection mode can be set via command Debug.Set-ConnectMode (see Debug.SetConnectMode on page 332), via the System Variable Editor (see System Variable Editor on page 83) or via the Connection Menu (Debug → Start Debugging). The Connection Menu is illustrated on the right. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0109_5.3.1.4_Setting_the_Connection_Mode_e02b5fde.jpg)


Download & Reset Program 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0110_Download_&_Reset_Program_9036b5c5.jpg)


Attach to Running Program 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0111_Attach_to_Running_Program_4b9aa1d2.jpg)


Attach & Halt Program 

# 5.3.2 Initial Program Operation

When the connection mode is set to Download & Reset Program, the debugger finishes the startup sequence in one of the following ways, depending on the reset mode (see Reset Mode on page 190): 

<table><tr><td>Reset Mode</td><td>Initial Program Operation</td></tr><tr><td>Reset &amp; Break at Symbol</td><td>Program execution is advanced to a particular symbol.</td></tr><tr><td>Reset &amp; Halt</td><td>The program is halted at the reset PC.</td></tr><tr><td>Reset &amp; Run</td><td>The program is resumed.</td></tr></table>

# 5.3.3 Reprogramming the Startup Sequence

Parts or all of the Download & Reset Program startup sequence can be reprogrammed. The process is discussed in detail in DebugStart. 

# 5.4 Register Initialization

# 5.4.1 Overview

Ozone initializes the program counter register (PC) and possibly also the stack pointer register (SP) in an architecture-specific manner each time… 

• a program file was downloaded to target memory. 

• a hardware-reset of the target was performed. 

In the download case, register initialization takes place after file contents have been written to target memory and before the initial program operation is performed (see Initial Program Operation on page 184). 

# Note

Ozone performs a hardware reset of the target… 

• before a program file is downloaded 

• when the program is user-reset 

# 5.4.2 Register Reset Values

The standard register initialization values are depicted in the table below. The depicted values apply for both download and hardware reset. 

<table><tr><td>Architecture</td><td>Initial PC</td><td>Initial SP</td></tr><tr><td>Legacy ARM</td><td>0</td><td></td></tr><tr><td>Cortex-A/R</td><td>0</td><td></td></tr><tr><td>Cortex-M</td><td>[0x4]</td><td>[0x0]</td></tr><tr><td>RISC-V</td><td>0</td><td></td></tr></table>

An empty table cell indicates that Ozone leaves the register uninitialized. A value in square brackets means that the value is interpreted as a memory location from which the register reset value is read. 

# 5.4.3 Manual Register Initialization

Users are able to override Ozone’s default register initialization behavior by implementing script functions AfterTargetDownload and/or AfterTargetReset. When one of these script functions is implemented, Ozone skips the standard register initialization procedure of the named event. In this case, users are required to implement the script function in a manner such that the SP and PC registers are initialized according to their needs. Ozone’s scripting system is discussed in detail in chapter Scripting Interface on page 24. 

# 5.4.4 Project-Default Register Initialization

Ozone projects generated via the Project Wizard implement both script functions After-TargetDownload and AfterTargetReset and therefore override Ozone’s default register initialization behavior per default (see Project Wizard on page 35). The register initialization scheme of wizard-generated projects can be specified on the last page of the Project Wizard. The default settings are depicted in the table below. The depicted values apply for both download and hardware reset. 

<table><tr><td>Architecture</td><td>Initial PC (ELF)</td><td>Initial PC (Non-ELF)</td><td>Initial SP</td></tr><tr><td>Legacy ARM</td><td>Elf.e_entry</td><td></td><td></td></tr><tr><td>Cortex-A/R</td><td>Elf.e_entry</td><td></td><td></td></tr><tr><td>Cortex-M</td><td>Elf.e_entry</td><td>[+4]</td><td>[]</td></tr><tr><td>RISC-V</td><td>Elf.e_entry</td><td></td><td></td></tr></table>

<baseaddr> stands for the lowest memory address that was written to during download. A value in square brackets means that the value is interpreted as a memory location from which the register reset value is read. 

# 5.5 Startup Completion Point

Startup completion is the moment during program execution when the debuggee has completed memory initialization. This moment is implementation-defined and not necessarily identical to the program’s entry point function. 

Knowledge about the startup completion point enables Ozone to safely initialize its instruction-level debug information once the entire machine code of the debuggee is accessible to the debugger. For example, a debuggee may decompress parts of the program code into target RAM before branching to the main function. In this situation, the compressed machine code is not accessible to the debugger before startup completion. 

Upon startup completion, Ozone: 

calls project script function OnStartupComplete. 

updates instruction-level debug information. 

• starts debug features that access memory, such as RTT and data sampling. 

Startup completion reoccurs each time the startup completion point is reached following program reset. 

In certain special situations as described in section Setting Up The Instruction Cache on page 209, the debugger may not be able to initialize its instruction-level debug information automatically upon startup completion. In these cases, the instruction cache must be initialized manually using command Debug.ReadIntoInstCache. 

# 5.5.1 Specifying the Startup Completion Point

The startup completion point is maintained as system variable VAR_STARTUP_COM-PLETION_POINT. This variable can be edited via the System Variable Editor or using command Edit.SysVar (see System Variable Editor on page 83 and Edit.SysVar on page 309). The default value of this system variable is identical to the system variable VAR_BREAK_AT_THIS_SYMBOL, i.e. the program’s symbol or address upon which execution shall be stopped during start-up. 

# Empty Startup Completion Point

When the startup completion point is set to an empty string, startup completion is defined to occur on the first CPU halt. 

# Startup Completion Point When Attaching

When the program is not reset during target connection, startup completion is defined to occur on the first CPU halt. This is the case when the connection mode is CM_ATTACH or CM_ATTACH_HALT (see Connection Modes on page 267). 

# 5.6 Symbol or PC to Stop Target during Startup

When the reset mode “Reset & Break at Symbol” is used, the startup is to be stopped once execution reaches the respective symbol or address. 

Upon reaching that point Ozone calls the project script function OnDebugStartBreakSym-Reached. This script function is to be considered a break point call-back function with a special name that is automatically attached to a break point on that symbol or address. 

The user may specify a dedicated break point on the same symbol or address, but in case a call-back is attached to that break point, it will not be called - instead OnDebugStart-BreakSymReached will be invoked, if it exists. 

This project script function can be used for automating jobs with Ozone. In particular, debug actions that change the target state, such as Debug.Continue (see Debug.Continue on page 333), should be invoked here and not in the context of OnStartupComplete. 

# 5.6.1 Specifying the Symbol or PC to Stop Target during Startup

For that purpose the system variable VAR_BREAK_AT_THIS_SYMBOL is maintained which can be edited via the System Variable Editor or using command Edit.SysVar (see System Variable Editor on page 83 and Edit.SysVar on page 309). The default value of this system variable is identical to system variable VAR_STARTUP_COMPLETION_POINT, i.e. the program’s startup completion point. 

# 5.7 Debugging Controls

Ozone provides multiple debug controls that modify the program execution point in a defined way. 

# 5.7.1 Reset

The program can be reset via command Debug.Reset (see Debug.Reset on page 333). The action can be executed from the Debug Menu (see Debug Menu on page 47) or by pressing F4. 

# 5.7.1.1 Reset Mode

The reset behavior depends on the value of the reset mode parameter (see Reset Modes on page 267). The reset mode specifies which one of the three initial program operations is performed after the target has been hardware-reset (see Initial Program Operation on page 184). 

# Setting the Reset Mode

The reset mode can be set via command Debug.SetResetMode (see Debug.SetResetMode on page 334), via the System Variable Editor (see System Variable Editor on page 83) or via the Reset Menu (Debug → Reset). The Reset Menu is illustrated on the right. The symbol to break at can be specified by settings System Variable VAR_BREAK_AT_THIS_SYMBOL. 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0112_Setting_the_Reset_Mode_30a67fef.jpg)


Reset & Break At Symbol 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0113_Reset_&_Break_At_Symbol_590ea89d.jpg)


Reset & Halt 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0114_Reset_&_Halt_2dda7b92.jpg)


Reset & Run 

# 5.7.2 Step

Ozone provides three user actions that step the program in defined ways. The debugger’s stepping behavior also depends on whether the Source Viewer or the Disassembly Window is the active code window (see Active Code Window on page 53). The table below considers each situation and describes the resulting behavior. 

<table><tr><td>Action</td><td>Source Viewer is Active Code Window</td><td>Disassembly Window is Active Code Window</td></tr><tr><td>Debug.StepInto</td><td>Steps the program to the next source code line. If the current source code line calls a function, the function is entered.</td><td>Advances the program by a single machine instruction by executing the current instruction (single step).</td></tr><tr><td>Debug.StepOver</td><td>Steps the program to the next source code line. If the current source code line calls a function, the function is overstepped, i.e. executed but not entered. Context aware stepping is supported, if enabled.</td><td>Performs a single step with the particularity that branch with link instructions (BL) are over-stepped, i.e. instructions are executed until the PC assumes the address following that of the branch. Context aware stepping is supported, if enabled.</td></tr><tr><td>Debug.StepOut</td><td>Steps the program out of the current function to the source code line following the function&#x27;s call site.</td><td>Steps the program out of the current function to the machine instruction following the function&#x27;s call site.</td></tr></table>

# 5.7.2.1 Stepping Expanded Source Code Lines

When the Source Viewer is the active code window and the source line containing the PC is expanded to reveal it’s assembly code instructions, the debugger will use its instruction stepping mode instead of performing source line steps. 

# 5.7.2.2 Context Aware Stepping

The expected behavior of stepping over a function call is to continue execution until the next source line is reached. In the case of an RTOS-based application a context switch might happen and the next line is reached in the context of another task. In the case of a recursive function call, the next line might be reached in the context of a deeper level in the recursion. 

With context-aware stepping enabled, Ozone ensures to continue execution until the next line is reached in the same context, i.e. on the same call frame in which the step over is performed. 

Context-aware stepping can be enabled or disabled via the system variable VAR_CONTEX-T_AWARE_STEPPING (see System Variable Identifiers). 

# Note

With context-aware stepping the target may halt multiple times, which may impact runtime performance and behavior of the target application. 

# 5.7.3 Resume

The program can be resumed via command Debug.Continue (see Debug.Continue on page 333). The action can be executed from the Debug Menu or by pressing the hotkey F5. 

# 5.7.4 Halt

The program can be halted via command Debug.Halt (see Debug.Halt on page 333). The action can be executed from the Debug Menu or by pressing the hotkey F6. 

# 5.7.5 Run To

User action Debug.RunTo advances program execution to a particular function, source code line or instruction address, depending on the command line parameter given (see Debug.RunTo on page 335). All instructions between the current PC and the destination are executed. Both code windows provide a context menu entry “Run To Cursor” that advance program execution to the selected code line. 

# 5.7.6 Set Next Statement

User action Debug.SetNextStatement advances program execution to a particular source code line or function. The action sets the execution point directly, i.e. all instructions between the current execution point and the destination location will be skipped (see Debug.SetNextStatement on page 335). The action is accessible from the context menu of the Source Viewer. 

# 5.7.7 Set Next PC

User action Debug.SetNextPC advances program execution to a particular instruction address (see Debug.SetNextPC on page 335). The action sets the execution point directly, i.e. all instructions between the current execution point and the destination execution point will be skipped. The action is accessible from the context menu of the Disassembly Window. 

# 5.8 Breakpoints

Ozone provides many alternative ways of setting, clearing, enabling and disabling breakpoints on machine instructions, source code lines, functions and program variables. 

# 5.8.1 Source Breakpoints

A breakpoint that is set on a source code line is referred to as a source breakpoint. Technically, a source breakpoint is set on the memory addresses of one or multiple machine instructions affiliated with the source code line. 

# 5.8.1.1 Editing Source Breakpoints

Source breakpoints can be edited within the Source Viewer (see Source Viewer on page 156), within the Breakpoints/Tracepoints Window (see Breakpoints/Tracepoints Window on page 96) or via commands Break.SetOnSrc, Break.ClearOnSrc, Break.EnableOnSrc, Break.DisableOnSrc and Break.ClearAll (see Breakpoint Actions on page 290. Source code locations are specified in a predefined format (see Source Code Location Descriptor on page 264). 

# 5.8.2 Instruction Breakpoints

A breakpoint that is set on the memory address of a machine instruction is referred to as an instruction breakpoint. 

# 5.8.2.1 Editing Instruction Breakpoints

Instruction breakpoints can be edited within the Disassembly Window (see Disassembly Window on page 117), within the Breakpoints/Tracepoints Window (see Breakpoints/Tracepoints Window on page 96) or via commands Break.Set, Break.Clear, Break.Enable, Break.Disable and Break.ClearAll (see Breakpoint Actions on page 290). 

# 5.8.3 Derived Breakpoints

An instruction breakpoint that was set implicitly by Ozone in order to implement a source breakpoint is referred to as a derived breakpoint. As a fixed part of their parent source breakpoint, derived breakpoints cannot be cleared individually. De-

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0115_5.8.3_Derived_Breakpoints_f9efd4bc.jpg)


rived breakpoints can be distinguished from user-set breakpoints by their smaller diameter icon as depicted on the right. 

# 5.8.4 Advanced Breakpoint Properties

Each breakpoint can be assigned a set of advanced (“extra”) properties that are evaluated/performed when the breakpoint is hit. The advanced properties of a breakpoint can be edited via the Breakpoint Properties Dialog (see Breakpoint Properties Dialog on page 63) or via command Break.Edit (see Break.Edit on page 370). Please refer to section Breakpoint Properties on page 96 for an overview of all available advanced breakpoint properties. 

# 5.8.5 Permitted Implementation Types

Each breakpoint can be assigned a permitted implementation type (see Breakpoint Implementation Types on page 267). The permitted implementation type of a breakpoint can be edited via the Breakpoint Properties Dialog (see Breakpoint Properties Dialog on page 63), via the Breakpoints/Tracepoints Window (see Breakpoints/Tracepoints Window on page 96) or via command Break.SetType (see Break.SetType on page 367). 

# Default Permitted Implementation Type

For all breakpoints that have not been assigned a permitted implementation type, the value of system variable VAR_BREAKPOINT_TYPE is used (see System Variable Identifiers on page 277). 

# 5.8.6 Flash Breakpoints

All J-Link/J-Trace debug probes come with a unique feature that enables the user to set an unlimited number of software breakpoints when debugging in flash memory. Without this feature, the user would be limited to the number of breakpoints supported by the target CPU. 

# Note

For J-Link base debug probes, the “unlimited flash breakpoints” feature requires a separate software license from SEGGER. 

# 5.8.7 Breakpoint Callback Functions

Each breakpoint can be assigned a script function (see User Functions on page 228) that is executed when the breakpoint is hit. The script callback function can be assigned via the Breakpoint Properties Dialog (see Breakpoint Properties Dialog on page 63) or programmatically via commands Break.SetCommand (see Break.SetCommand on page 375) and Break.SetCmdOnAddr (see Break.SetCmdOnAddr on page 376). 

# Note

Due to hardware limitations, break point callback functions are supported only for source- and instruction break points but not for data break points. 

# 5.8.8 Offline Breakpoint Modification

All types of breakpoints can be modified both while the debugger is online and offline. Any modifications made to breakpoints while the debugger is disconnected from the target will be applied when the debug session is started. 

# 5.9 Data Breakpoints

Data breakpoints monitor memory areas for specific types of IO accesses. When a memory access occurs that matches the data breakpoint’s trigger condition, the program is halted. Data breakpoints are most commonly used to monitor accesses to global program variables. 

# 5.9.1 Data Breakpoint Attributes

A data breakpoint is defined by the following attributes: 

<table><tr><td>Attribute</td><td>Description</td></tr><tr><td>Address</td><td>Memory address that is monitored for IO (access) events.</td></tr><tr><td>Mask</td><td>Specifies which bits of the address are ignored when monitoring access events. By means of the address mask, a single data breakpoint can be set to monitor accesses to several individual memory addresses. More precisely, when n bits are set in the address mask, the data breakpoint monitors 2n many memory addresses.</td></tr><tr><td>Symbol</td><td>Variable or function parameter whose data location corresponds to the memory address of the data breakpoint.</td></tr><tr><td>On</td><td>Indicates if the data breakpoint is enabled or disabled.</td></tr><tr><td>Access Type</td><td>Type of IO access that is monitored by the data breakpoint (see Access Types on page 267).</td></tr><tr><td>Access Size</td><td>Number of bytes that need to be accessed in order to trigger the data breakpoint (see Memory Access Widths on page 266. As an example, a data breakpoint with an access size of 4 bytes (word) will only be triggered when a word is written to one of the monitored memory locations. It will not be triggered when, say, a byte is written.</td></tr><tr><td>Match Value</td><td>Value condition required to trigger the data breakpoint. A data breakpoint will only be triggered when the match value is written to or read from one of the monitored memory addresses.</td></tr><tr><td>Value Mask</td><td>Indicates which bits of the match value are ignored when monitoring access events. A value mask of 0xFFFFFFFF disables the value condition.</td></tr></table>

# 5.9.2 Editing Data Breakpoints

Data breakpoints can be set, cleared and edited via the Data Breakpoint Dialog (see Data Breakpoint Dialog on page 67). This dialog is accessible from the context menus of the Code Windows and the Breakpoints/Tracepoints Window. 

Data breakpoints can also be manipulated within script functions. For this, the actions listed in Breakpoint Actions on page 290 that end on either “Data” or “Symbol” are provided. 

# Note

The number of data breakpoints that can be set, as well as the supported values of the address mask parameter, depend on the capabilities of the target. 

# Note

Due to hardware limitations, break point callback functions, as described in section Breakpoint Callback Functions on page 193, are not supported for data break points. 

# 5.10 Program Inspection

This section explains how users can inspect and modify the state of the debuggee when it is halted at an arbitrary execution point. 

# 5.10.1 Execution Point

Users may navigate to the current position of program execution, also called the PC line, via commands Show.PC (see Show.PC on page 328) and Show.PCLine (see Show.PCLine on page 328). 

# 5.10.2 Static Program Entities

Ozone provides 4 debug windows allowing users to inspect static program content that does not change with the execution point. The capabilities of these windows are summarized below. 

<table><tr><td>Debug Window</td><td>Description</td></tr><tr><td>Functions Window</td><td>Lists all functions linked to assemble the debuggee, including functions implemented within external code.</td></tr><tr><td>Source Files Window</td><td>Displays the source code files that were used to build the debuggee.</td></tr><tr><td>Memory Usage Window</td><td>Displays the partitioning of target memory into Flash, RAM and other memory areas as well as the usage of these areas by the debuggee.</td></tr><tr><td>Call Graph Window</td><td>Displays all possible function call paths, giving the user a clear picture on the possible execution flow.</td></tr></table>

# 5.10.3 Data Symbols

Ozone provides 3 symbol windows that allow users to observe, edit and modify program variables and function parameters. The capabilities of these windows are summarized below. 

<table><tr><td>Debug Window</td><td>Description</td></tr><tr><td>Local Data Window</td><td>Allows users to observe and manipulate the local variables and function parameters that are in scope at the execution point. Furthermore, the Local Data Window is able to display the variables and parameters of any function on the call stack. By selecting a called function within the Call Stack Window or within the Source Viewer, the local symbols of that function are displayed.</td></tr><tr><td>Global Data Window</td><td>Allows users to observe and edit global program variables</td></tr><tr><td>Watched Data Window</td><td>Any program variable can be put under, and removed from, explicit observation via commands Window.Add and Window.Remove (see Window Actions on page 297). Observed variables are displayed within the Watched Data Window (see Watched Data Window on page 176).</td></tr></table>

# Symbol Data Locations

The data location of a variable or function parameter can be navigated-to by executing the command Show.Data (see Show.Data on page 325). This action is available from the context menu of all symbol windows. 

# 5.10.4 Symbol Tooltips

When hovering the mouse cursor over a data symbol within the Source Viewer, a tooltip will pop up that displays the symbol’s value (see Expression Tooltips on page 157). 

# 5.10.5 Call Stack

The sequence of function calls that led to the current execution point can be observed within the Call Stack Window (see Call Stack Window on page 102). 

# 5.10.6 Target Registers

The current state of the target registers can be inspected and edited via Ozone’s Registers Window (see Registers Window on page 147). The commands: 

Target.GetReg and 

Target.SetReg 

are provided to read and write target registers within script functions or at the command prompt (see Target Actions on page 296). Command Register.Addr on page 357 returns the address of a memory-mapped register. 

# Target Register Types

Ozone categorizes target registers as described in section Register Groups on page 148. 

# 5.10.7 Target Memory

The current state of target memory can be inspected and edited via Ozone’s Memory Window (see Memory Window on page 135). 

The commands: 

Target.ReadU8 

Target.ReadU16 

Target.ReadU32 

Target.WriteU8 

Target.WriteU16 

Target.WriteU32 

are provided to read and write target memory inside script functions or at the command prompt (see Target Actions on page 296). These actions access memory byte (U8), halfword (U16) and word-wise (U32). 

# 5.10.7.1 Default Memory Access Width

The default access width that Ozone employs when reading or writing memory strides of arbitrary size can be specified via the command Target.SetAccessWidth (see Target.SetAccessWidth on page 360). 

# 5.10.8 Inspecting a Running Program

When the debuggee is running, program inspection and manipulation is limited in the following ways: 

<table><tr><td>Limitation</td><td>Description</td></tr><tr><td>Frozen CPU registers</td><td>CPU registers are not updated and cannot be edited.</td></tr><tr><td>Frozen symbol windows</td><td>Values within symbol windows are not updated and cannot be edited.</td></tr><tr><td>Deactivated debug controls</td><td>All debug controls except “halt” and “disconnect” are deactivated.</td></tr><tr><td>No execution point context</td><td>Debug windows that show execution point context when the program is halted (Callstack, Local Data,...) are empty.</td></tr></table>

All other features, such as terminal-IO and breakpoint manipulation, remain operational while the debuggee is running. 

# 5.10.8.1 Live Watches

In situations where the value of a data symbol needs to be monitored while the program is running, users can resort to Ozone’s Watched Data Window (see Watched Data Window on page 176). The Watched Data Window enables users to set refresh rates between 1 and 5 Hz for each watched item individually. 

# 5.10.8.2 Data Trace

In situations where a high-resolution trace of a data symbol is required, users can resort to Ozone’s Data Sampling Window (see Data Sampling Window on page 114). The Data Sampling Window supports sampling rates of up to 1 MHz. The resulting data graphs can be explored within the Timeline Window. 

# 5.10.8.3 Streaming Trace

When used in conjunction with a SEGGER J-Trace PRO debug probe on hardware that supports instruction tracing, Ozone is able to update the application’s code profile statistics continuously while the program is running. In contrast to non-streaming trace, the trace data is recorded and sent continuously to the host PC, instead of being limited by the trace probe buffer size. This enables “endless” recording of trace data and real-time analysis of the execution trace while the target is running. For use-cases of streaming trace, refer to Advanced Program Analysis And Optimization Hints on page 213. For further information on streaming trace, please consult the J-Link User Guide or SEGGER’s website . 

# 5.10.8.4 Power Trace

The Power Sampling Window tracks the current drawn by the target while executing the debuggee. The acquired power sampling data can be explored within the Timeline Window. 

# 5.11 Downloading Program Files

For the purpose of downloading program files to target memory, Ozone provides four distinct user actions: 

• File.Open: (see File.Open on page 301) 

File.Load: (see File.Load on page 300) 

• Exec.Download: (see Exec.Download on page 364) 

• Target.LoadMemory: (see Target.LoadMemory on page 362) 

These actions differ in the way the download is performed in regards to the following aspects: 

• HWRESET: is a hardware reset of the target performed prior to download? 

• SCRIPT: are script functions called at specific moments of the download? 

REGINIT: are registers initialized after download? 

• FINISH: is the initial program operation performed after download? 

• SYMBOLS: are program symbols loaded into Ozone’s symbol windows when the program file is opened for download? 

# 5.11.1 Download Behavior Comparison

The table below compares the mentioned actions regarding the named aspects. Only command File.Open triggers the standard download sequence that is also performed during debug session startup (see Starting the Debug Session on page 184). The hardware reset is identical to the operation performed by command Exec.Reset (see Exec.Reset on page 364). For a description of the initial program operation, refer to section Initial Program Operation on page 184. 

<table><tr><td>User Action</td><td>HWRESET</td><td>SCRIPT</td><td>REGINIT</td><td>FINISH</td><td>SYMBOLS</td></tr><tr><td>File.Open</td><td>x</td><td>x</td><td>x</td><td>x</td><td>x</td></tr><tr><td>File.Load</td><td></td><td>x</td><td>x</td><td></td><td>x</td></tr><tr><td>Exec.Download</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Target.LoadMemory</td><td></td><td></td><td></td><td></td><td></td></tr></table>

# 5.11.2 Script Callback Behavior Comparison

Ozone’s download actions furthermore differ in regards to the script functions executed during the download sequence. The table below gives an overview. 

<table><tr><td>Script Function</td><td>File.Open</td><td>File.Load</td><td>Exec.Download</td><td>Target.LoadMemory</td></tr><tr><td>BeforeTargetReset</td><td>X</td><td>X</td><td></td><td></td></tr><tr><td>TargetReset</td><td>X</td><td></td><td></td><td></td></tr><tr><td>AfterTargetReset</td><td>X</td><td>X</td><td></td><td></td></tr><tr><td>BeforeTargetDown-load</td><td>X</td><td>X</td><td></td><td></td></tr><tr><td>TargetDownload</td><td>X</td><td></td><td></td><td></td></tr><tr><td>AfterTargetDownload</td><td>X</td><td>X</td><td></td><td></td></tr></table>

# 5.11.3 Avoiding Script Function Recursions

In order to avoid infinite script function recursions, users are advised to not use actions File.Open and File.Load within any script function that is itself an event handler for the command. Users are advised to use actions Exec.Download and Target.LoadMemory in these places instead. 

# 5.11.4 Downloading Bootloaders

For details on how to configure Ozone for the download and execution of a bootloader prior to the download of the debuggee, refer to section Incorporating a Bootloader into Ozone’s Startup Sequence on page 259. 

# 5.11.5 Target Download Addresses

An ELF file contains for each program segment a physical address and a virtual address. The physical address is the address where the respective segment content is stored whereas the virtual address is the address where the respective content resides at execution time. The physical address range may also be referred to as load region and the virtual address range as execution region or exec region. When downloading an image into the target, Ozone writes the firmware into the physical address ranges by default, i.e. into the load regions. 

If both physical and virtual addresses match the code is executed in-place, i.e. at the very same location where it is stored. If virtual and physical address ranges are not the same, the code is executed from a different location than where it is stored. Thus the segment content needs to be copied from the physical address range into the virtual address range. This may be done e.g. by a bootloader or by some initialization code executing between reset vector and main(). 

Assuming a device that has a slow mass-storage memory from which code execution is not possible but that is used for storing the firmware. On such a device the firmware needs to be copied from the mass-storage device to a memory that supports code execution. When debugging firmware on such devices it may be desired to download the firmware image directly into the virtual address range, i.e. the address range where the code can be executed. This allows to start debugging immediately since no loader needs to be executed that copies the data from the mass storage device into the executable memory. 

Certain build tool chains do create ELF files where the physical addresses are not filledin but only the virtual addresses are. For such images it is also required to download the firmware image into the virtual address ranges instead of the physical address ranges. 

Ozone offers the system variable VAR_DOWNLOAD_ADDR which allows to specify wether the firmware is to be downloaded into the physical or the virtual address ranges (see System Variable Identifiers and Destination Address Ranges for Download). 

# 5.12 Terminal IO

Ozone supports printf-style debugging of the debuggee. A debuggee may send text messages to the debugger by employing one or multiple of the IO techniques described below. Text output from the debuggee is shown within the Terminal Window (see Terminal Window on page 162). 

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0116_5.12_Terminal_IO_04d66c54.jpg)


# 5.12.1 Real-Time Transfer

SEGGER’s Real-Time Transfer is a bi-directional data transmission technique based on a shared target memory buffer. Compared to SWO and Semihosting, RTT provides a significantly higher data transmission speed. For further information on Real-Time Transfer, refer to SEGGER’s website . 

# 5.12.1.1 RTT Configuration

When a program file is opened, Ozone tries to sense whether the debuggee uses the RTT software library to support Text-IO via RTT. If RTT use is detected, the debugger automatically starts to capture data on the RTT interface. The program file is expected to provide debug symbol _SEGGER_RTT for fast and reliable RTT discovery. Command Project.AddRT-TSearchRange (see Project.AddRTTSearchRange on page 344) is provided to speed up RTT discovery in all other cases, e.g. when debugging release builds. Please refer to SEG-GER’s website for further information on how to set up and use the RTT software library within your debuggee. 

# 5.12.2 SWO

The Terminal Window can capture and display textual data that is sent by the debuggee to the debugger via the target’s Serial Wire Output (SWO) interface. SWO is a unidirectional technology; it cannot be used to send data from the debugger to a debuggee. 

# 5.12.2.1 SWO Configuration

Text-IO via SWO must be configured both within the debuggee and within Ozone. Within the debugger, it is enabled and configured via the Trace Settings Dialog (see Trace Settings Dialog on page 84) or via commands Project.SetTraceSource (see Project.SetTraceSource on page 345) and Project.ConfigSWO (see Project.ConfigSWO on page 349). The SWO interface can also be enabled by checking the Terminal Window’s context menu “Capture SWO IO”. Please refer to the ARM Information Center for details on how to set up and use printf via SWO in your application. 

# 5.12.3 Semihosting

Ozone is able to communicate with the debuggee via the Semihosting mechanism. Next to providing bi-directional text I/O via the Terminal Window, the debuggee can employ Semihosting to perform advanced operations on the Host-PC such as reading from files. Semihosting with Ozone is covered by section Semihosting on page 200.


<!-- Source split: Ozone_User_Guide_Reference_Manual-201_393.md -->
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

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0117_by_entering_text_into_a_popup_dialog_ffd79d4a.jpg)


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

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0118_5.16_Setting_Up_The_Instruction_Cache_11532071.jpg)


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

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0119_Tracepoint_Imprecision_aa00b4d5.jpg)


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

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0120_Evaluating_Execution_Counters_3daf2c86.jpg)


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

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0121_5.21.2_Remote_Debugging_Over_The_Internet_f656c68b.jpg)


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

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0122_5.22.1_Automatically_starting_GDB_Server_9fb514f5.jpg)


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

![image](C:/Users/gyli/Desktop/Misc-local/ozone-cli/docs/Ozone_User_Guide_Reference_Manual/assets/images/0123_7.5_Startup_Sequence_Flow_Chart_ebec66ee.jpg)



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
