# Language Servers

Setup guides for individual language servers. Each page covers installation and
Catenary configuration.

## Languages

| Language(s)        | Page                           | Server                       |
| ------------------ | ------------------------------ | ---------------------------- |
| CSS, HTML, JSON    | [CSS-HTML-JSON](CSS-HTML-JSON) | vscode-langservers-extracted |
| Go                 | [Go](Go)                       | gopls                        |
| JavaScript         | [JavaScript](JavaScript)       | typescript-language-server   |
| Julia              | [Julia](Julia)                 | LanguageServer.jl            |
| Markdown           | [Markdown](Markdown)           | marksman                     |
| PHP                | [PHP](PHP)                     | intelephense                 |
| Python             | [Python](Python)               | pyright                      |
| Rust               | [Rust](Rust)                   | rust-analyzer                |
| Shell (Bash)       | [Shell](Shell)                 | bash-language-server         |
| Termux & Packaging | [Termux](Termux)               | termux-language-server       |
| TypeScript         | [TypeScript](TypeScript)       | typescript-language-server   |

## Contributing

Want to add a language?

1. Create `YourLanguage.md` (at the root) following the template below
2. Add a row to the table above
3. Submit a PR

### Template

````markdown
# YourLanguage

## Install

### macOS

```bash
# install command
```

### Linux

```bash
# install command
```

### Windows

```bash
# install command
```

## Config

Add to `~/.config/catenary/config.toml`:

```toml
[server.yourlanguage]
command = "your-language-server"
args = ["--stdio"]
```

## Notes

Any gotchas, tips, or links to official docs.
````
