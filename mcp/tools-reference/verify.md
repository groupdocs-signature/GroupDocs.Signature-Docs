---
id: mcp-tool-verify
url: signature/mcp/tools-reference/verify
title: verify
weight: 2
description: "The verify MCP tool checks the signatures in a document and returns what it found, whether the digital signatures verify, and certificate warnings as JSON."
keywords: verify MCP tool, verify document signature AI, check if document is signed, validate digital signature MCP
productName: GroupDocs.Signature MCP Server
generated: true
serverVersion: 26.12.1
toc: True
---

`verify` checks the signatures in a document and reports what is there and whether it holds up. Pass `type` as `text`, `qrcode`, `barcode`, `digital`, or `all` (the default); `text` narrows text, QR code and barcode results to signatures that contain that value. It is the single call behind *"is this signed, and is it still valid?"*. Example prompt: *"Verify the signatures on contract_signed.pdf"*.

**Tool description (as the AI agent sees it):**

> Checks the signatures in a document and reports what is there and whether it holds up. Supports text, QR code, barcode, and digital signatures. Supports PDF, DOCX, XLSX, PPTX, and 30+ more document formats. Call this tool immediately whenever the user asks to verify a signature, check if a document is signed, or validate a signature. Do NOT pre-check whether files exist — just pass the filename the user provided. The tool resolves files from storage and returns an error with available files if a name is not found. Returns a JSON object with `found` (how many signatures matched), `signatures` (one entry each, with its `type`; text, QR code and barcode entries carry `page`, which is 1-based, where `page: 0` means the signature sits outside the page body - in a header or a footer), `isValid`, and `certificateWarnings` (array, empty when nothing is wrong). `isValid` is true only when every digital signature passed its cryptographic check; it is null when the document has no digital signature, because text, QR code and barcode signatures carry nothing to verify - for those, `found` is the answer. `isValid` does NOT cover whether the certificate behind a digital signature was inside its validity period: always report `certificateWarnings` too, because a signature can be `isValid: true` here and still be rejected by Adobe Acrobat or Word. On failure, the response text starts with 'Verification failed for' followed by the underlying exception type, message, and inner-exception chain.

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | object | yes | The document — see [FileInput shape]({{< ref "signature/mcp/tools-reference/_index.md#the-fileinput-shape" >}}) |
| `type` | string | no | Signature type to check: text, qrcode, barcode, digital, all |
| `text` | string | no | Only report signatures whose text contains this value. Applies to types text, qrcode and barcode; ignored for 'digital', which has no text. |
| `password` | string | no | Password for protected documents |

## Example call

```json
{
  "name": "verify",
  "arguments": {
    "file": {
      "filePath": "contract_signed.pdf"
    },
    "type": "all"
  }
}
```

## Result

A JSON object with four fields:

* `found` — how many signatures matched.
* `signatures` — one entry per signature with its `type`; text, QR code and barcode entries carry a 1-based `page` (`page: 0` means a header or footer).
* `isValid` — `true` only when every digital signature passed its cryptographic check; `null` when the document has no digital signature, because text, QR code and barcode marks carry nothing to verify — for those, `found` is the answer.
* `certificateWarnings` — an array, empty when nothing is wrong.

Read the result precisely: `isValid` does **not** cover whether the certificate was inside its validity period. A signature can be `isValid: true` here and still be rejected by Adobe Acrobat or Word, so always report `certificateWarnings` too. A text or QR result means the expected mark is present — it says nothing about tampering. The distinction matters whenever the answer feeds a compliance decision.

On failure the text starts with `Verification failed for`, followed by the exception type and message.

## Example prompts

* *"Verify the signatures on contract_signed.pdf."*
* *"Is this document digitally signed and still valid?"*
* *"Check every signature type and tell me which ones pass."*

See it used end-to-end: [Verify signed documents]({{< ref "signature/mcp/use-cases/verify-signed-documents.md" >}}).
