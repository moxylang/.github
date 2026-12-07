<p>
<a href="https://moxy.codes">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/moxylang/.github/main/profile/art/banner/dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/moxylang/.github/main/profile/art/banner/light.png">
    <img src="https://raw.githubusercontent.com/moxylang/.github/main/profile/art/banner/dark.png" width="100%" alt="Moxy. Giving C Super Powers. A C11 superset, MIT licensed. The picture shows shapes.mxy, a 19 line program with a tagged enum and a match, and its output: total area: 9.14159.">
  </picture>
</a>
</p>

Moxy is C with strings, lists, maps, `match`, `Result`, closures and automatic memory management added. It is a superset of C11: ordinary C compiles unchanged in a `.mxy` file, it calls any C library directly, and it builds with the C compiler and flags you already use, so a project can move over one file at a time.

```c
Result<int> port(string s) {
    long n = s.to_int()?;
    if (n < 1 || n > 65535) {
        return Err("port out of range: \(n)");
    }
    return Ok((int)n);
}

int main() {
    print(port("8080"), port("99999"), port("http"));
    return 0;
}
```

```
$ moxy run errors.mxy
Ok(8080) Err("port out of range: 99999") Err("not a valid integer")
```

## Install

```sh
curl -fsSL https://github.com/moxylang/moxy/releases/latest/download/install.sh | sh
```

Homebrew, asdf, Linux packages and building from source are in the [install notes](https://github.com/moxylang/moxy#install). Then [start the tutorial](https://moxy.codes/docs/tutorial/start.html), or try the compiler in the [playground](https://moxy.codes/playground/) without installing anything.

## Repositories

| Repository | What is in it |
|---|---|
| [moxy](https://github.com/moxylang/moxy) | The compiler, standard library, `moxylsp` language server and docs. Written in Moxy; `make` needs only a C compiler to bootstrap it. |
| [gui](https://github.com/moxylang/gui) | Native desktop UI for macOS, Linux and Windows: elements, layout, controls, text and GPU drawing. [gui.moxy.codes](https://gui.moxy.codes) |
| [tui](https://github.com/moxylang/tui) | Terminal UI, a port of ratatui: layout, styled text, buffers, widgets and input. [tui.moxy.codes](https://tui.moxy.codes) |
| [packages](https://github.com/moxylang/packages) | The package index that `moxy add` reads. Publishing is a pull request. [packages.moxy.codes](https://packages.moxy.codes) |
| [editors](https://github.com/moxylang/editors) | Highlighting and language server setup for VS Code, Neovim, Zed, Helix, Emacs and Sublime Text. |
| [skills](https://github.com/moxylang/skills) | Agent skills for writing Moxy, Moxy GUI and Moxy TUI. |

## Links

[moxy.codes](https://moxy.codes) / [Docs](https://moxy.codes/docs/) / [Playground](https://moxy.codes/playground/) / [Benchmarks](https://moxy.codes/benchmarks/) / [Changelog](https://moxy.codes/changelog/) / [Releases](https://github.com/moxylang/moxy/releases)

Moxy is 0.4.0, before 1.0: a release can still change anything, and the [changelog](https://moxy.codes/changelog/) says what did. MIT licensed.
