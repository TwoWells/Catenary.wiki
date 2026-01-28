# Language Servers

Setup guides for individual language servers. Each page covers installation and Catenary configuration.

## Languages

| Language(s) | Page | Server |
|-------------|------|--------|
| CSS, HTML, JSON | [CSS-HTML-JSON](lsp/CSS-HTML-JSON) | vscode-langservers-extracted |
| Go | [Go](lsp/Go) | gopls |
| JavaScript | [JavaScript](lsp/JavaScript) | typescript-language-server |
| Julia | [Julia](lsp/Julia) | LanguageServer.jl |
| PHP | [PHP](lsp/PHP) | intelephense |
| Python | [Python](lsp/Python) | pyright |
| Rust | [Rust](lsp/Rust) | rust-analyzer |
| Shell (Bash) | [Shell](lsp/Shell) | bash-language-server |
| TypeScript | [TypeScript](lsp/TypeScript) | typescript-language-server |

## Contributing

Want to add a language?

1. Create `lsp/YourLanguage.md` following the template below
2. Add a row to the table above
3. Submit a PR

### Template

```markdown
# YourLanguage

## Install

### macOS
\`\`\`bash
# install command
\`\`\`

### Linux
\`\`\`bash
# install command
\`\`\`

### Windows
\`\`\`bash
# install command
\`\`\`

## Config

Add to `~/.config/catenary/config.toml`:

\`\`\`toml
[server.yourlanguage]
command = "your-language-server"
args = ["--stdio"]
\`\`\`

## Notes

Any gotchas, tips, or links to official docs.
```
