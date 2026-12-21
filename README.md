# Vitte

**An experimental statically typed programming language and native compiler.**

[Website](https://vitte-lang.org/) · [Documentation](https://vitte-lang.org/getting-started/) · [Language reference](https://vitte-lang.org/language/reference/) · [Downloads](https://vitte-lang.org/downloads/) · [Compiler source](https://github.com/vitte-lang/vitte)

[![Linux installer workflow](https://img.shields.io/github/actions/workflow/status/vitte-lang/vitte/installer-linux.yml?branch=main&label=Linux%20installer%20CI)](https://github.com/vitte-lang/vitte/actions/workflows/installer-linux.yml)
[![macOS installer workflow](https://img.shields.io/github/actions/workflow/status/vitte-lang/vitte/installer-macos.yml?branch=main&label=macOS%20installer%20CI)](https://github.com/vitte-lang/vitte/actions/workflows/installer-macos.yml)
[![Windows installer workflow](https://img.shields.io/github/actions/workflow/status/vitte-lang/vitte/installer-windows.yml?branch=main&label=Windows%20installer%20CI)](https://github.com/vitte-lang/vitte/actions/workflows/installer-windows.yml)
[![GitHub stars](https://img.shields.io/github/stars/vitte-lang/vitte?style=flat)](https://github.com/vitte-lang/vitte/stargazers)
[![Latest release](https://img.shields.io/github/v/release/vitte-lang/vitte?include_prereleases&label=latest%20release)](https://github.com/vitte-lang/vitte/releases)

## Project

Vitte is a work in progress. Its compiler is written in C11, parses the current
Vitte syntax, lowers programs to QBE intermediate language, and uses a native C
toolchain to produce executables. The compiler, runtime, package manager, and
editor tooling continue to evolve. The documentation records supported syntax,
platform evidence, and known limitations.

Programs use `.vit` source files; library modules use `.vitl`. The command-line
driver supports project creation, checking, building, running, package
management, and compiler diagnostics. Native builds require a compatible QBE
target and a host C toolchain.

## Get started

- [Install Vitte and compile a first program](https://vitte-lang.org/getting-started/)
- [Read the language reference](https://vitte-lang.org/language/reference/)
- [Explore compiler architecture and limitations](https://vitte-lang.org/compiler/)
- [Check platform compatibility](https://vitte-lang.org/compatibility/)
- [Browse standard packages and their release status](https://vitte-lang.org/packages/)
- [See current downloads, checksums, and payload details](https://vitte-lang.org/downloads/)

## Release status

Vitte is pre-release software. The downloads page lists the artifacts that are
actually published and the verified details for each one. The currently listed
compiler installer targets macOS ARM64; it is not a Universal 2 installer, and
there are no published Linux or Windows installer assets listed there. Build
requirements and package availability are documented separately.

## Repositories

- [Compiler, runtime, packages, and documentation](https://github.com/vitte-lang/vitte)
- [VS Code extension](https://github.com/vitte-lang/VitteLangVsCode)
- [Homebrew formula](https://github.com/vitte-lang/homebrew-vitte)

For source changes, tests, and contribution guidance, see the
[compiler repository](https://github.com/vitte-lang/vitte) and its
[contributor guide](https://vitte-lang.org/contributing/).
