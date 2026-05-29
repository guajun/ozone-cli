# Ozone raw `.jdebug` scripting skill

Use SEGGER Ozone as a script runner by generating a temporary `.jdebug` file, launching Ozone with it, writing results to a console log or CSV, then exiting with `File.Exit()`.

## Basic pattern

```c
void OnProjectLoad(void) {
  Project.SetDevice("STM32H750VB");
  Project.SetHostIF("USB", "");
  Project.SetTargetIF("SWD");
  Project.SetTIFSpeed("4000 kHz");
  Project.SetConsoleLogFile("C:/path/to/run.log");
  File.Open("C:/path/to/firmware.elf");

  Debug.Start();
}

void OnStartupComplete(void) {
  // Target is connected and startup sequence completed here.
  Util.Log("agent: startup complete");

  // Do debug work here.

  File.Exit();
}
```

Use `OnStartupComplete()` for commands that require a live target. `Debug.Start()` and `Debug.Connect()` are asynchronous; commands immediately after them may run before the target is connected.

## Logging results

Use `Util.Log` and `Util.LogHex` for machine-readable output:

```c
Util.Log("AGENT_RESULT_BEGIN");
Util.LogHex("PC=", Target.GetReg("PC"));
Util.LogHex("halted=", Debug.IsHalted());
Util.Log("AGENT_RESULT_END");
```

## Data Sampling at 1 kHz

`DataGraph.Add("expr")` is not available in project scripts. Use `Window.Add` instead.

```c
void OnProjectLoad(void) {
  Project.SetDevice("STM32H750VB");
  Project.SetHostIF("USB", "");
  Project.SetTargetIF("SWD");
  Project.SetTIFSpeed("4000 kHz");
  Project.SetConsoleLogFile("C:/path/to/sample.log");
  File.Open("C:/path/to/firmware.elf");

  Edit.SysVar(VAR_HSS_SPEED, 1000); // 1 kHz data sampling
  Window.Show("Data Sampling");
  Window.Add("Data Sampling", "uwTick");
  Window.WaitForUpdateComplete(5000);

  Debug.Start();
}

void OnStartupComplete(void) {
  Edit.SysVar(VAR_HSS_SPEED, 1000);
  Debug.Continue();
  Util.Sleep(5000);
  Debug.Halt();

  Window.WaitForUpdateComplete(10000);
  Export.DataGraphs("C:/path/to/uwTick.csv");
  File.Exit();
}
```

Expected CSV shape:

```csv
Index,Time,uwTick
0,0.000000,0
1,0.001000,0
2,0.002000,1
```

## Useful commands

```c
File.Open("C:/path/app.elf");
Debug.Start();
Debug.Halt();
Debug.Continue();
Debug.Reset();
Target.GetReg("PC");
Target.ReadU32(0x20000000);
Target.SaveMemory("C:/path/sram.bin", 0x20000000, 4096);
Window.Show("Data Sampling");
Window.Add("Data Sampling", "symbolOrExpression");
Export.DataGraphs("C:/path/data.csv");
Edit.SysVar(VAR_HSS_SPEED, 1000);
File.Exit();
```

## Safety

Do not emit destructive commands unless the user explicitly asks:

```c
Debug.Download();
Target.EraseChip();
Target.FillMemory(...);
Target.WriteU32(...);
Target.PowerOn(...);
```

Prefer read-only inspection first. If a script connects to hardware, say whether it downloads/erases flash. For sampling scripts, prefer opening the ELF and attaching/running without `Debug.Download()` unless flashing is requested.
