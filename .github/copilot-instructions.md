# Copilot Instructions

## Project Overview

**Pinball Trainer Plus** is a game trainer for **3D Pinball for Windows - Space Cadet** (`pinball.exe`). Built with Object Pascal in Borland Delphi 7, it reads and writes the game's process memory in real time to modify score, ball count, flipper force, cheat flags, and game speed. A companion DLL implements a speed hack by hooking three Windows timing APIs at runtime, patching the first 5 bytes of each with a `JMP` to custom replacement functions. Development was discontinued on 2013-03-28 and the repository is preserved as a historical reference.

Use these notes for orientation; where they and the source files disagree, the source files are current.

## Working Effectively

### Prerequisites

- **Borland Delphi 7** with the **AlphaControls** component suite installed. Later compilers are not drop-in: the DLL reads the trainer's globals at fixed addresses from the Delphi 7 build, and `InjectDll` writes `string` as one byte per character for `LoadLibraryA`
- **Windows XP/7** (32-bit environment — the trainer targets a 32-bit address space)
- **3D Pinball for Windows - Space Cadet** installed (the bundled installer can be extracted by the trainer itself)

### Bootstrap and Build the Project

There is no automated build system or package manager. Builds are done manually inside the Delphi IDE:

1. Open `SpeedHack/SpeedHack.dpr` in Delphi 7 and compile to produce `SpeedHack.dll`
2. Open `PTP.dpr` in Delphi 7 and compile to produce the trainer executable

Run `Clear.bat` in the root and `SpeedHack/Clear.bat` in `SpeedHack/` to remove Delphi IDE and compiler intermediates (`.dcu`, `.~??` backups, `.cfg`, `.dof`, `.dsk`, etc.) before a clean rebuild; neither deletes the built `.exe` or `.dll`.

`UPTP.pas` links the committed `Resources/SpeedHack.res`, not the freshly compiled `SpeedHack.dll`, so a DLL change reaches the trainer only after that resource is rebuilt.

There is no automated test suite. CI in `.github/workflows/` delegates to `rios0rios0/pipelines`: `checks.yaml` runs the shared pull-request checks, `release.yaml` tags releases, and `claude-review.yaml` / `claude-mention.yaml` run Claude PR review and `@claude` mention responses.

## Repository Structure

```
pinball-trainer-plus/
├── .changes/
│   └── unreleased/                # chlog fragments; CHANGELOG.md is generated from them
├── .github/
│   ├── CODEOWNERS                 # Code owners (every path requires @rios0rios0)
│   ├── copilot-instructions.md    # This file
│   ├── skills/
│   │   └── code-review/
│   │       └── SKILL.md           # Copilot code-review skill tailored to this repo
│   └── workflows/
│       ├── checks.yaml            # Pull-request checks (delegates to rios0rios0/pipelines)
│       ├── release.yaml           # Release tagging (delegates to rios0rios0/pipelines)
│       ├── claude-review.yaml     # Claude automated PR review
│       └── claude-mention.yaml    # @claude mention responder
├── .gitignore
├── AGENTS.md                      # Instructions shared by every coding agent
├── CLAUDE.md                      # Imports AGENTS.md for Claude Code
├── PTP.dpr                        # Main application entry point (Delphi project file)
├── PTP.res                        # Compiled project resources
├── UPTP.pas                       # Main form unit — trainer logic, memory R/W, DLL injection
├── UPTP.dfm                       # Main form visual layout (Delphi Form Designer file)
├── SpeedHack/
│   ├── Clear.bat                  # Cleanup script for SpeedHack build intermediates
│   ├── SpeedHack.dpr              # Speed hack DLL (full implementation)
│   ├── SpeedHack.res              # DLL compiled resources
│   └── USpeedHack.pas             # Unused inline-asm variant (referenced by neither project)
├── Resources/
│   ├── SpeedHack.res              # Embedded SpeedHack.dll resource (linked into the EXE)
│   └── Installer.res              # Embedded Pinball installer resource
├── Imgs/
│   └── Icon.ico                   # Application icon
├── CHANGELOG.md
├── Clear.bat                       # Cleanup script for Delphi build intermediates
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

### Key Source Files

| File | Purpose |
|---|---|
| `UPTP.pas` | All trainer logic: process detection, memory read/write, DLL injection, UI event handlers, freeze timers |
| `SpeedHack/USpeedHack.pas` | Unused alternative speed hack implementation (the inline x86 `asm` variant; not referenced by either project) |
| `PTP.dpr` | Application entry point; references `UPTP` and links resources |
| `SpeedHack/SpeedHack.dpr` | Speed hack DLL: full implementation including API hooking via 5-byte `JMP` patches (direct pointer writes, no inline asm), trainer IPC, and timing loop |
| `UPTP.dfm` | Delphi form layout — edit in the Delphi IDE form designer |

## Technology Stack

| Layer | Technology |
|---|---|
| Language | Object Pascal (Borland Delphi 7) |
| UI Framework | VCL (Visual Component Library) |
| UI Skinning | AlphaControls component suite (`sSkinManager`, `sTrackBar`, `sCheckBox`, etc.) |
| Windows API | `ReadProcessMemory`, `WriteProcessMemory`, `OpenProcess`, `CreateRemoteThread`, `VirtualAllocEx`, `CreateToolHelp32SnapShot` |
| Low-level | Runtime code patching — first 5 bytes of each hooked API overwritten with a `JMP` (`$E9`) via direct pointer writes |
| DLL injection | `LoadLibraryA` called via `CreateRemoteThread` in the target process |
| Embedded resources | Delphi `{$R …}` directives to bundle `SpeedHack.dll` and the Pinball installer |
| Target platform | Windows XP/7, 32-bit |

## Architecture and Design Patterns

### Main Application (`UPTP.pas`)

The entire trainer is implemented as a single VCL form class `TFrmPTPPrincipal`. Key responsibilities:

- **Process detection** — A polling timer (`TmrAtualiza`) looks for the game window by class name `1c7c22a0-9576-11ce-bf80-444553540000` (`FindWindow`) and enables/disables all UI controls accordingly; `GetProcessIDbyName()` walks a `CreateToolHelp32SnapShot` snapshot to get the PID of `pinball.exe`, which the timer then opens with `OpenProcess`.
- **Memory read/write** — `WriteMemoryBytes()` wraps the read-base / add-offset / `WriteProcessMemory` sequence; there is no `ReadMemoryBytes` helper — reads for display are done inline with `ReadProcessMemory` in `TmrAtualizaTimer`. Pointer chains are followed by reading a base address and adding a fixed offset (e.g. score: base `$01025040` + offset `$52`).
- **Freeze timers** — `TmrFreezePontos` and `TmrFreezeBolas` continuously rewrite the desired score/ball-count values to prevent the game from changing them.
- **DLL injection** — `sBtbtnSetarClick` extracts `SpeedHack.dll` from the embedded resource into the current directory with `CreateResource()` (skipped when that file already exists, so an existing DLL there is injected instead), then calls `InjectDll()`, which allocates memory in the target process with `VirtualAllocEx`, writes the DLL path with `WriteProcessMemory`, and creates a remote thread that calls `LoadLibraryA`.
- **Trainer–DLL communication** — After injection, the DLL finds the trainer's window (`TFrmPTPPrincipal`) and reads three variables from hard-coded absolute addresses in the trainer's own process memory: `SpeedHackSpeed` (acceleration multiplier), `SpeedHackSleep` (thread sleep interval), `SpeedHackActiv` (active flag). Renaming the form class, or any change that moves those globals in the compiled trainer, breaks the speed hack.

### Speed Hack DLL (`SpeedHack.dpr`)

The DLL patches three Windows timing functions in-process:

1. Saves the original first 5 bytes of `GetTickCount`, `timeGetTime`, and `QueryPerformanceCounter`
2. Overwrites the first 5 bytes with an `E9` (JMP) instruction redirecting to custom replacements
3. A background thread increments a virtual tick counter using the configured multiplier
4. Hooked functions return the virtual tick value instead of real system time, causing the game to run faster or slower

### Key Memory Addresses

| Feature | Base Address | Offset |
|---|---|---|
| Score (pointer chain) | `$01025040` | `$52` |
| Ball count (pointer chain) | `$01025040` | `$146` |
| Flipper force — primary (4 pointer chains) | `$010236E4`, `$010236EC`, `$010236F4`, `$010236FC` | `$4E` each |
| Flipper force — secondary (3 pointer chains) | `$01023758`, `$01023760`, `$01023768` | `$4E` each |
| Cheat flag | `$01024FF8` | — |
| Death counter flag | `$01025044` | — |

## Build Commands

All builds are performed manually inside the Delphi 7 IDE. There are no command-line build scripts.

| Step | Action |
|---|---|
| Build SpeedHack DLL | Open `SpeedHack/SpeedHack.dpr` → **Project › Compile** |
| Build trainer EXE | Open `PTP.dpr` → **Project › Compile** |
| Clean build intermediates | Run `Clear.bat` in the root and `SpeedHack/Clear.bat` in `SpeedHack/` |

## Testing

There is no automated test suite. Validation is done manually:

1. Build both projects (SpeedHack DLL first, then the main application).
2. Install or launch **3D Pinball for Windows - Space Cadet**.
3. Run the trainer; verify that controls become enabled once `pinball.exe` is detected.
4. Exercise each feature: score/ball modification, freeze locks, flipper force sliders, cheat toggle, death counter toggle.
5. Test the speed hack: enable it and observe the game running faster/slower.
6. Test the built-in installer: click the install button and verify the Pinball installer launches.

## Coding Conventions

- **Type prefix** — all type declarations use `T` prefix (e.g. `TFrmPTPPrincipal`).
- **Constants** — use `SCREAMING_SNAKE_CASE` (e.g. `ADDRESS_SCORE`, `OFFSET_BALL`).
- **Variables** — use `PascalCase` or `camelCase` (e.g. `PHandle`, `SpeedHackSpeed`, `CETick64`).
- **UI controls** — AlphaControls-skinned controls are prefixed with `s` (e.g. `sTrckbr1`, `sChkFreezeBolas`, `sEdtSpeed`).
- **Procedures/functions** — `PascalCase` verbs (e.g. `GetProcessIDbyName`, `InjectDll`, `WriteMemoryBytes`).
- **Language mix** — the original identifiers, comments, and UI strings mix Portuguese (pt-BR) and English; leave them as they are. New documentation is in English.
- **Encoding** — `UPTP.pas` is Windows-1252, not UTF-8; saving it as UTF-8 corrupts the Portuguese UI strings.
- **Resource directives** — use `{$R *.res}` and `{$R Resources\SpeedHack.res}` to link compiled resources.
- **Error handling** — wrap memory operations in `try…except` blocks; do not let unhandled exceptions propagate to the user.
- **Hard-coded addresses** — memory addresses are stored as `DWORD` constants in hexadecimal (e.g. `$01025040`). Document any new addresses in a comment explaining what they point to.

## Development Workflow

Because this project is discontinued, changes should be limited to documentation, resource updates, or historical corrections.

1. Create a feature branch:
   ```bash
   git checkout -b chore/my-change
   ```
2. Open the relevant `.pas` or `.dfm` file in Delphi 7 and make changes.
3. Build and test manually (see above).
4. Commit as `type(scope): message` in simple past tense, e.g. `fix(score): updated the score memory address`.
5. Open a pull request against `main`.

## Common Tasks

| Task | How |
|---|---|
| Change a memory address | Update the relevant constant in `UPTP.pas` and the matching address in the Features list of `README.md` |
| Add a new freeze target | Add a new timer in the VCL form, hook it to `WriteMemoryBytes` calls |
| Update the speed hack | Edit `SpeedHack/SpeedHack.dpr`, recompile it, re-embed the resulting DLL into `Resources/SpeedHack.res` |
| Replace the bundled installer | Rebuild `Resources/Installer.res` from the new installer binary |
| Remove build intermediates | Run `Clear.bat` and `SpeedHack/Clear.bat` |

## Troubleshooting

- **Controls remain disabled** — `pinball.exe` is not running or the window class name has changed. Verify the process is in the Task Manager and that the class name constant in `UPTP.pas` is correct.
- **`ReadProcessMemory` / `WriteProcessMemory` fails** — The trainer may need to be run as Administrator. Ensure the process handle is opened with `PROCESS_ALL_ACCESS`.
- **DLL injection fails** — Ensure `SpeedHack.dll` was extracted correctly to disk. Check the path passed to `LoadLibraryA` and that `VirtualAllocEx` succeeded.
- **Speed hack has no effect** — The DLL may not have been loaded, or the hooked functions' addresses may have changed in a different version of `kernel32.dll` / `winmm.dll`. Verify with a debugger that the 5-byte JMP patch was applied.
- **Build error: missing AlphaControls components** — Install the AlphaControls suite into the Delphi 7 component palette before compiling.
- **`Clear.bat` removes too much** — Review the script contents before running; it deletes specific file extensions produced by the Delphi compiler.

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
