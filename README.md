# Simply RevEng

**Reverse engineering with local AI, for Windows.** Simply RevEng decompiles Java archives (JAR, WAR, EAR, class
files), .NET assemblies and native Windows programs (EXE and DLL, 32-bit and 64-bit), then uses **language models
that run on your own PC** to propose meaningful names for the functions, variables and classes the decompiler had to
invent. Nothing changes until you accept a proposal, and every step is logged.

For native programs it goes further: it rebuilds Ghidra's output as a **Visual Studio project** that compiles, links
and runs like the original, and fixes the compiler errors that remain. For Java and .NET it writes a **buildable
project** (Maven with `pom.xml`, Maven Wrapper and `build.cmd`; a `.sln` and `build.cmd` for .NET) so you can get a
JAR, WAR or assembly back.

![Simply RevEng renaming a native program: the project tree with pending proposals, the Guide pane with steps 1 to 8, and two LLM sessions on a local model](https://raw.githubusercontent.com/Ramesh-Mokkapati/SimplyRevEng-Releases/main/images/overview.png)

Native Windows x64 application (C++ and MFC) with a ribbon, a step-by-step **Wizard** for first-time use, and a
Guide pane that walks through the eight steps from choosing a binary to opening the results in your IDE.

**Analyze only binaries you own or are authorized to reverse engineer.** Every project records that confirmation
in its `audit.log`.

## Contents

- [Download](#download)
- [What gets installed](#what-gets-installed)
- [Installing](#installing)
- [What it does](#what-it-does)
- [Your data and privacy](#your-data-and-privacy)
- [Known limitations](#known-limitations)

## Download

**[Download Simply RevEng setup for Windows (64-bit)](https://github.com/Ramesh-Mokkapati/SimplyRevEng-Releases/releases/latest/download/SimplyRevEng-setup-x64.exe)**, or the
[portable zip](https://github.com/Ramesh-Mokkapati/SimplyRevEng-Releases/releases/latest/download/SimplyRevEng-win64.zip).

Latest version: **not released yet**. No account is needed to download.
[All versions and release notes](https://github.com/Ramesh-Mokkapati/SimplyRevEng-Releases/releases).

**Needs:** Windows 10 or 11, 64-bit; about 3 GB of disk space for the program and its tools, and more for the AI
models you choose. The portable zip also needs the
[Microsoft Visual C++ 2015-2022 Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe) and a
separate [Simply AI](https://github.com/Ramesh-Mokkapati/SimplyAI-Releases/releases/latest) installation.

## What gets installed

| | Simply RevEng | Simply AI |
| --- | --- | --- |
| What it is | The decompile, rename and export application, with Ghidra, a JDK, the Java decompilers (Vineflower, CFR) and the GhidraMCP bridge | A separate application that runs AI models on your PC (Chat, Manager and a local service shared by Simply applications) |
| Where | `C:\Program Files\Simply RevEng` | `C:\Program Files\Simply AI` |
| Shortcuts | Start menu | Start menu, and Simply AI Chat on the desktop |
| Comes with | The setup, the MSI and the portable zip | The setup only, downloaded from [SimplyAI-Releases](https://github.com/Ramesh-Mokkapati/SimplyAI-Releases/releases/latest) while it runs |
| Removing it | Windows Settings > Apps. Your projects and settings are kept. | Separately, in Windows Settings > Apps. It stays when you remove Simply RevEng. |

The setup adds Simply AI when it is missing. AI models are **not** included: you choose and download them yourself
in **Tools > Model Manager**, and they can be several gigabytes. Neither program is code-signed yet.

## Installing

1. Run [the setup](https://github.com/Ramesh-Mokkapati/SimplyRevEng-Releases/releases/latest/download/SimplyRevEng-setup-x64.exe). It needs
   administrator rights, installs Simply RevEng, and, if Simply AI is not installed yet, downloads it, checks its
   SHA-256 and installs its latest version. Without a network, Simply RevEng still installs; run the setup again
   later to add Simply AI. (Or use the `.msi` from the [releases page](https://github.com/Ramesh-Mokkapati/SimplyRevEng-Releases/releases/latest)
   for Simply RevEng alone: `msiexec /i SimplyRevEng-<version>-win64.msi /qn /norestart`.)
2. Start **Simply RevEng**. The **Wizard** opens: choose the binaries, whether to rename with a local model, how
   much to accept automatically, and whether to export a buildable project when it finishes.
3. Windows may show *Windows protected your PC*, because the program is not code-signed yet. Click **More info**,
   then **Run anyway**.

**Checking the download:** every file on the releases page has a `.sha256` file next to it. In PowerShell,
`Get-FileHash SimplyRevEng-setup-x64.exe` should show the same value.

**.NET inputs** also need the [.NET SDK](https://dot.net). Simply RevEng installs the decompiler (`ilspycmd`) for you
the first time you decompile an assembly, but not the SDK itself.

## What it does

| Area | What you get |
| --- | --- |
| Decompiling | Java with Vineflower and CFR, .NET with ilspycmd, native code with Ghidra (headless) |
| Renaming | Several local model sessions read the decompiled code and propose names. Proposals wait in the Review pane; you can accept, reject, ask for alternatives, or let names above a confidence level apply by themselves |
| Native to Visual Studio | The decompiled functions are grouped into source files, with headers and a solution that builds in Debug and Release; remaining compiler errors are fixed by a ladder of local (and, only if you allow it, cloud) models |
| Java and .NET export | A Maven project (`pom.xml`, Maven Wrapper, `build.cmd`) or a `.sln` with `build.cmd`, with a build check and a report |
| Wizard and Guide | A five-page wizard for first use; a Guide pane that shows what to do next |
| Audit | Every authorization, decision and change is logged in the project's `audit.log` |

![The Review pane with proposed names](https://raw.githubusercontent.com/Ramesh-Mokkapati/SimplyRevEng-Releases/main/images/review-pane.png)

![A stitched native program as Visual Studio sources](https://raw.githubusercontent.com/Ramesh-Mokkapati/SimplyRevEng-Releases/main/images/stitched-source.png)

## Your data and privacy

- Binaries, decompiled code and proposals stay on your PC (projects are under `C:\RevEng\work`).
- Models run locally through Simply AI. Cloud models are **off** unless you turn them on, in the Wizard or under
  **Tools > Cloud Models**; only then is decompiled code sent to the provider you chose.
- The setup's only network use is downloading Simply AI from this organisation's public releases. Simply RevEng
  checks the download's SHA-256 before it installs anything.

## Known limitations

- Windows 10/11 x64 only. Neither program is code-signed yet.
- The quality of the proposed names depends on the model; larger models do better. Always review before accepting
  names for code you will ship.
- Mixed-mode .NET assemblies are decompiled for their managed part only.
- Obfuscated or packed binaries may need unpacking first.

Questions and problems: please open an issue on this repository.
