# Ozone

# User Guide & Reference Manual

Document: UM08025 

Software Version: 3.40 

Revision: 6 

Date: April 30, 2026 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/98ddf912e36bc12b29b5b84887f429349b03d6c7ed923608a15d2794ee72383d.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/802a35e232ecea7aa5d42cba47db90f2b452dce7ae90ead67ecc009ea0d67d1c.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/e6f2a322a3ad4c1a893ea64849c47870f535d07b67cbd624515e4f086988376f.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/527b432171746f6de3e4426c2b4d908e3d353d6c380693bc7b94d9ea9899d173.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/e94c24eeca8be7babfec1834bef6aa83384bd78fc31d8c955c87328e82cf78ee.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/9a1653b05d1be605f8bfedbc577e485241711c0f4cd39feb60f57dff7f76e2d0.jpg)



Third page of the Project Wizard


# Program File

This input field specifies the program to debug. Please note that only ELF or compatible program files contain symbol information. When specifying a program file without symbol information, the debug features of Ozone are limited (see Symbol Information on page 183). 

On the last page of the Project Wizard, advanced project settings are defined. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/3899b1e62efda6538baf57272c73f2b0c3ebe525dd7b155c8e2629316c2a93f4.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/e9090a3ae3d7031adeddcb51f1989c54d0b223e3ff4c47abc0f9a88084b91747.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/66289e19cd36546333863c57f2fb95979d034b9f2a1fc1bc022580737b1d477c.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/d406f808ea82c4539d8cc4b229ef44956bee5ddd10e04bbdb63ed051a1230c98.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/b0935a7444c0527ca4a0b5c781944c550f7fc7d9e8e77cc537bf3b7034602ea7.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/06540410686a3732dc51711d2a64c02f3e5a0ecaf2721a31da9f853d0456e6ff.jpg)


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

<table><tr><td>Category</td><td>Toolbar</td></tr><tr><td>File</td><td><img src="https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/317a4e01f3da65fe3a710e38e7448551ce17d4697ec7914c8fc6837df25bd615.jpg"/></td></tr><tr><td>Debug</td><td><img src="https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/998919b2b447f08a697307d2d365fb73ef50651273f95cec02a7b48c1bc44bd3.jpg"/></td></tr><tr><td>View</td><td><img src="https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/a7d21b089cf8409e7a5aa499e5e6318e60f970de81a900f9caeeb13be997f8fe.jpg"/></td></tr><tr><td>Break-points</td><td><img src="https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/3b2a02b5e551ade7fe868dfd42823ef861d2fa8dc47403e3f7f5f7e30ccfa8b4.jpg"/></td></tr><tr><td>Custom</td><td><img src="https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/0ce589b19913a93e5a5c1cf122d02f1ce98838fffa191a00601002ed4f3d7af8.jpg"/></td></tr></table>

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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/9dc3db8ed0c40b0921e933769002da89cdd72bab2002e5d20a9f8f09e07f4846.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/2e2c513f2db2366e905b8d6d2cab05064f49b21259c01ba31f94983478ee03a7.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/b9703a7f3a1474e6b60b58c37ca5a0427dc1c85fe8cc517d91176476fc68b878.jpg)


# Resetting Execution Counters

The execution counters are reset automatically at the same time the program is reset. A manual reset can be performed via context menu or command Profile.Reset. 

# Toggling Execution Counters

The display of execution counters can be toggled via the context menu. 

# 3.7.4.3 Execution Profile Tooltips

When hovering the mouse cursor over an execution counter, the execution profile of the affiliated source line or instruction is displayed within a tooltip: 

Fetched: number of times the instruction was fetched from memory. 

Executed: number of times the instruction was executed. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/606dd04bed53822df49f7a251897a308a07d9787a9b402db54fd1cf41541266b.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/5734f1bb064905d175d4d651d9367bc6adc52417df8c869950bb06e474028078.jpg)


The number of child entries that can be 

displayed for a table row can be limited via the User Preference Dialog. When table rows are not shown due to the display limit, an indication is displayed as shown on the right. 

# 3.8.2 Column Header

# Hiding Columns

Each table column has an entry in the context menu of the table header. When an entry is checked or unchecked, the corresponding table column is shown or hidden. The table header context menu can be opened by right-clicking on the table header. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/90706d6a48edf1c2d74c7e9bf7607cd74bd5c58f3074201378133311bdb27640.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/aa414618b196f95dc5eb8cbfb375cef62c559b5addd7f993dfa192e0d7be198a.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/46b4fdf3eaff129584378a5d5cc306838af1b5cce0d75007ac2db6c6371337fb.jpg)



Undocked disassembly window floating over the Main Window


# 3.9.3 Docking and Stacking Windows

Windows can be docked on the left, right or bottom side of the Main Window by dragging and dropping the window at the desired position. If a window is dragged and dropped over another window the windows are stacked. More than two windows can be stacked above each other. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/36d6155779078562d28cdbf3290b854eebf26f8932d8b24310b8cca27465c079.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/bb9764b388b5d8a5507e35dee404b7ed39c31ea8bf7503ade141d129565a2059.jpg)


An integer-type or boolean-type symbol expression that must be met in order for program execution to halt at the breakpoint. When option “trigger when true” is selected, the expression must evaluate to a non-zero value in order for the breakpoint to be triggered. When option “trigger when changed” is selected, the breakpoint is triggered each time the expression value changed since the last time the breakpoint was encountered. 

# Extra Actions

Specifies the additional actions that are performed when the breakpoint is hit. The provided options are a text message that is printed to the Console Window, a message that is displayed within a popup dialog and a script function that is executed (see Project Script on page 226). 

# Note

Due to hardware limitations, executing a script function is not supported for data break points. 

# 3.11.2 Code Profile Export Dialog

The Code Profile Export Dialog is provided to save the application’s code profile to a text or a CSV file (see Code Profile Window on page 106). 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/c26ef5146583c2f5efd2626b73e56353f0dd2c60691f2b1c79ffc416a3fc162f.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/8dc855e8f0375911ff1abc69c9c02e1620be2bb40021ef043a77dddbdb3918c1.jpg)


# Value Condition

The value condition pane enables users to specify the memory data value required to trigger the data breakpoint. The mask field specifies the bits of the memory data value which are to be ignored when evaluating the condition. A value mask of 0 performs an exact match against the value entered within the “Value” field. A value mask of 0xFFFFFFFF matches any value and has the same effect as selecting “Ignored”. The value condition can be disabled by checking the “Ignored” field. 

# 3.11.3.1 Applying Changes

By pressing the OK button, a data breakpoint with the specified attributes is set in target hardware and added to the Breakpoints/Tracepoints Window. In case the debugger is disconnected from the target, the data breakpoint is added to the Breakpoints/Tracepoints Window and scheduled to be set in target hardware when the debug session is started. 

# Note

Due to hardware limitations, executing a script function, as is available for source- or instruction breakpoints, is not supported for data break points. 

# 3.11.4 Debug Settings Dialog

The Debug Settings Dialog enables users to configure J-Link/J-Trace related settings, such as the target model and the debug interface. The choice of debug interfaces also includes the connection to a GDB server. Refer to Project Wizard on page 35 for a description of these settings. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/b2a2ca51234b6fd54912fb4d2457c13c0d3ebf5fb51a61b62da8a59579e46e88.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/104a23ed0ce47404cbe48514c852e8a327c615836d43a7e7e38d8e8e0b9d6a6b.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/2e13df0eefb7df676ec299d9a81bad15b165b6f2c59f163d82301057919f9f5e.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/247d2c276fd30dfdc4c33c494db47ef81eb5a084fc99fc43916f61cf19a20a69.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/f195a7a7558204ac793fa57367f75e450f410c46cdd095f0bb9732b1907d89be.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/bb12be5562beb49bbd9f8408d004ffdbb2bef9c5ec61f33488391d55d742d5a9.jpg)


ported values are 1, 2, 3, 4 and 8 bytes. This allows for memory being filled byte- wordor double-word wise, and also supports filling frame buffers encoding a color in 3 bytes. 

# Address

The start and end addresses (inclusive) of the memory area. 

# End Address / Size

The size of the memory area. 

# 3.11.9 Instruction Trace Export Dialog

The Instruction Trace Export Dialog is provided to save the current instruction trace record to a CSV file. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/4775fa2fb3f07d52b335e66005555fcfc63f002bde45a87e05233fb40517478b.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/2ac7956846c94007de9288e956d5f648a01365bab362bf7e21a0c1d5699ffb2b.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/9e2137b459683446bc4c0837a6266137210b4d58a99262da4bdf83813ac2f916.jpg)


# Snapshot Load Diagnostics

A requirement for the successful restoration of a debug session from a snapshot is that the snapshot settings match the project settings. In particular, the program file must binary-match the program file at the time the snapshot was saved. When any mismatches occur, the snapshot load diagnostics dialog will be shown to inform the user. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/af1125938f3f45fbba0cfc794d275f96bf970228d17959499255ddf566e0b363.jpg)


# 3.11.11.2 Save Snapshot

When opened in save mode, the snapshot dialog enables users to define what data will be saved to the snapshot. In particular, the dialog provides two sub-dialogs that allow to define what components of the system state, i.e. which target memory regions and registers, are to be saved. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/37d5037d7768f2f9aa42ab5fe94c5fd3ebadf229191afa3c5f8d8c736fe945e6.jpg)


The snapshot dialog can be opened in save mode from the Debug Menu or by executing command Debug.SaveSnapshot. 

# 3.11.11.3 Memory Selection

The “Memory Selection” sub-dialog of the snapshot dialog enables users to define the target memory regions to be stored to the snapshot. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/73967bd8933b26615f4e60c0149c604dd1af56b4f279758a4f3f3de3d6bd5ed9.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/34341923124b4ee2e19aa130158bb2ba6cabafd75423e7906ea95bdd89ecce6c.jpg)


Users may save CPU registers and peripheral registers to the snapshot, although only CPU registers will be automatically restored when the snapshot is loaded (see Advanced System Restore on page 215). 

# Save to Project

Applies changes persistently by writing them to the user file of the project. 

# Ok

Applies changes to the current session only. 

# 3.11.12 Semihosting Settings Dialog

The semihosting settings dialog enables users to conveniently edit any of the semihosting settings described in section Project.ConfigSemihosting on page 345. The dialog can be opened from the tools menu or the context menu of the Terminal Window (see Terminal Window on page 162). An elaborate description of Ozone’s semihosting facility can be found in section Semihosting on page 200. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/9031620ba3d0a6b9d695bc5504c7e2bf5d55850108cc4c63569c6b4fd80fe13b.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/e5d8f61c4675697e51fa70b9f7470fb17d06205c61615ad140cac3bca40cd9e7.jpg)


![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/526b61ae7b9e5951db28d5ac37ceb92e8053d00fd050b2955f74921f1fbd8182.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/083a6826540302b80fcade3fa1c690d3d5afdcc7d9ff0271798a3f0a82658ab0.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/ae53f8f27226342153fda2d5a09ce5c5917228c71fa9833b7a40e1722c2af180.jpg)


# 3.11.15.17 Specifying User Preferences Programmatically

Each setting provided by the User Preference Dialog is affiliated with an user action. User preference actions allow users to change the preference from a script function or at the command prompt. The table below gives an overview of the available user preference actions. 

<table><tr><td>User Preference Category</td><td>Affiliated User Action(s)</td></tr><tr><td>General Settings</td><td>Edit.Preference (see Edit.Preference on page 308)</td></tr><tr><td>Appearance Settings</td><td>Edit.Color (see Edit.Color on page 309) and Edit.Font (see Edit.Font on page 310)</td></tr></table>

# 3.11.16 Quick Find Widget

The Quick Find Widget is a pop-up screen that facilitates locating program symbols and text patterns. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/2e5c77e38667d7e7b5906cb6f2c251049f1b1386b161fc2e7fb5b175cfc0af9b.jpg)


![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/e919fa7c98f2e84d04f49554921fcb99db6d5b43800e57d511a5bf6c090b0c57.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/53b72ea8b8fa9f3e65ecc2284874d0e6aa90f67099d2e3a8170ad2a2ea175cbe.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/c4de7e65c98d3191964f1b0dc246b453ea0b51651bf9403d314b2dccaa2a973a.jpg)


text menu of the Breakpoint Window. 

# 4.1.3 Derived Breakpoints

Source breakpoints can be expanded in order to reveal their derived instruction breakpoints. 

# 4.1.4 Vector Catches

The list of supported vector catches and their states are shown within a separate table of the Breakpoint Window (see title figure). The context menu of this table hosts the following actions: 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/998908d1d2a474d7b4a9c014124afb45a312f0ae72b66f550fe685f3b8f5987d.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/1536976fe1ec8bdb30c398b2c0f4612ed342df132cf26bf2746c01860545a13f.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/935fa3f214ddae5fd174da9df65f1b298302d839bebaae9f91de151199b39763.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/33f231fb86c973b82a4794bc5f93e64ef573bd72e0f93241cf45c6c38717ac28.jpg)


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

<table><tr><td>Segment</td><td>Source Coverage</td><td>Instruction Coverage</td><td>Prognosis</td></tr><tr><td><img src="https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/c6a0efee7226d238355de922535e15885a409781a1980679cfc7374ddaa97c92.jpg"/></td><td>Percentage of source lines that are fully covered. Identical to the value displayed within the table cell.</td><td>Percentage of instructions that are fully covered. Identical to the value displayed within the table cell.</td><td>Little to no potential for optimization</td></tr><tr><td><img src="https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/401ca08cb4a90b4b5d3b0215b6be64fb408fba4f2cfbdcb2cb0c5cadd0be4435.jpg"/></td><td>Percentage of source lines that are partially covered</td><td>Percentage of instructions that are partially covered</td><td>Good potential for optimization</td></tr><tr><td></td><td>Percentage of source lines that are not covered</td><td>Percentage of instructions that are not covered</td><td>Potential for removal</td></tr></table>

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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/8135ea0d52881c282405c3cfa6061d887943d0273e831d723d19ec113027ff14.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/173cdbf8c21e6cbe65d7e73fda20d2a2e9cf47c84b49e1014e2599ae44d56029.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/eba6f34748f9a99d331c753a321ea27c17801a3c1bbc3ee32a469d410454602c.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/bc1b93fed75d830f6b479f9884be70ae5450a920c186f1ea16e9b3d12dfd4e28.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/2c2af16d76067cd594613ceb2c7b1a8a2f277a8829e162c1e2a50fa75f8e1111.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/b931eba984c3724708fba79ea06ddfb5683980fbe3a2d710a02ca95eac090f42.jpg)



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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/5ddb4486d819bc5c592dfd5d834197631054c12f491de87608b4943022172613.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/1e712c4e0f793b8b2c13823524024a3675e423a63a02246dd680d6a146a1926f.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/f6e26ba2d200e33bb1368b8ccd741b3fc4c0e62d3fc4ae3e3d3daa9295bbba7a.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/f1c434a632239afd1523f3d28eb14efb0ccff159acf7419f3c19b0ca55125e0c.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/f49a3d1016ed8871c11512db366c23b61affc8bcbed453c5559f397443d488ef.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/06f1e6444add7ea4df88d5f0139be9cf0d95f220c2a3e9a80e243a64e7239067.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/714a8e2c17453b2a3b58550b49fa6660200bafc357dcc7a887c2b2374dc76f16.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/88d402948e9822fc5e3d663c7bb76865c51df779f0ca525d19af7efd20d81656.jpg)


Opens the Fill Memory Dialog (see Memory Dialog on page 75) 

# Save Memory Data

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/295a5d632cc766321a72c6d0df1a9e7ecb7af39e51628953531e114f99fdf33b.jpg)


Opens the Save Memory Dialog (see Memory Dialog on page 75) 

# Load Memory Data

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/28d75c6ff2a0e4511c16af298476be6dcf08637bb8e5a6d18dc8dbe9cb59cbae.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/9d25524532c5e5e3e1e6922387ab9e40048686eae89a0395b3cdd40b9a1f0982.jpg)


# Toolbar

Toggles the display of the window’s toolbar. 

# 4.13.11 Multiple Instances

Users may add as many Memory Windows to the Main Window as desired. 

# 4.14 Memory Usage Window

Ozone’s Memory Usage Window displays the type of target memory content. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/37ada0d60818891656dbb633acd806a768c487e9ce992ba14c00ae78630f0144.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/ec0585d1bd09d5d87b007f403c111aed448cf1b7728f71a8c42570335d90a5c3.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/0a172a9aca01e8da2e6f1153dcdd9565b144c459158f661ae9220ef1e4aa96e9.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/3b7b2f382a1d8fe5535148460697e74276c903cec198c942052ac100d21df012.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/599db228c5231c62cabc934cfc8751ded063aea7a31fc5bf5055b2d9c148f2ed.jpg)


# 4.15.3 Context Menu

# Refresh

Refreshes the content of the page currently displayed in the respective SmartView window. 

# Reload Plugin

Reloads the JavaScript plugin. This action must be triggered in order for changes to the script file to take effect. 

# Edit Plugin

Opens the JavaScript source code file within the Source Viewer, where it can be edited. 

# Toolbar

Shows or hides the toolbar. Allows gaining some space in the vertical dimension for content display on the cost of the ability to switch to a different page. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/dcdfd8abe689c02ad6001f4a861601024711ae1cbd74c44815cc569c705e8fd6.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/fb4b64f5679eb64ec31f136c4f094beb5e04c4bb4965b81312cbab089f8f243b.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/c1d717fd81cf773c218f8f79280970ac534108a68b7089aac086d502158b09c8.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/2135dcc519d2276be8a135b16fd3e3d5bb82c3b47e3d19d17bef29de4ff9c02f.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/e68ca017a9671e59991abe1c6357b106eccd0763eda317b8d1de0e87cea29d92.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/c667e112fe316eb4fbd1efbfd2942c521edefabc6eca262ed477eb491e9de73a.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/b728415308d3ff3b7c6091a7ea1ca0850a78189bb34eed5cce561f2a4fbb52a4.jpg)


The document tab bar hosts a tab for each source code document that has been opened in the Source Viewer. The tab of the visible (or active) document is highlighted. Users can switch the active document by clicking on its tab or by selecting it from the tab bar’s dropdown button. The drop-down button is located on the right side of the tab bar. 

# 4.20.5.1 Tab Bar Context Menu

The tab bar’s context menu hosts actions that can be used to close documents, to select the active document within the operating system’s file explorer, and to reload the active document from disk. 

# 4.20.5.2 Tab Selection Widget

Shortcut Ctrl+Tab brings up the Source Viewer’s document tab selection widget. This widget facilitates the activation of document tabs. While the tab selection widget is visible, hotkeys Ctrl +Tab and Ctrl+Shift+Tab can be pressed to select the next or previous document tab, respectively. When the control key is released, the selected document is activated. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/0384d2bd32f5c393a59155c910906964a9f57cee1f19ac4f6f94c7e0debfcf6b.jpg)


# 4.20.6 Document Header Bar

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/549b75d9d84310f48151124e0cc7ab7eb00fa9c655266517103b40d45c7ac9e7.jpg)


The document header bar provides users with the ability to quickly navigate to a particular function within the active document. The header bar hosts two drop-down lists. The dropdown list on the left side contains all function scopes (namespaces or classes) present within the active document. The drop-down list on the right side lists all functions that are contained within the selected scope. When a function is selected, the corresponding source line is highlighted and scrolled into view. 

# 4.20.7 Symbol Tooltips

By hovering the mouse cursor over a variable, the variable’s value is displayed in a tooltip. Please note that this feature only works for local variables when the function that contains the local variable is the active function of the Local Data Window. A function can be activated by selecting it within the Call Stack Window. 

# 4.20.8 Expression Tooltips

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/0ad10784436525271c8b4a04437e9c9970341641e654f0489cb74f3a90740643.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/caf780938d7f15ed0d3fe483dff149096fd92610681a546cf851b6fb3e704176.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/7fc99b3bfa0fd9b642eae365a013ab74c17131a64fda97961e750171f6894b83.jpg)


# 4.20.15 Code Window

The Source Viewer shares multiple features with Ozone’s second code window, the Disassembly Window. Refer to Code Windows on page 53 for a shared description of these windows. 

# 4.20.16 Source Viewer Preferences

Section Source Viewer Settings on page 89 lists all user preference settings pertaining to the source viewer. 

# 4.21 Terminal Window

Ozone’s Terminal Window provides text transmission of textual information from and to the debuggee. Text output generated by the debugee is displayed in the terminal window. 

Non-printable control characters are either removed or transformed into octal C-stringsequences. ANSI escape sequences carrying color information are supported. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/9e718219453ec70c9974e9d3ad00df3bb176a86112c1eebf02c9fb3693cf529b.jpg)


# 4.21.1 Supported IO Techniques

The Terminal Window supports three communication techniques for transmission of textual data from the debugger to the debuggee and vice versa that are described in Terminal IO on page 200. 

# 4.21.2 Terminal Input

A debuggee may request user input via the Semihosting or RTT technique. RTT input requests are answered over the terminal prompt, while Semihosting input requests can be answered over the terminal prompt or alternatively over a popup dialog. 

This common debugging technique enables users to manipulate the program state at application-defined execution points and to observe the resulting runtime behavior. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/9db876887c7ab190c74ebf0790d3a6d2263d0d7333f67e5940711984cc81fe9c.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/73ee9245b6294530e05862f1ff3ec4cdf4ee59464046f3d4ea4aeba38c19c80d.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/3df30512d823c53460d2259f062302b1f233f9d863f1ccc3112f7ee9a8073a1c.jpg)


# 4.22.1 Overview

The timeline provides multiple interactive features that allow users to quickly understand the time course of the displayed data both on a broad and on a narrow time scale. 

The timeline is subdivided into 3 data panes: 

<table><tr><td>Position</td><td>Pane</td><td>Description</td></tr><tr><td>Top</td><td>Data</td><td>Displays the graphs of recorded variables and expressions</td></tr><tr><td>Middle</td><td>Power</td><td>Displays the target&#x27;s power consumption</td></tr><tr><td>Bottom</td><td>Code</td><td>Displays the course of the program&#x27;s call stack</td></tr></table>

The visibility of each pane can be toggled via the toolbar or the context menu. 

All data panes share a common time axis, or timescale. This enables users to e.g: 

compare the target’s power consumption against code execution 

• observe selected data state at a particular program execution point 

In the title figure, the debuggee switched 3 LED’s on and off in short succession. Traced variable NumLEDs was incremented or decremented each time an LED was switched on or off. As can be seen, the target’s power consumption is directly proportional to the number of active LEDs. The code pane shows multiple call stack transitions (shown as spikes). Zooming into one of the call stack transitions presents the following view: 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/d10ebbe1227a43114a950c5ff11e4e363ffd66b7dad8a8fc5eee71cf82fe87cc.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/12a8628e5d4ea795357bf6e1ca0c7c370622e1039a45a9d46d6e7cfb1c3208ec.jpg)



Task context highlighting within the Timeline Window.


# 4.22.6 Sample Cursor

The sample cursor marks the program execution point that is currently set within the PC aware debug information windows. This enables users to get a complete view of the program execution context for any position of the timeline plot. Conversely, changing the selection within one of the PC-aware debug windows also causes the sample cursor to adjust. 

The default color used for execution point highlighting is yellow and can be adjusted via command Edit.Color (see Edit.Color on page 309) or via the User Preference Dialog (see User Preference Dialog on page 86). 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/c56b0b702a5ed6d8ab91607d0def05540c07e65c9e71dd059a1467d2a7c9d047.jpg)



The sample cursor is synchronized with Ozone’s execution point aware debug windows.


# 4.22.6.1 Positioning the Sample Cursor

The sample cursor can be positioned by single click, drag & drop or the keys shown in the table below. In this table, “sample” refers to the data sample or instruction of the pane which has the input focus. 

<table><tr><td>Key</td><td>Description</td></tr><tr><td>Left/Right</td><td>Moves the sample cursor 1/5 grid spacing left or right</td></tr><tr><td>Shift + Left/Right</td><td>Moves the sample cursor 1 grid spacing left or right</td></tr><tr><td>Up/Dn</td><td>Moves the sample cursor to the previous/next sample</td></tr><tr><td>Page Up</td><td>Moves the sample cursor 1 page left</td></tr><tr><td>Page Down</td><td>Moves the sample cursor 1 page right</td></tr><tr><td>Home</td><td>Moves the sample cursor to the least recent sample</td></tr><tr><td>End</td><td>Moves the sample cursor to the most recent sample</td></tr></table>

# 4.22.6.2 Pinning the Sample Cursor

The sample cursor can be pinned to a fixed window position via context menu entry “Cursor”. When pinned to the window, the sample cursor will always stay visible regardless of any view modification. 

# 4.22.7 Hover Cursor

The hover cursor is a vertical line displayed below the mouse cursor that follows the movements of the mouse. At the intersection point of the hover cursor with each graph, a value box is displayed that indicates the graph’s signal value at that position. The figure below and the title figure give examples for the hover cursor. 

# 4.22.8 Time Reference Points

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/45bb56b8935884ac05475f282303d82c9406dc4f78b83d1899e201aaf406ae10.jpg)


To ease the measurement of time distances, the context menu provides an option to toggle a time reference at the position of the sample cursor. For each time reference, an additional label will be displayed next to the hover cursor that shows the time distance between the hover cursor and the time reference. 

# 4.22.9 Graph Legends

Each data pane provides a graph legend with a context menu: 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/645b064776dcce5e5b68a4f40101db8f099b46d67e04d5b912e170ee5c5f26db.jpg)


![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/5a615c9ab31ac339fd91504b769497fb841f406726769201454fb059cd17c89d.jpg)


The graph legend enables users to: 

show or hide individual graphs 

assign colors to graphs 

assign a vertical scale factor to graphs 

A graph legend can be freely moved within a pane. 

# 4.22.10 Toolbar

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/e789a5191c1e5b89d3e47d3073728040f7cc91599d8eeb9281cd54061aba82a9.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/a648d5207f029e3f7423265c62e7f21f967bdcec6306517e636ad8d75daf09a7.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/d6ad4d911c309f0869824c5b5be311d1bc58ae744848ac7474174335536dca0d.jpg)


Adding an offset to the data graph’s position on the time axis allows aligning the rising edge with the code that changes the variable and toggles the LED. 

To do so, first set the cursor onto the rising edge in the power pane by clicking onto that rising edge. Once the cursor is in place, open the context menu of the data pane and select “Set Offset to Code”. A 2nd cursor, the offset cursor, will appear and the area between the two cursors will be highlighted. In addition, below the code pane, a text is displayed which shows the available options. 

Move the offset cursor to the respective place in the code pane. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/35f5e5a81c8c638d11942b6837b7ebffefe3bdb52f186539d64979e34e17189d.jpg)


Once the offset cursor is in the correct place, press the [Enter] key. Now the offset will be applied to the data pane and the rising edge will be aligned with the respective code. Please note that the offset is applied only to the data graph since the context menu was opened for the data pane. In order to specify an offset for the power graph please follow the same steps but open the context menu for the power pane. 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/fcca5f2d7659e18a8273b22a31e7716bc184cdd62c34bbe6b947071d0d8261f8.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/521f893c738e1008c04d2c6fa843a78b003b8b26b82b911af370409666573ea3.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/473d165c98913aa0578dbc3d73325e9b64a684b5f70595b78111aee16ba93e65.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/35270a6d60c4ae38e2fe414d44757d824b60025c47d1dcf35df72ddf72ad5b00.jpg)


Download & Reset Program 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/0459f1575d4f38579b08ea1980ee17d5fc7ff1a01d88657f3eb774638b70e833.jpg)


Attach to Running Program 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/295f2d8f4f01fa9e8acd9ae7aca12765ad878f32b0d93be82de93a79bc9743c9.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/356e979333c951f913e3d781d546dde88c148deaa61c447135928028ce9c479f.jpg)


Reset & Break At Symbol 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/49996563d10bfcfd9529dcf303ec34246ba890a91a48eb78ae35ae5b78b7c19d.jpg)


Reset & Halt 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/c8480faf793cc9ca04e2363d3db984153279956c4f72e47b543bbd9163f89670.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/261fd07ab61ea2f4e17c535e8a330b23917119b5038eec8c2dca328a20e377c4.jpg)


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

![image](https://cdn-mineru.openxlab.org.cn/result/2026-05-29/acb95d11-f3a6-42d9-9a06-c3e9c12c08b9/038724e7fe21a7bcd7aba9f8d10089bc257dccd19d432ffc7179301d14c36195.jpg)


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