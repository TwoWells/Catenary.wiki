# Catenary Documentation

Welcome to the Catenary wiki — your guide to bringing IDE-quality code
intelligence to AI coding assistants.

## Quick Links

- **[Overview](Overview)** — What Catenary is and what it does
- **[AI Agents](AI-Agents)** — Guide for AI assistants using Catenary
- **[Install](Install)** — Get Catenary running
- **[Config](Config)** — Configure your language servers
- **[LSPs](LSPs)** — Language server setup guides
- **[Roadmap](Roadmap)** — What's next for Catenary
- **[License](License)** — GPL-3.0 and commercial options

## What is Catenary?

Catenary bridges [MCP](https://modelcontextprotocol.io/) (Model Context
Protocol) and [LSP](https://microsoft.github.io/language-server-protocol/)
(Language Server Protocol), giving AI assistants like Claude access to real IDE
features: hover docs, go-to-definition, find references, diagnostics,
completions, rename, and more.

## Getting Started

```bash
# 1. Install Catenary
cargo install catenary-mcp

# 2. Create a config file
mkdir -p ~/.config/catenary
# See the Config page for details

# 3. Add to your MCP client (e.g., Claude Code)
claude mcp add catenary -- catenary
```

Then check the [LSPs](LSPs) page to set up language servers for your stack.
