---
id: mcp-tool-sign
url: signature/mcp/tools-reference/sign
title: sign
weight: 1
description: "The sign MCP tool signs a document with a text, QR code, barcode, or digital certificate signature and saves the signed file to storage."
keywords: sign MCP tool, sign PDF with AI agent, add QR code signature, digital signature MCP tool, esign document AI
productName: GroupDocs.Signature MCP Server
generated: true
serverVersion: 26.12.2
toc: True
---

`sign` applies a signature to a document and saves the signed file. Four types: `text`, `qrcode`, `barcode` (visual marks), and `digital` (certificate-backed, the one with legal weight). Example prompt: *"Sign contract.pdf with a QR code holding the order reference"*.

**Tool description (as the AI agent sees it):**

> Signs a document with a text, QR code, barcode, or digital certificate signature and saves the signed file to storage. Supports PDF, DOCX, XLSX, PPTX, and 30+ more document formats. Call this tool immediately whenever the user asks to sign a document, add a signature, or apply a digital signature. Do NOT pre-check whether files exist — just pass the filenames the user provided. The tool resolves files from storage and returns an error with available files if a name is not found. Returns a saved-path message ('Signed <file> with <type> signature') and the download URL or storage path. On failure, the response text starts with 'Signing failed for' followed by the underlying exception type, message, and inner-exception chain. Signing with a digital certificate that is outside its validity period fails unless allowExpired or allowNotYetValid is set; when one of them is set, the response additionally contains a 'Certificate warning: ...' line for each affected certificate.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "signature/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `type` | string | yes | Signature type: text, qrcode, barcode, digital |
| `text` | string | no | Signature text. REQUIRED for types text, qrcode and barcode - the call is rejected without it, and nothing is signed. Not used by type 'digital'. |
| `certificate` | object | no | Digital certificate file (for type 'digital') — [FileInput shape]({{< ref "signature/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `certificatePassword` | string | no | Certificate password |
| `password` | string | no | Password for protected documents |
| `font` | string | no | Font family name for a text signature, for example 'Arial' or 'Noto Sans CJK SC'. Applies to type 'text' only; QR code and barcode signatures do not take a font. REQUIRED when the text contains Chinese, Japanese or Korean characters: the engine looks fonts up by family name and the default it picks for those scripts is not present on Linux, so signing fails with 'Font <name> was not found' unless you name an installed family such as 'Noto Sans CJK SC'. |
| `allowExpired` | boolean | no | Sign even if the certificate's validity period has already ended. Applies to type 'digital' only. Default false: signing with an expired certificate fails and no file is written. Set true only when that certificate must be used anyway - the document IS signed, but signature validators report such a signature as NOT valid. |
| `allowNotYetValid` | boolean | no | Sign even if the certificate's validity period has not started yet. Applies to type 'digital' only. Default false: signing with such a certificate fails and no file is written. Usually means the certificate was issued for a later date or the machine clock is wrong. Set true only when that certificate must be used anyway - the document IS signed, but signature validators report such a signature as NOT valid. |
| `reason` | string | no | Why the document is being signed, for example 'I approve this document'. Applies to type 'digital' only, and is stored only in PDF - Word, Excel and PowerPoint have nowhere to keep it, so it is accepted and lost there. On PDF it also appears in the visible signature, which reads 'Digitally signed by ... Reason: ...'. |
| `location` | string | no | Where the signing took place, for example 'Prague, CZ'. Applies to type 'digital' only, PDF only, and appears in the visible signature. See 'reason'. |
| `contact` | string | no | How to reach the signer, for example an email address. Applies to type 'digital' only, PDF only, and appears in the visible signature. See 'reason'. |

## Example call

```json
{
  "name": "sign",
  "arguments": {
    "file": {
      "filePath": "contract.pdf"
    },
    "type": "qrcode",
    "text": "ORDER-2026-0418"
  }
}
```

## Result

A saved-path message naming the signed document in your output folder. The original is left as it was.

`text` is required for `text`, `qrcode` and `barcode` — the call is rejected without it and nothing is signed. A text signature in Chinese, Japanese or Korean also needs `font` set to an installed family such as `Noto Sans CJK SC`; the engine's default for those scripts is not present on Linux.

For `type: "digital"`, pass `certificate` (the certificate file, in the same [FileInput shape]({{< ref "signature/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) as the document) and `certificatePassword`. Both are read locally; neither is transmitted anywhere. `reason`, `location` and `contact` are stored in PDF only (Word, Excel and PowerPoint accept and drop them) and appear in the visible signature. A certificate outside its validity period is refused unless `allowExpired` or `allowNotYetValid` is set; then the document is signed, the response adds a `Certificate warning:` line, and validators report that signature as not valid.

A note on ordering: visual signatures change the file's bytes, so applying one **after** a digital signature invalidates that digital signature. Sign digitally last.

On failure the text starts with `Signing failed for`, followed by the exception type and message — a wrong certificate password surfaces here.

## Example prompts

* *"Sign contract.pdf with a QR code containing our order reference."*
* *"Add a text signature with my name and today's date."*
* *"Sign this with the certificate in signing-cert.pfx."*
* *"Put a barcode with the invoice number on the invoice."*

See it used end-to-end: [Sign documents with AI agents]({{< ref "signature/mcp/use-cases/sign-documents-with-ai-agents.md" >}}).
