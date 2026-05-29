# Ozone

# User Guide & Reference Manual

Document: UM08025 

Software Version: 3.40 

Revision: 6 

Date: April 30, 2026 

![image](assets/images/0001_Date_April_30,_2026_71844c92.jpg)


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
