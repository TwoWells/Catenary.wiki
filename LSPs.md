# Language Servers

Setup guides for individual language servers. Each page covers installation and Catenary configuration.

## Languages

| Language(s) | Page | Server |
|-------------|------|--------|
| CSS, HTML, JSON | [CSS-HTML-JSON](lsp/CSS-HTML-JSON.md) | vscode-langservers-extracted |
| Go | [Go](lsp/Go.md) | gopls |
| JavaScript | [JavaScript](lsp/JavaScript.md) | typescript-language-server |
| Julia | [Julia](lsp/Julia.md) | LanguageServer.jl |
| PHP | [PHP](lsp/PHP.md) | intelephense |
| Python | [Python](lsp/Python.md) | pyright |
| Rust | [Rust](lsp/Rust.md) | rust-analyzer |
| Shell (Bash) | [Shell](lsp/Shell.md) | bash-language-server |
| Termux & Packaging | [Termux](lsp/Termux.md) | termux-language-server |
| TypeScript | [TypeScript](lsp/TypeScript.md) | typescript-language-server |

## Contributing

Want to add a language?

1. Create `lsp/YourLanguage.md` following the template below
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
