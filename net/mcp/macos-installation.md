---
id: mcp-macos-installation
url: signature/net/mcp/macos-installation
title: Install on macOS
weight: 4
description: "Install the GroupDocs.Signature MCP server on macOS (Intel and Apple Silicon) via Homebrew-based bootstrap and the guided installer — registered into Claude Desktop and other clients automatically."
keywords: install MCP server macOS, MCP server Mac Apple Silicon, Claude Desktop MCP config Mac location, brew install MCP prerequisites
productName: GroupDocs.Signature MCP Server for .NET
toc: True
---

Install the GroupDocs.Signature MCP server on **macOS** — Intel and Apple Silicon — via the Homebrew-based bootstrap and the guided installer, registered into Claude Desktop and other clients automatically:

```bash
git clone https://github.com/groupdocs/GroupDocs.Mcp.Installer.git
cd GroupDocs.Mcp.Installer
bash setup/macos.sh --channel docker
pwsh ./install-groupdocs-mcp.ps1 -Interactive
```

## Prerequisites

`setup/macos.sh` installs via Homebrew, idempotently (add `--check` to report only). If Homebrew itself is missing, the script prints the official install command and stops — it never installs a package manager silently.

* **Always:** PowerShell 7 — `brew install --cask powershell`.
* **Docker channel (recommended):** Docker Desktop — `brew install --cask docker`. Launch Docker Desktop once from /Applications to finish its first-run setup.
* **NuGet channel:** .NET 10 SDK — `brew install --cask dotnet-sdk`. Nothing else for Latin text: the server uses the system fonts. Since 26.12.1 it does not need `mono-libgdiplus`.

**Apple Silicon note:** the Docker images are published multi-arch (`linux/arm64` + `linux/amd64`), so M-series Macs run them **natively** — no Rosetta emulation. This makes the docker channel the smoothest path on Apple Silicon.

## Install

**Recommended — the installer:**

```bash
pwsh ./install-groupdocs-mcp.ps1 -Channel docker \
  -Products signature -Clients claude-desktop,cursor -Verify
```

**Manual alternatives:**

```bash
# Docker channel:
docker run --rm -i -v $(pwd)/documents:/data \
  ghcr.io/groupdocs-signature/signature-net-mcp:latest

# NuGet channel (requires .NET 10 SDK):
dnx GroupDocs.Signature.Mcp --yes
```

Client config locations on macOS: Claude Desktop `~/Library/Application Support/Claude/claude_desktop_config.json`, VS Code user-level `~/Library/Application Support/Code/User/mcp.json`, Cursor `~/.cursor/mcp.json` — full list in [Register in AI clients]({{< ref "signature/net/mcp/install-in-ai-clients.md" >}}).

## Verify

```bash
pwsh ./verify-groupdocs-mcp.ps1
```

The handshake lists the server's nine tools; with a document in your storage folder it also runs a real `get_document_info` call through the engine.

## macOS-specific troubleshooting

* **Docker daemon not reachable** — Docker Desktop must be running (menu-bar whale icon); the installer's preflight catches this before writing anything.
* **Native (`dnx`) runs fail with `DllNotFoundException: libgdiplus`**: the server is older than 26.12.1; update it, or prefer the docker channel.
* **`pwsh` not found after install** — open a new terminal so the shell picks up the Homebrew path.

Installing on a different OS? [Windows]({{< ref "signature/net/mcp/windows-installation.md" >}}) · [Linux]({{< ref "signature/net/mcp/linux-installation.md" >}})
