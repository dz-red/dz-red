<div align="center">
  <img width="100%" alt="DZ-RED" src="https://github.com/user-attachments/assets/9f9ad39d-b988-4cb7-a4b6-fa9ab5032fbd" />
  <h3>Programming languages / Compilers / Systems software</h3>
  <p>Independent software developer and creator of Wind.</p>
  <img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&weight=600&size=18&duration=3000&pause=1200&color=F5121B&center=true&vCenter=true&width=680&height=45&lines=Language+design+%26+compiler+engineering;Runtime+systems+%26+memory+management;From+source+code+to+native+execution" alt="Development focus" />
  <p>
    <a href="https://t.me/dzred"><img src="https://img.shields.io/badge/TELEGRAM-161616?style=for-the-badge&logo=telegram&logoColor=F5121B" alt="Telegram" /></a>
    <a href="https://www.youtube.com/@dzred_team"><img src="https://img.shields.io/badge/YOUTUBE-161616?style=for-the-badge&logo=youtube&logoColor=F5121B" alt="YouTube" /></a>
    <a href="https://github.com/dz-red?tab=repositories"><img src="https://img.shields.io/badge/REPOSITORIES-161616?style=for-the-badge&logo=github&logoColor=F5121B" alt="Repositories" /></a>
  </p>
  <p><a href="#01--about">About</a> · <a href="#02--wind">Wind</a> · <a href="#03--other-projects">Projects</a> · <a href="#04--toolchain">Toolchain</a> · <a href="#05--activity">Activity</a></p>
</div>

---

## 01 / About

I develop programming languages, compilers and low-level software, primarily in C on Linux. My main interests are language semantics, compiler architecture, runtime design and memory management.

I lead DZ-RED and develop Wind, an open-source programming language built around a simple idea: **minimal syntax, rich semantics.**

```text
$ cat developer.conf

 developer   = dz-red
 environment = Linux / CachyOS
 primary     = C
 focus       = compilers, runtimes, systems software
 project     = Wind V3
```

## 02 / Wind

<a href="https://github.com/dz-red/Wind-Lang"><img src="https://img.shields.io/badge/WIND-V3-F5121B?style=for-the-badge&labelColor=161616" alt="Wind V3" /></a>
[![Release](https://img.shields.io/github/v/release/dz-red/Wind-Lang?style=flat-square&color=F5121B&labelColor=252525)](https://github.com/dz-red/Wind-Lang/releases)
[![Stars](https://img.shields.io/github/stars/dz-red/Wind-Lang?style=flat-square&color=F5121B&labelColor=252525)](https://github.com/dz-red/Wind-Lang/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/dz-red/Wind-Lang?style=flat-square&color=F5121B&labelColor=252525)](https://github.com/dz-red/Wind-Lang/commits/)

Wind is a statically typed, compiled programming language with a compiler written in C. It is designed for both general-purpose applications and low-level development without an operating system.

<table>
<tr><th width="50%">Hosted</th><th width="50%">Freestanding</th></tr>
<tr><td>Managed memory, runtime services, exceptions, collections and native library interoperability.</td><td>Explicit memory management, native ELF objects, C ABI interoperability and no mandatory garbage collector or libc.</td></tr>
</table>

### Architecture

```text
                         Wind source (.wnd)
                                 |
                          Lexer / Parser
                                 |
                                AST
                                 |
                     Shared semantic analysis
                          /              \
                    Hosted             Freestanding
                       |                    |
                 C generation         C generation
                       |                    |
                GCC / Clang           GCC / Clang
                       |                    |
               Native application      ELF object
```

| Component | Responsibility |
| :--- | :--- |
| Compiler | Parsing, type checking, semantic analysis and C code generation |
| WGC | Custom precise garbage collector with iterative marking and adaptive collection |
| WindBind | Interoperability with external C libraries |
| Object model | Classes, structures, inheritance, interfaces and virtual dispatch |
| Runtime | Managed values, collections, exceptions and runtime services |
| Tooling | CLI, diagnostics, VS Code extension and bilingual documentation |

<details>
<summary><b>Memory management and runtime development</b></summary>
<br />

WGC is Wind's own garbage collector, designed around explicit roots rather than conservative C stack scanning. Boehm GC remains available as an alternative backend.

Current post-V3 development includes deterministic cleanup with `defer`, runtime memory diagnostics and preparation for native Windows support in WGC. These developments are distinct from the published V3 release.

Freestanding uses explicit allocation and release contracts rather than mandatory managed memory. Its x86-64 ELF execution path has been tested on Linux; standalone bare-metal validation remains separate work.

</details>

<details>
<summary><b>Platforms and licensing</b></summary>
<br />

Wind V3 is distributed for Linux, Windows and macOS. The compiler and runtime are licensed under GPL-3.0-only, with an output and runtime exception permitting independent applications under terms of their authors' choice, subject to the exception's conditions. Project-owned `.wnd` files are MIT-licensed. Third-party components retain their own licenses.

</details>

<p>
<a href="https://github.com/dz-red/Wind-Lang"><img src="https://img.shields.io/badge/SOURCE-161616?style=for-the-badge&logo=github&logoColor=F5121B" alt="Source" /></a>
<a href="https://dz-red.github.io/Wind-Lang/"><img src="https://img.shields.io/badge/WEBSITE-161616?style=for-the-badge&logo=readthedocs&logoColor=F5121B" alt="Website" /></a>
<a href="https://github.com/dz-red/Wind-Lang/releases"><img src="https://img.shields.io/badge/RELEASES-161616?style=for-the-badge&logo=github&logoColor=F5121B" alt="Releases" /></a>
<a href="https://github.com/dz-red/Wind-Lang/blob/main/LANGUAGE.md"><img src="https://img.shields.io/badge/DOCS-161616?style=for-the-badge&logo=readthedocs&logoColor=F5121B" alt="Documentation" /></a>
</p>

## 03 / Other projects

### [Olira OS](https://github.com/dz-red/Olira)

![Status](https://img.shields.io/badge/STATUS-On_hold-555555?style=flat-square&labelColor=252525)
![Architecture](https://img.shields.io/badge/ARCH-x86__32-F5121B?style=flat-square&labelColor=252525)
![Language](https://img.shields.io/badge/C_%2F_Assembly-252525?style=flat-square&logo=c&logoColor=F5121B)

An experimental 32-bit x86 operating system kernel written in C and Assembly, featuring Multiboot support, VGA output, a hardware cursor, PS/2 keyboard input, POST self-tests and a custom shell.

## 04 / Toolchain

<div align="center">
  <img src="https://skillicons.dev/icons?i=c,py,bash,linux,git,github,vscode&theme=dark&perline=7" alt="C, Python, Bash, Linux, Git, GitHub, VS Code" />
</div>

| Area | Tools and technologies |
| :--- | :--- |
| Languages | C, Assembly, Python, Bash |
| Compilation | GCC, Clang, Make, ELF, C ABI |
| Environment | Linux, CachyOS, Git |
| Engineering | Semantic analysis, garbage collection, native interoperability, runtime diagnostics |

### Current focus

- Wind V3 runtime stabilization and memory management.
- Porting WGC to Windows.
- Improving compiler diagnostics and cross-platform consistency.
- Preserving the Freestanding execution model while extending the language.

## 05 / Activity

<div align="center">
  <a href="https://github.com/dz-red?tab=overview"><img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=dz-red&bg_color=161616&color=E6E6E6&line=F5121B&point=FF777B&area=true&area_color=F5121B&hide_border=true&hide_title=true" alt="Contribution activity" /></a>
  <a href="https://github.com/dz-red?tab=overview"><img width="520" src="https://streak-stats.demolab.com/?user=dz-red&background=161616&hide_border=true&ring=F5121B&fire=F5121B&currStreakLabel=F5121B&stroke=383838&sideNums=E6E6E6&currStreakNum=E6E6E6&sideLabels=C4C4C4&dates=9C9C9C" alt="Contribution streak" /></a>
</div>

---

<div align="center">
  <sub>DZ-RED / <a href="https://t.me/dzred">Telegram</a> / <a href="https://www.youtube.com/@dzred_team">YouTube</a></sub>
</div>
