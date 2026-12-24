# Reddit CLI: search and scrape Reddit from your terminal

[![Reddit CLI: search and scrape Reddit from your terminal](docs/og-image.png)](https://spacecorps.github.io/Reddit-Cli/)

[![Release](https://img.shields.io/github/v/release/SpaceCorps/Reddit-Cli?color=blue&label=version)](https://github.com/SpaceCorps/Reddit-Cli/releases/latest)
[![CI](https://github.com/SpaceCorps/Reddit-Cli/actions/workflows/ci.yml/badge.svg)](https://github.com/SpaceCorps/Reddit-Cli/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-online-success)](https://spacecorps.github.io/Reddit-Cli/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Reddit CLI** is a command-line Reddit scraper. It searches and collects posts, comments, communities and user profiles through [Apify](https://apify.com), and prints clean YAML or JSON for scripts, research and AI agents. It is one native Rust binary; you need an Apify API token.

[Install](#installation) · [Authentication](#prerequisites--authentication) · [Commands](#usage) · [Documentation](https://spacecorps.github.io/Reddit-Cli/) · [AI agent guide](https://spacecorps.github.io/Reddit-Cli/llms.txt)

---

## Highlights

- ⚡ **Single Native Binary**: Written in Rust, with no .NET, Node.js or Python runtime to install.
- 🔐 **OS Keystore Integration**: `reddit login` prompts for your token securely and saves it to native OS vaults (macOS Keychain, Linux Secret Service / Keyutils, Windows DPAPI).
- 🔍 **Comprehensive Search & Scrape**: Search posts, comments, communities, and users; scrape discussion threads, comment hierarchies, and user profiles.
- 🤖 **AI Agent Native**: Machine-readable `--json` output, standardized error envelopes with stable exit codes, and explicit `llms.txt` agent guidance.
- 🌐 **Zero Telemetry**: 100% private local execution with direct outbound HTTPS calls exclusively to Apify's API.

---

## Installation

### Using Cargo

```bash
cargo install --git https://github.com/SpaceCorps/Reddit-Cli --locked
```

### Pre-built Standalone Binaries

Download standalone binary archives directly from the [GitHub Releases](https://github.com/SpaceCorps/Reddit-Cli/releases/latest) page:

| Platform | Architecture | Binary Package |
|:---|:---|:---|
| **macOS** | Apple Silicon (`aarch64`) | [`reddit-v1.0.0-aarch64-apple-darwin.tar.gz`](https://github.com/SpaceCorps/Reddit-Cli/releases/download/v1.0.0/reddit-v1.0.0-aarch64-apple-darwin.tar.gz) |
| **macOS** | Intel (`x86_64`) | [`reddit-v1.0.0-x86_64-apple-darwin.tar.gz`](https://github.com/SpaceCorps/Reddit-Cli/releases/download/v1.0.0/reddit-v1.0.0-x86_64-apple-darwin.tar.gz) |
| **Linux** | x86_64 (musl static) | [`reddit-v1.0.0-x86_64-unknown-linux-musl.tar.gz`](https://github.com/SpaceCorps/Reddit-Cli/releases/download/v1.0.0/reddit-v1.0.0-x86_64-unknown-linux-musl.tar.gz) |
| **Windows**| x64 (MSVC) | [`reddit-v1.0.0-x86_64-pc-windows-msvc.zip`](https://github.com/SpaceCorps/Reddit-Cli/releases/download/v1.0.0/reddit-v1.0.0-x86_64-pc-windows-msvc.zip) |

---

## Prerequisites & Authentication

Get your API token at [Apify Console Integrations](https://console.apify.com/account/integrations).

You can authenticate in any of the following ways:

```bash
# 1. Store securely in OS Keystore
reddit login

# 2. Environment variable
export APIFY_TOKEN="your-apify-token"

# 3. Direct command flag
reddit search "rust 2024" --api-key "your-apify-token"
```

---

## Usage

### Search

```bash
# Search for posts
reddit search "dotnet 10"

# Search within a community
reddit search "async await" --community csharp

# Search for comments
reddit search "performance" --comments

# Search for communities
reddit search "programming" --communities

# Search for users
reddit search "devops" --users

# Sort and filter
reddit search "rust vs go" --sort top --time month --max-items 20

# Output as JSON
reddit search "rust 2024" --json
```

### Scrape

```bash
# Scrape a post with comments
reddit scrape https://www.reddit.com/r/dotnet/comments/abc123/some_post/

# Scrape a community
reddit scrape https://www.reddit.com/r/csharp/ --max-posts 20

# Scrape a user page
reddit scrape https://www.reddit.com/user/someuser/

# Skip comments for faster results
reddit scrape https://www.reddit.com/r/programming/ --skip-comments

# Only posts after a date
reddit scrape https://www.reddit.com/r/dotnet/ --since 2025-01-01
```

### Account Management

```bash
# List configured accounts and verify token validity
reddit accounts list --check

# Test an account's token connectivity
reddit accounts test work

# Remove an account from OS Keystore
reddit accounts remove old-account --yes
```

### Agent Manual

```bash
# View embedded agent manual
reddit agent-readme

# Output as structured JSON
reddit agent-readme --json
```

---

## Options Reference

```text
--api-key <KEY>           Apify token (or set APIFY_TOKEN env var)
-a, --account <ACCOUNT>   Account name to use (see 'reddit accounts list')
--json                    Output JSON instead of YAML
--max-items <N>           Maximum items to return (default: 10)
--max-posts <N>           Maximum posts per page (default: 10)
--max-comments <N>        Maximum comments per post (default: 10)
--skip-comments           Skip comments on posts
--since <DATE>            Only posts after this date (YYYY-MM-DD)
--comments-since <DATE>   Only comments after this date (YYYY-MM-DD)
```

---

## More SpaceCorps tools

| Tool | What it does |
|:---|:---|
| [Twitter / X CLI](https://github.com/SpaceCorps/Twitter-Cli) | Search and scrape tweets, profiles and threads via Apify. |
| [Stack Overflow CLI](https://github.com/SpaceCorps/Stackoverflow-Cli) | Questions, tags and answers from Stack Overflow via Apify. |
| [YouTube CLI](https://github.com/SpaceCorps/Youtube-Cli) | Videos, channels, playlists and search results via Apify. |
| [Product Hunt CLI](https://github.com/SpaceCorps/Producthunt-Cli) | Launches, products and topics from Product Hunt via Apify. |

See [all SpaceCorps repositories](https://github.com/SpaceCorps). Built by [SpaceCorps](https://spacecorps.tech), the team behind the [Space3d](https://github.com/SpaceCorps/Space3d) game engine and the space MMO [SpaceCorps 2027](https://play.spacecorps.tech/).

---

## License & Credits

- **License**: MIT License ([LICENSE](LICENSE))
- **Lineage**: Originally created as a .NET prototype (`Reddit.Console`) by [Niels Bosma](https://github.com/nielsbosma/Reddit.Console). Re-architected and maintained as a native Rust CLI by SpaceCorps.
