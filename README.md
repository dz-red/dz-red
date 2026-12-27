<div align="center">
  <img width="100%" src="https://github.com/user-attachments/assets/9f9ad39d-b988-4cb7-a4b6-fa9ab5032fbd" alt="DZ-RED" />
  <h1>Language design. Systems engineering.</h1>
  <img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&weight=600&size=18&duration=3000&pause=1200&color=F5121B&center=true&vCenter=true&width=680&height=45&lines=Building+Wind;Minimal+syntax.+Rich+semantics.;From+source+code+to+native+execution" alt="Development focus" />
  <p>Independent developer · Creator of Wind · Lead of DZ-RED</p>
  <a href="https://t.me/dzred"><img src="https://img.shields.io/badge/Telegram-161616?style=for-the-badge&logo=telegram&logoColor=F5121B" alt="Telegram" /></a>
  <a href="https://www.youtube.com/@dzred_team"><img src="https://img.shields.io/badge/YouTube-161616?style=for-the-badge&logo=youtube&logoColor=F5121B" alt="YouTube" /></a>
  <a href="https://github.com/dz-red-team"><img src="https://img.shields.io/badge/DZ--RED-161616?style=for-the-badge&logo=github&logoColor=F5121B" alt="Team" /></a>
  <p><a href="#01--profile">Profile</a> · <a href="#02--wind">Wind</a> · <a href="#03--engineering">Engineering</a> · <a href="#04--projects">Projects</a> · <a href="#05--activity">Activity</a></p>
</div>

---

## 01 / Profile

I develop programming languages, compilers and low-level software, primarily in C on Linux. My work focuses on language semantics, compiler architecture, runtime systems and memory management.

```text
$ cat developer.conf

 developer   = dz-red
 environment = Linux / CachyOS
 primary     = C
 focus       = compilers, runtimes, systems software
 project     = Wind V3
```

## 02 / Wind

<div align="center">
  <a href="https://github.com/dz-red/Wind-Lang"><img src="https://img.shields.io/badge/WIND-4.0.0-F5121B?style=for-the-badge&labelColor=161616" alt="Wind 4.0.0" /></a>
  <br />
  <b>Minimal syntax. Rich semantics.</b>
  <p>A statically typed, compiled language for applications and low-level development.</p>
  <a href="https://github.com/dz-red/Wind-Lang/releases/tag/v4.0.0"><img src="https://img.shields.io/github/v/release/dz-red/Wind-Lang?style=flat-square&color=F5121B&labelColor=252525" alt="Release" /></a>
  <a href="https://github.com/dz-red/Wind-Lang/stargazers"><img src="https://img.shields.io/github/stars/dz-red/Wind-Lang?style=flat-square&color=F5121B&labelColor=252525" alt="Stars" /></a>
  <a href="https://github.com/dz-red/Wind-Lang/commits/"><img src="https://img.shields.io/github/last-commit/dz-red/Wind-Lang?style=flat-square&color=F5121B&labelColor=252525" alt="Last commit" /></a>
</div>

<table>
<tr><th width="50%">HOSTED</th><th width="50%">FREESTANDING</th></tr>
<tr><td>Managed memory<br />Native threads, channels and atomics<br />Runtime services<br />Exceptions and collections<br />Native library interoperability</td><td>Explicit memory management<br />Native ELF objects<br />C ABI interoperability<br />No mandatory GC or libc</td></tr>
</table>

### Compiler architecture

```mermaid
flowchart TD
    A[Wind source .wnd] --> B[Lexer / Parser]
    B --> C[AST]
    C --> D[Shared semantic analysis]
    D --> H[Hosted]
    D --> F[Freestanding]
    H --> HC[C generation]
    F --> FC[C generation]
    HC --> HG[GCC / Clang]
    FC --> FG[GCC / Clang]
    HG --> HA[Native application]
    FG --> FA[ELF object]
    classDef core fill:#252525,stroke:#F5121B,color:#ffffff
    class A,D,HA,FA core
```

| Component | Responsibility |
| :--- | :--- |
| Compiler | Parsing, type checking, shared semantics and C generation |
| WGC | Precise garbage collection, explicit roots, iterative marking and adaptive collection |
| WindBind | External C library interoperability |
| Object model | Classes, structures, inheritance, interfaces and virtual dispatch |
| Runtime | Managed values, collections, exceptions and runtime services |
| Tooling | CLI, diagnostics, wndpkg, VS Code extension and bilingual documentation |

<details>
<summary><b>Runtime and memory management</b></summary>

WGC uses explicit roots. Boehm GC remains available. Hosted supports native OS threads, scoped joins, channels, atomics and unique ownership transfer with both collectors. Full native Hosted threading qualification on Intel macOS remains open.

Freestanding uses explicit allocation and release contracts. Its x86-64 ELF execution path has been tested on Linux; standalone bare-metal validation remains separate work.

</details>

<details>
<summary><b>Platforms and licensing</b></summary>

Wind 4.0.0 is distributed for Linux, Windows and macOS. Signed Linux package repositories are available at [Wind Packages](https://dz-red.github.io/Wind-Lang/). Native package preparation on Windows and macOS remains experimental. The compiler and runtime are GPL-3.0-only with an output and runtime exception, subject to its conditions. Project-owned `.wnd` files are MIT-licensed. Third-party components retain their own licenses.

</details>

<div align="center">
<a href="https://github.com/dz-red/Wind-Lang"><img src="https://img.shields.io/badge/Source-161616?style=for-the-badge&logo=github&logoColor=F5121B" alt="Source" /></a>
<a href="https://dz-red.github.io/Wind-Lang/"><img src="https://img.shields.io/badge/Website-161616?style=for-the-badge&logo=readthedocs&logoColor=F5121B" alt="Website" /></a>
<a href="https://github.com/dz-red/Wind-Lang/releases/tag/v4.0.0"><img src="https://img.shields.io/badge/Releases-161616?style=for-the-badge&logo=github&logoColor=F5121B" alt="Releases" /></a>
<a href="https://github.com/dz-red/Wind-Lang/blob/main/LANGUAGE.md"><img src="https://img.shields.io/badge/Docs-161616?style=for-the-badge&logo=readthedocs&logoColor=F5121B" alt="Documentation" /></a>
</div>

## 03 / Engineering

<div align="center">
<img src="https://skillicons.dev/icons?i=c,py,bash,linux,git,github,vscode&theme=dark&perline=7" alt="Toolchain" />
</div>

| Area | Tools and technologies |
| :--- | :--- |
| Languages | C, Assembly, Python, Bash |
| Compilation | GCC, Clang, Make, ELF, C ABI |
| Environment | Linux, CachyOS, Git |
| Engineering | Semantic analysis, garbage collection, native interoperability, runtime diagnostics |

### Current direction

- Cross-platform WGC qualification and runtime stabilization.
- Compiler diagnostics and Hosted/Freestanding consistency.
- Building a library ecosystem with DZ-RED.
- Future package management through `wndpkg`.

## 04 / Projects

### [Olira OS](https://github.com/dz-red/Olira)

![Status](https://img.shields.io/badge/STATUS-On_hold-555555?style=flat-square&labelColor=252525) ![Architecture](https://img.shields.io/badge/ARCH-x86__32-F5121B?style=flat-square&labelColor=252525)

An experimental 32-bit x86 operating system kernel written in C and Assembly, featuring Multiboot support, VGA output, a hardware cursor, PS/2 keyboard input, POST self-tests and a custom shell.

### [DZ-RED](https://github.com/dz-red-team)

Team development, shared projects and the emerging Wind library ecosystem.

## 05 / Activity

<div align="center">
  <a href="https://github.com/dz-red?tab=overview"><img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=dz-red&bg_color=161616&color=E6E6E6&line=F5121B&point=FF777B&area=true&area_color=F5121B&hide_border=true&hide_title=true" alt="Contribution activity" /></a>
  <a href="https://github.com/dz-red?tab=overview"><img width="520" src="https://streak-stats.demolab.com/?user=dz-red&background=161616&hide_border=true&ring=F5121B&fire=F5121B&currStreakLabel=F5121B&stroke=383838&sideNums=E6E6E6&currStreakNum=E6E6E6&sideLabels=C4C4C4&dates=9C9C9C" alt="Contribution streak" /></a>
</div>

---

<div align="center">
  <sub>DZ-RED / <a href="https://t.me/dzred">Telegram</a> / <a href="https://www.youtube.com/@dzred_team">YouTube</a></sub>
</div>
