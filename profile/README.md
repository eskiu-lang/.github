<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/eskiu-lang/eskiu/main/assets/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/eskiu-lang/eskiu/main/assets/logo-light.svg" alt="Eskiu logo" width="72">
  </picture>
</p>

<h3 align="center">The Eskiu Programming Language</h3>

<p align="center">
  A systems programming language: native code through LLVM, explicit memory and the C ABI, from firmware to native apps.
  <br>
  <a href="https://eskiu-lang.org">Website</a> ·
  <a href="https://eskiu-lang.org/docs/getting-started.html">Getting started</a> ·
  <a href="https://eskiu-lang.org/the-book-of-eskiu.html">The Book of Eskiu</a> ·
  <a href="https://github.com/eskiu-lang/eskiu/releases">Releases</a>
</p>

---

Eskiu compiles to native code through LLVM and calls C libraries directly, with structs
passed in each target's C ABI. It adds generics, structural interfaces, sum types with
exhaustive `match`, closures, `defer`, slices, checked nullable pointers and `async`/`await`,
and it has no garbage collector. A source file can also run as a script with
`eskiuc run file.esk`.

```c
import <io>;
import <fs>;
import <string>;

Result<int, string> count_lines(string path) {
    String text = fs_read_text_result(path)?;
    defer text.free();
    int n = 0;
    for (i in 0..text.len) {
        if (text.data[i] == '\n') n++;
    }
    return Ok<int, string>(n);
}

Result<int, string> r = count_lines(argc > 1 ? argv[1] : "notes.txt");
if (r.ok) printf("%d lines\n", r.value);
else printf("error: %s\n", r.error);
```

## Install

```bash
curl -fsSL https://eskiu-lang.org/install.sh | sh     # macOS (Apple Silicon), Linux x86-64 and arm64
brew install eskiu-lang/eskiu/eskiu                   # Homebrew
```

`sh -s -- --with-ui` after the install script also installs the `ui` tool.

Windows x86-64 builds are on the [releases page](https://github.com/eskiu-lang/eskiu/releases).
The compiler cross-compiles to 64-bit and 32-bit ARM and x86, WebAssembly (emscripten and
WASI), iOS, Android and visionOS, and bare-metal targets, and writes static and shared libraries for
an app's own build.

## Repositories

| Repository | What it holds |
|---|---|
| [eskiu](https://github.com/eskiu-lang/eskiu) | The compiler, the standard library, the self-hosted compiler written in Eskiu, editor extensions, docs and tests |
| [homebrew-eskiu](https://github.com/eskiu-lang/homebrew-eskiu) | The Homebrew tap |

## Packages

The language and its tools live here. Packages live apart from it: the ones the project
maintains (gpu, scene, ar, onnx, the ui framework and more) are in
[eskiu-packages](https://github.com/eskiu-packages), and anyone can publish one from their own
repository. A package is added by its git URL, at a tag:

```bash
eskiuc add gpu --git https://github.com/eskiu-packages/gpu --rev v0.8.2
```

To publish one, tag a release and add it to the [package index](https://github.com/eskiu-lang/index)
with a pull request. The [package catalog](https://eskiu-lang.org/packages.html) lists every
package in the index.

## Tools

The `eskiuc` binary includes a formatter (`eskiuc fmt`), a REPL (`eskiuc repl`, on Windows too) and a package
manager with git and path dependencies (`eskiuc new`, `add`, `build`, `test`). Editor support
comes as an extension for VS Code and the editors built on it
([Open VSX](https://open-vsx.org/extension/doranteseduardo/eskiu-language)) and through LSP4IJ
for JetBrains IDEs.

Coding agents build, drive and test apps with `ui agent` and `ui test` (from [ui](https://github.com/eskiu-packages/ui)), which answer in JSON
([Eskiu for agents](https://eskiu-lang.org/agents.html), [llms.txt](https://eskiu-lang.org/llms.txt)).
The [`ghcr.io/eskiu-lang/agent`](https://github.com/orgs/eskiu-lang/packages/container/package/agent)
image has the compiler, the ui tool, emscripten and a headless Chrome, and the Eskiu MCP
server (`https://eskiu-mcp-9450.orvex.cloud/mcp`) searches the sources and docs and runs code
and ui apps for agents without a computer of their own.

## In production

[ReactVision](https://reactvision.xyz) runs Eskiu in ViroReact and is replacing ViroReact's C++
engine with one written in Eskiu, now in device testing on iOS, Android, Meta Quest and Apple
Vision Pro with 14% of the native code. Rendering modules moved from C++ use about 85% less memory, the web AR tracker (tinyvio) runs on an Eskiu engine that
computes the same bits as the C++ it replaced, and on-device object detection runs on one Eskiu
core for iOS and Android ([case study](https://eskiu-lang.org/case-study-reactvision.html)). For fun, Eskiu also runs an
AR demo on the Nintendo 3DS ([case study](https://eskiu-lang.org/case-study-3ds.html)).

## Contributing

Issues and pull requests are welcome in the [main repository](https://github.com/eskiu-lang/eskiu).
Eskiu is released under the MIT license.
