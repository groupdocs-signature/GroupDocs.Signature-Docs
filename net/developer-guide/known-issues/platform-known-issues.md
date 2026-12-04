---
id: platform-known-issues
url: signature/net/platform-known-issues
aliases:
    - /signature/net/net-standard-2-0-api-limitations/
title: Platform known issues
weight: 1
description: "Known issues of GroupDocs.Signature for .NET per platform: a temporary limitation of PPTX digital signatures on .NET Framework, and fonts on Linux and macOS."
keywords: GroupDocs.Signature for .NET, known issues, .NET Framework 4.8, PPTX, digital signature, Linux, macOS, fonts
productName: GroupDocs.Signature for .NET
hideChildren: False
toc: True
---

## .NET Framework: PPTX digital signatures

Temporary limitation: on .NET Framework 4.8 and 4.6.2, digital signing of PPTX presentations fails with some certificate files, depending on how the PFX stores its private key. Other formats are not affected; .NET 6, 8 and 10 work with all certificate files.

What to do if you see the error:

- Sign PPTX presentations from a .NET 6, .NET 8 or .NET 10 application.
- Or export the certificate again so that its private key is stored for the "Microsoft Enhanced RSA and AES Cryptographic Provider". A PFX made this way signs PPTX presentations on .NET Framework as well.

Word, Excel and PDF documents sign with every certificate file on all platforms.

## Linux and macOS: fonts

Starting with version 26.12, the .NET 6, .NET 8 and .NET 10 builds do not use System.Drawing. You no longer need libgdiplus or the `System.Drawing.EnableUnixSupport` switch. If your project sets the switch, you can remove it; it does no harm.

Fonts are still needed. Text, stamp, barcode and QR code signatures and document previews draw text with the fonts installed on the machine. When a font is not installed, signing can fail with the message "Font ... was not found", and no document is written. Minimal Linux images, such as the official .NET runtime images, have no fonts.

On Debian-based Linux distributions install fontconfig, FreeType and the fonts your documents use, for example the Microsoft core fonts:

```bash
sudo apt-get install fontconfig libfreetype6 ttf-mscorefonts-installer
```

In a container, add the same packages to the Dockerfile. [Signing documents in a Linux container]({{< ref "signature/net/use-cases/signing-documents-linux-container-fonts.md" >}}) shows a complete Dockerfile and how to pick a font that is installed.

Versions before 26.12 still use System.Drawing on Linux and macOS. With them, install libgdiplus and set the switch in your application project:

```xml
<ItemGroup>
  <RuntimeHostConfigurationOption Include="System.Drawing.EnableUnixSupport" Value="true" />
</ItemGroup>
```

Without them, these versions throw `GroupDocsSignatureException` with the message "The type initializer for 'Gdip' threw an exception".

## .NET Standard

GroupDocs.Signature for .NET no longer ships a .NET Standard build: it was removed in version 26.9. Use the .NET Framework, .NET 6, .NET 8 or .NET 10 build; see [System Requirements]({{< ref "signature/net/getting-started/system-requirements.md" >}}).
