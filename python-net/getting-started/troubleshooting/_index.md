---
id: troubleshooting
url: signature/python-net/getting-started/troubleshooting
title: Troubleshooting
weight: 9
description: "Common issues you may face while signing documents with GroupDocs.Signature for Python via .NET, and how to solve them: ICU, fonts, libgdiplus in older versions, evaluation limits, licensing, and installation."
keywords: GroupDocs.Signature, troubleshooting, known issues, errors, GLIBC_2.38, ICU, libgdiplus, Gdip, fonts, Times New Roman, ttf-mscorefonts-installer, evaluation, license, pip, docker
productName: GroupDocs.Signature for Python via .NET
hideChildren: False
toc: True
---
This page describes issues you may face while signing documents with GroupDocs.Signature for Python via .NET, and their solutions.

## Platform dependencies (Linux and macOS)

**The Python process ends abruptly with "Couldn't find a valid ICU package"** (Linux): the .NET runtime bundled in the wheel cannot start without ICU. Install it (`sudo apt-get install -y libicu-dev` on Debian and Ubuntu); any ICU version your distribution ships works. Do not set `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` to work around it.

**"The type initializer for 'Gdip' threw an exception"**: the installed version is older than 26.12. Since 26.12 the library draws signatures with its own graphics engine and needs no `libgdiplus`; upgrade with `pip install --upgrade groupdocs-signature-net`. Versions up to 26.10 need `libgdiplus` on Linux, or `mono-libgdiplus` on macOS, for stamps, text rendered as an image, borders and transparency, PowerPoint and image files, and previews.

**"Font <name> was not found"** (Linux): no installed font has the family the signature names. Install the package that holds it (`ttf-mscorefonts-installer` for Verdana and the other Microsoft families) and run `fc-cache -f`, or set the signature's font to a font that is installed. Times New Roman, Arial and Courier New, the default fonts among them, are drawn in the Liberation fonts or in DejaVu when they are missing; up to 26.10 they raised "Font Times New Roman was not found" or "Font Arial was not found" instead. **"Font SimSun was not found"** means East Asian text whose font is not a CJK family: install one, such as `fonts-noto-cjk`, and set the signature's font to it (`Noto Sans CJK JP`). [How to Sign PDFs in a Linux Container]({{< ref "signature/python-net/use-cases/signing-documents-linux-container-fonts.md" >}}) covers fonts in depth.

**"Package 'ttf-mscorefonts-installer' has no installation candidate"**: the package is not in the default repositories. Enable the `contrib` component on Debian, or `multiverse` on Ubuntu (`sudo add-apt-repository -y multiverse`), and accept the license agreement first. The exact commands are in [System Requirements]({{< ref "signature/python-net/getting-started/system-requirements.md" >}}).

## Evaluation mode and licensing

**"The number of pages cannot exceed 2 in a trial version"**: you are running without a license, and the document has more than two pages. Apply a license or set the `GROUPDOCS_LIC_PATH` environment variable.

**Signed pages carry "Created with evaluation version of GroupDocs.Signature"**, **search reports an evaluation notice instead of a signature's text**, or **verification returns `is_valid = False` for a document that carries the expected signature**: these are the other evaluation limits. Apply a license to remove them.

**`LicenseError` at the first call, or an exception from `License().set_license()`**: the license cannot be applied, and the message says why.

- "License file not found", or "the file does not exist" for `GROUPDOCS_LIC_PATH`: check the path, and in Docker check the volume mount.
- "The license is not valid for this product.": the license is for another product. Use a GroupDocs.Signature for Python via .NET or a GroupDocs.Signature Product Family license.
- "The subscription included in this license allows free upgrades until ...": the subscription ended before this version was released. Renew it, or install a version released before that date.
- "Invalid license signature" or "The license file is not valid XML": the file was modified, or is not a license file.

To run in evaluation mode instead, set `GROUPDOCS_LIC_STRICT=0`: the failure becomes one `LicenseWarning`. See [Evaluation Limitations and Licensing]({{< ref "signature/python-net/getting-started/evaluation-limitations-and-licensing.md" >}}).

## Installation

**`is not a supported wheel on this platform` or `No matching distribution found`**: check that the system meets the [System Requirements]({{< ref "signature/python-net/getting-started/system-requirements.md" >}}):

- Linux needs x86-64 with glibc 2.27 or newer, and macOS needs version 12 or newer.
- pip must be 20.3 or newer to recognize the wheel tags: run `python -m pip install --upgrade pip` (on Python 3.5, `python -m pip install "pip==20.3.4"`).
- On Windows, use a 64-bit Python: there is no 32-bit wheel.
- On an Intel Mac, a Python built against a pre-11 macOS SDK reports its system as macOS 10.16. Use pip 24.1 or newer, or run `SYSTEM_VERSION_COMPAT=0 pip install groupdocs-signature-net`.

**``ImportError: /lib64/libc.so.6: version `GLIBC_2.38' not found (required by .../groupdocs/signature.cpython-312-x86_64-linux-gnu.so)``** (Linux; the file name carries your Python version): version 26.1 is installed. Its Linux wheel needs glibc 2.38 although its tag promises any Linux, so pip installs it on RHEL 8 and 9, Debian 12 and Ubuntu 22.04, and the import fails there. Upgrade with `pip install --upgrade groupdocs-signature-net`: 26.10 and later need glibc 2.27 and run on a stock RHEL 9.

**`pip install groupdocs_signature_net-*.whl` fails in PowerShell**: PowerShell does not expand a `*` wildcard for a native command. Name the wheel file explicitly.

## Docker

**The mounted license or output path is wrong when running `docker run` from Git Bash on Windows**: Git Bash rewrites container paths. Run `export MSYS_NO_PATHCONV=1` before `docker run`.

See [Running in Docker]({{< ref "signature/python-net/getting-started/running-in-docker.md" >}}) for a complete Dockerfile with every package the library needs.

## Related articles

- [System requirements]({{< ref "signature/python-net/getting-started/system-requirements.md" >}}): supported systems, pip, and the Linux packages (ICU, fontconfig, and the optional Microsoft core fonts).
- [Evaluation limitations and licensing]({{< ref "signature/python-net/getting-started/evaluation-limitations-and-licensing.md" >}}): trial limits and every way to apply a license.
- [Running in Docker]({{< ref "signature/python-net/getting-started/running-in-docker.md" >}}): a minimal image that signs a PDF.
- [Technical Support]({{< ref "signature/python-net/technical-support.md" >}}): ask on the forum when your issue is not listed here.
