<!-- LTeX: language=nl -->

# Rust en IDE installeren op windows (Week 7)

Alles wordt uitgevoerd in de pwowershell

## git
Mocht je nog geen git hebben geinstalleerd dan kun je dit doen met het commando
```powershell
PS > winget install git
```

## ms build tools
```powershell
PS > winget install --id Microsoft.VisualStudio.2019.BuildTools
```

open VisualStudio installer -> modify build tools -> individual components -> selecteer "MSVC v142 - vs 2019 C++ x64/x86 build tools" en "C++ CMake tools for Windows"

Eventueel de computer opnieuwe opstarten als hierom wordt gevraagd.

## Visual studio code

```powershell
PS > winget install --id Microsoft.VisualStudioCode
```

Installeer ook de VS Code extenties:
- rust-analyzer
- cortex-debug

## Rust zelf

```powershell
PS > winget install --id Rustlang.Rustup
```

# Embedded software installeren (Week 8)

## ARM cross compiler en GDB

```powershell
PS > winget install --id Arm.GnuArmEmbeddedToolchain
```

## cargo generate

Download laatste windows release van https://github.com/cargo-generate/cargo-generate/releases
Pak cargo-generate.exe uit naar ~\.rustup\toolchains\stable-x86_64-pc-windows-msvc\bin

## openocd

Dowload laatste windows versie van https://github.com/xpack-dev-tools/openocd-xpack/releases/
Pak ergens uit, voeg bin map toe aan pad. (tijdelijk met `PS> env:PATH += ';C:/mijn/pad/bin' `)

# Project importeren en debuggen

```powershell
PS > cargo generate --git https://bitbucket.org/HR_ELEKTRO/rts10_projects.git rust_quick_start
Project Name : rust-quick-start
PS > rustup target add thumbv7em-none-eabihf
PS > cd rust-quick-start
PS > cargo build --example hello
```
Als dat compileert dan kun je de repositry folder openen in VS Code. Met F5 wordt de firmware naar de STM32 geschreven en kun je het debuggen.
