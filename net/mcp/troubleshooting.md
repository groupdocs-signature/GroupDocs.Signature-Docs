---
id: mcp-net-troubleshooting
url: signature/net/mcp/troubleshooting
title: Troubleshooting (.NET)
linkTitle: Troubleshooting
weight: 9
description: "Fixes for problems specific to the .NET build of the GroupDocs.Signature MCP server — dnx not found, missing fonts on Linux, cold NuGet cache on first launch, and Docker errors."
keywords: dnx command not found, font was not found error, libgdiplus not found error, .NET 10 SDK MCP server, MCP server first launch timeout, docker daemon not reachable
productName: GroupDocs.Signature MCP Server for .NET
toc: True
---

Problems that only affect the **.NET** build of the server — the `dnx` runner, its native dependencies, and the Docker channel. For issues that are the same on every platform (the server not appearing in your client, evaluation limits, engine behaviour), see [Troubleshooting & FAQ]({{< ref "signature/mcp/troubleshooting-faq.md" >}}).

## `dnx` command not found

The `dnx` runner ships **inside the .NET 10 SDK** — it is not a separate download. Install the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) (the `setup/<os>` bootstrapper in the [installer](https://github.com/groupdocs/GroupDocs.Mcp.Installer) does it for you), then open a **new** terminal so `PATH` refreshes.

* Windows: `C:\Program Files\dotnet\dnx.cmd`
* Linux / macOS: `dnx` next to the `dotnet` binary

Check with `dotnet --version` (expect 10.x) and `dnx --help`.

{{< alert style="info" >}}
Your AI client has its own `PATH`, which may differ from your terminal's — a GUI client launched from the desktop often does not see a `PATH` set in your shell profile. If `dnx` works in the terminal but the client reports it missing, that mismatch is the reason; use an absolute command path in the client entry, or launch the client from a terminal.
{{< /alert >}}

## Missing fonts on Linux

The engine draws signature text, QR codes and barcodes with the fonts installed on the machine. Without fonts, signing fails with `Font ... was not found` in the tool response. In the NuGet channel on Linux, install fontconfig and fonts:

```bash
# Linux (Debian/Ubuntu)
sudo apt-get install -y fontconfig ttf-mscorefonts-installer
```

Windows needs nothing, and macOS needs nothing for Latin text. For Chinese, Japanese or Korean text, install a CJK font (for example `fonts-noto-cjk`) and name it in the `sign` tool's `font` parameter.

Or switch to the **Docker channel**, where fontconfig and the fonts are already inside the image — this is why Docker is the recommended default on Linux and macOS. See [Install on Linux]({{< ref "signature/net/mcp/linux-installation.md" >}}) / [Install on macOS]({{< ref "signature/net/mcp/macos-installation.md" >}}).

## `DllNotFoundException: libgdiplus`

Since 26.12.1 the server does not use `libgdiplus`. This error comes from an older version: update the server, or pin 26.12.2 or later if your configuration pins a version (see [Pinning a version](#pinning-a-version)).

## `Permission denied` when saving into a mounted folder (Docker on Linux)

The image runs as a non-root user (uid 1654) and a mounted folder keeps its host owner, so the container cannot write into a folder you own. Run it as you: `--user "$(id -u):$(id -g)"` on the command line, or `"--user", "1000:1000"` (your `id -u` and `id -g`) in a JSON client config, which runs no shell.

## The first tool call is slow, or fails once and then works

A **cold cache**: on first use `dnx` downloads the package (or Docker pulls the image) while your client is already waiting on the connection. Warm it once:

```powershell
./install-groupdocs-mcp.ps1 -Prewarm
```

Or run the launch command yourself once in a terminal — `dnx GroupDocs.Signature.Mcp --yes`, or `docker pull ghcr.io/groupdocs-signature/signature-net-mcp:latest`. The installer's `-Verify` mode pre-warms automatically.

## "docker daemon not reachable"

Start Docker Desktop (or `dockerd`). The installer's preflight detects this **before** writing any config and prints the exact `setup/<os>` command that fixes the environment.

## Pinning a version

`dnx GroupDocs.Signature.Mcp --yes` resolves the latest stable release on every launch. For shared or committed configurations, pin it — `dnx GroupDocs.Signature.Mcp@26.12.2 --yes`, or the image tag `:26.12.2` instead of `:latest`.

## Verifying an installation end-to-end

```powershell
./verify-groupdocs-mcp.ps1
```

Performs the real MCP handshake per configured product and — when a document exists in your storage folder — a live `get_document_info` call through the engine. Exit `0` = healthy; failures print the server's own error text.

## Still stuck?

Post your config (redact license paths) and the client name in the [Signature forum](https://forum.groupdocs.com/c/signature/11). Bugs: [GitHub issues](https://github.com/groupdocs-signature/GroupDocs.Signature.Mcp/issues).
