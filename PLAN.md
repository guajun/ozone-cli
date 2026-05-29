# ozone-cli plan

Goal: a small Go CLI that treats SEGGER Ozone as a `.jdebug` script runner for agent-friendly embedded debugging.

## Principles

- Generate auditable `.jdebug` files instead of driving Ozone's GUI.
- Use console logs and exported CSV/binary files as command outputs.
- Keep an `eval` interface stable so a future online backend can replace one-shot Ozone launches.
- Never download, erase, or write target memory unless explicitly requested.

## Commands

```bash
ozone-cli eval \
  --device STM32H750VB \
  --elf path/to/app.elf \
  --script 'Util.LogHex("PC=", Target.GetReg("PC"));'

ozone-cli sample \
  --device STM32H750VB \
  --elf path/to/app.elf \
  --expr uwTick \
  --rate 1000 \
  --duration 5s \
  --out uwTick.csv

ozone-cli make-project \
  --device STM32H750VB \
  --elf path/to/app.elf \
  --out app.jdebug

ozone-cli run app.jdebug
```

## Go package layout

```text
cmd/ozone-cli/main.go
internal/ozone/path.go        # Windows/WSL path conversion
internal/ozone/template.go    # jdebug templates
internal/ozone/run.go         # launch Ozone.exe and wait
internal/ozone/logparse.go    # parse AGENT_RESULT blocks and errors
internal/ozone/safety.go      # block dangerous commands by default
```

## Path handling

Support both Windows and WSL callers:

- WSL input: `/mnt/c/Users/.../app.elf`
- Ozone script path: `C:/Users/.../app.elf`
- Ozone executable default: `C:/Program Files/SEGGER/Ozone/Ozone.exe`

On WSL, invoke via PowerShell:

```bash
powershell.exe -NoProfile -Command "Start-Process -FilePath 'C:\Program Files\SEGGER\Ozone\Ozone.exe' -ArgumentList 'C:\path\run.jdebug' -Wait"
```

## One-shot eval template

```c
void OnProjectLoad(void) {
  Project.SetDevice("{{.Device}}");
  Project.SetHostIF("{{.HostIF}}", "{{.ProbeID}}");
  Project.SetTargetIF("{{.TargetIF}}");
  Project.SetTIFSpeed("{{.Speed}}");
  Project.SetConsoleLogFile("{{.LogPath}}");
  File.Open("{{.ELF}}");
  Debug.Start();
}

void OnStartupComplete(void) {
  Util.Log("AGENT_RESULT_BEGIN");
  {{.Body}}
  Util.Log("AGENT_RESULT_END");
  File.Exit();
}
```

## Data sampling template

```c
void OnProjectLoad(void) {
  Project.SetDevice("{{.Device}}");
  Project.SetHostIF("{{.HostIF}}", "{{.ProbeID}}");
  Project.SetTargetIF("{{.TargetIF}}");
  Project.SetTIFSpeed("{{.Speed}}");
  Project.SetConsoleLogFile("{{.LogPath}}");
  File.Open("{{.ELF}}");

  Edit.SysVar(VAR_HSS_SPEED, {{.RateHz}});
  Window.Show("Data Sampling");
  Window.Add("Data Sampling", "{{.Expression}}");
  Window.WaitForUpdateComplete(5000);
  Debug.Start();
}

void OnStartupComplete(void) {
  Edit.SysVar(VAR_HSS_SPEED, {{.RateHz}});
  Debug.Continue();
  Util.Sleep({{.DurationMs}});
  Debug.Halt();
  Window.WaitForUpdateComplete(10000);
  Export.DataGraphs("{{.CSVPath}}");
  File.Exit();
}
```

## Safety model

Default allowed:

- `File.Open`
- `Debug.Start`, `Debug.Halt`, `Debug.Continue`, `Debug.Reset` if user requested runtime control
- `Target.GetReg`, `Target.Read*`, `Target.SaveMemory`
- `Window.*`, `Export.*`, `Edit.SysVar(VAR_HSS_SPEED, ...)`

Require `--allow-write` or explicit confirmation:

- `Debug.Download`
- `Target.EraseChip`
- `Target.Write*`
- `Target.FillMemory`
- `Target.PowerOn`
- arbitrary `Exec.Command`

## Initial milestones

1. Implement `ozone-cli run` and path conversion.
2. Implement `ozone-cli eval` with log parsing.
3. Implement `ozone-cli sample` for Data Sampling CSV export.
4. Add tests for template rendering and safety checks.
5. Add GitHub Actions for Go build on Windows/Linux.
