<div align="center">
  
  <img width="1819" height="1024" alt="dz-red-logo-nobg2" src="https://github.com/user-attachments/assets/1253ccc4-a4b3-41fd-b71e-baa54bab8183" />


  <p>Independent software developer · Compilers · Systems software</p>

  <img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&amp;weight=600&amp;size=19&amp;duration=2800&amp;pause=1000&amp;color=F5121B&amp;center=true&amp;vCenter=true&amp;width=680&amp;height=46&amp;lines=source+%E2%86%92+AST+%E2%86%92+C+%E2%86%92+native;Programming+language+design;Runtime+systems+%26+memory+management;Low-level+development+on+Linux" alt="Programming languages, compilers and low-level development" />

  <p>
    <a href="https://t.me/dzred"><img src="https://img.shields.io/badge/TELEGRAM-161616?style=for-the-badge&amp;logo=telegram&amp;logoColor=F5121B" alt="Telegram" /></a>
    <a href="https://www.youtube.com/@dzred_team"><img src="https://img.shields.io/badge/YOUTUBE-161616?style=for-the-badge&amp;logo=youtube&amp;logoColor=F5121B" alt="YouTube" /></a>
    <a href="https://github.com/dz-red?tab=repositories"><img src="https://img.shields.io/badge/REPOSITORIES-161616?style=for-the-badge&amp;logo=github&amp;logoColor=F5121B" alt="Repositories" /></a>
  </p>
  <p><a href="#01--about">About</a> &nbsp; / &nbsp; <a href="#02--projects">Projects</a> &nbsp; / &nbsp; <a href="#03--toolchain">Toolchain</a> &nbsp; / &nbsp; <a href="#04--activity">Activity</a></p>
</div>

---

## 01 / About

I am an independent software developer focused on programming languages, compiler architecture, memory management and low-level software. I work primarily on Linux and develop my own tools and experimental systems.

```text
$ cat developer.conf

  developer   = DZ-RED
  environment = Linux
  primary     = C
  focus       = compiler architecture, runtime systems, low-level programming
  project     = Wind V2
```

## 02 / Projects

### [Wind](https://github.com/dz-red/Wind-Lang)

![C](https://img.shields.io/badge/C-252525?style=flat-square&logo=c&logoColor=F5121B)
![Status](https://img.shields.io/badge/V2-in_development-F5121B?style=flat-square&labelColor=252525)
[![Stars](https://img.shields.io/github/stars/dz-red/Wind-Lang?style=flat-square&logo=github&logoColor=white&color=F5121B&labelColor=252525)](https://github.com/dz-red/Wind-Lang/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/dz-red/Wind-Lang?style=flat-square&color=F5121B&labelColor=252525)](https://github.com/dz-red/Wind-Lang/commits/main/)

An experimental, statically typed programming language with a compiler written in C. Wind combines an approachable syntax with native compilation and low-level capabilities.

| Component | Purpose |
| :--- | :--- |
| Compiler | Source-to-C compilation and native builds through GCC |
| WGC | Custom garbage collector, with Boehm as an alternative |
| WindBind | Interoperability with external C libraries |
| Hosted | Application development with runtime services |
| Freestanding | x86-64 ELF objects, explicit C ABI, no implicit runtime dependencies |
| Tooling | Educational diagnostics, VS Code extension, English and Russian documentation |

<details>
<summary><b>Compiler architecture</b></summary>

```text
Wind source (.wnd)
        |
        v
  Lexer / Parser / AST
        |
  Modules / FFI
        |
        +---------------------------+
        |                           |
     Hosted                    Freestanding
        |                           |
  Semantic checks              Target checks
  and C generation             and C generation
        |                           |
  GCC + runtime                GCC -c / ELF audit
        |                           |
  Executable                   ELF object (.o)
```

The Hosted semantic layer is being separated from code generation. The Freestanding MVP is implemented and has been tested with system GCC on Linux x86-64; standalone bare-metal toolchains are not yet verified.

</details>

<sub>Compiler and runtime: GPL-3.0-only · Project-owned .wnd files: MIT</sub>

<p>
  <a href="https://github.com/dz-red/Wind-Lang"><img src="https://img.shields.io/badge/SOURCE-161616?style=for-the-badge&amp;logo=github&amp;logoColor=F5121B" alt="Source code" /></a>
  <a href="https://github.com/dz-red/Wind-Lang/blob/main/LANGUAGE.md"><img src="https://img.shields.io/badge/DOCS-161616?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=F5121B" alt="Documentation" /></a>
  <a href="https://github.com/dz-red/Wind-Lang/discussions"><img src="https://img.shields.io/badge/DISCUSSIONS-161616?style=for-the-badge&amp;logo=github&amp;logoColor=F5121B" alt="Discussions" /></a>
</p>

### [Olira OS](https://github.com/dz-red/Olira)

![Architecture](https://img.shields.io/badge/ARCH-x86__32-F5121B?style=flat-square&labelColor=252525)
![Language](https://img.shields.io/badge/C_%2F_Assembly-252525?style=flat-square&logo=c&logoColor=F5121B)
[![Stars](https://img.shields.io/github/stars/dz-red/Olira?style=flat-square&logo=github&logoColor=white&color=F5121B&labelColor=252525)](https://github.com/dz-red/Olira/stargazers)

An experimental 32-bit x86 operating system kernel written in C and Assembly.

Multiboot support · VGA output and hardware cursor · PS/2 keyboard · POST self-tests · custom command-line shell.

<a href="https://github.com/dz-red/Olira"><img src="https://img.shields.io/badge/SOURCE-161616?style=for-the-badge&amp;logo=github&amp;logoColor=F5121B" alt="Olira source code" /></a>

## 03 / Toolchain

<div align="center">
  <img src="https://skillicons.dev/icons?i=c,py,bash,linux,git,github,vscode&amp;theme=dark&amp;perline=7" alt="C, Python, Bash, Linux, Git, GitHub, Visual Studio Code" />
  <br /><br />
  <img src="https://img.shields.io/badge/ASSEMBLY-252525?style=flat-square&amp;color=252525" alt="Assembly" />
  <img src="https://img.shields.io/badge/GCC-252525?style=flat-square&amp;logo=gnu&amp;logoColor=F5121B" alt="GCC" />
  <img src="https://img.shields.io/badge/MAKE-252525?style=flat-square&amp;logo=gnu&amp;logoColor=F5121B" alt="Make" />
  <img src="https://img.shields.io/badge/ELF-%2F%20C%20ABI-F5121B?style=flat-square&amp;labelColor=252525" alt="ELF / C ABI" />
</div>

<details>
<summary><b>Current development focus</b></summary>

- Wind V2: compiler architecture and semantic analysis.
- Type system consistency and diagnostics.
- Runtime boundaries and memory management.
- Stabilizing Hosted while preserving the Freestanding contract.

</details>

## 04 / Activity

<div align="center">
  <a href="https://github.com/dz-red?tab=overview">
    <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=dz-red&amp;bg_color=161616&amp;color=E6E6E6&amp;line=F5121B&amp;point=FF777B&amp;area=true&amp;area_color=F5121B&amp;hide_border=true&amp;hide_title=true" alt="GitHub contribution activity over the last 31 days" />
  </a>
  <a href="https://github.com/dz-red?tab=overview">
    <img width="520" src="https://streak-stats.demolab.com/?user=dz-red&amp;background=161616&amp;hide_border=true&amp;ring=F5121B&amp;fire=F5121B&amp;currStreakLabel=F5121B&amp;stroke=383838&amp;sideNums=E6E6E6&amp;currStreakNum=E6E6E6&amp;sideLabels=C4C4C4&amp;dates=9C9C9C" alt="GitHub contribution streak" />
  </a>
</div>

---

<div align="center">
  <sub>DZ-RED &nbsp; / &nbsp; <a href="https://t.me/dzred">Telegram</a> &nbsp; / &nbsp; <a href="https://www.youtube.com/@dzred_team">YouTube</a></sub>
</div>
