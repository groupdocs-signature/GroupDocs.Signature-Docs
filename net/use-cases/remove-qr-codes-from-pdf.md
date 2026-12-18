---
id: remove-qr-codes-from-pdf
url: /signature/net/use-cases/remove-qr-codes-from-pdf/
title: 4 Methods to Remove QR Codes from PDF Documents in .NET
weight: 1
description: "Remove QR codes from PDF documents with GroupDocs.Signature for .NET: delete one code found by its payload, delete several while keeping one, clear every code the library added, by type, and verify what is left."
keywords: remove qr code pdf, delete qr code c#, deleteresult, signaturetype.qrcode, epc payment code, qr code search, signature removal
productName: GroupDocs.Signature for .NET
structuredData:
    showOrganization: True
toc: true
draft: false
---

{{< alert style="info" >}}
Full working example available on GitHub:
[remove-qr-codes-from-pdf-dotnet](https://github.com/groupdocs-signature/remove-qr-codes-from-pdf-dotnet)
{{< /alert >}}

## Overview

QR code removal is a GroupDocs.Signature capability for .NET that deletes codes the library can
find in a document, either individually after a search or all at once by signature type. The need
shows up later in a document's life than signing does: an invoice has been paid and the archived
copy should no longer show the payment code, a ticket was re-issued, a certificate was revoked.

Four methods cover it. Each is shown with the code from the sample and the considerations that
decide whether the result is what you wanted. Everything here was run with GroupDocs.Signature
26.12.1 on .NET 10 against three documents that the companion
[QR code signing sample](https://docs.groupdocs.com/signature/net/use-cases/qr-codes-on-pdf-invoices-tickets-payments/)
produced.

## What This Use Case Covers

Deleting one code identified by its payload, deleting a set while keeping a specific code,
clearing every QR code the library added in one call, and confirming the document's real state afterwards.

**Prerequisites:**
- .NET 10 SDK and GroupDocs.Signature 26.12.1 from NuGet
- PDFs that already carry QR codes added through the library
- Without a licence, evaluation mode accepts documents of up to 2 pages

## Why Re-Generating the Document Is Not the Answer

The obvious alternative is to produce the document again without the code. That works while the
document is still a draft and stops working the moment it has been issued: a sent invoice, an
issued certificate or a ticket already in a wallet is a record, and re-rendering it produces a
different file with a new timestamp, possibly a different layout, and none of the things that
were added to it afterwards.

There is also the case where you do not have the source any more. Removal operates on the file
you hold: it appends a small update to the file and leaves the rest of the content as it was.

## The Rule That Governs Every Method Below

`Delete` writes into the document that is open. It takes no output path. Open the original and
delete from it, and the original is what changes.

```csharp
File.Copy(sourcePath, outputPath, overwrite: true);
using var signature = new Signature(outputPath);
```

Every method in the sample that deletes starts with those two lines; the List method only reads.
Skip them and your archive copy is the only copy, minus a code.

Removal is not redaction. In a PDF, `Delete` appends the change as an incremental update, so the
earlier revision - removed code included - is still inside the file and can be recovered from it.
Use removal to change what the page shows and what a search returns, not to erase data.

## Method 1: Remove One Code Found by Its Payload

### How It Works

Search the document, pick the signature whose text identifies it, pass that one object to
`Delete`. For a payment code the identifier is the EPC service tag `BCD`, which begins every SEPA
payment payload.

### Implementation

```csharp
List<QrCodeSignature> found =
    signature.Search<QrCodeSignature>(new QrCodeSearchOptions { AllPages = true });
QrCodeSignature? payment =
    found.FirstOrDefault(qr => qr.Text != null && qr.Text.StartsWith("BCD"));
if (payment == null)
{
    Console.WriteLine("Invoice: no payment QR code found");
    return false;
}

bool removed = signature.Delete(payment);
```

### Important Considerations

Match on the payload rather than on coordinates: `Text.StartsWith("BCD")` survives a layout
change, a different page size or a code that moved. `Delete` with a single signature returns a
bool, and a null result from the search is a legitimate outcome worth handling - a document that
was already cleaned gives exactly that.

## Method 2: Remove a Set and Keep One Code

### How It Works

Collect the signatures to remove into a `List<BaseSignature>` and delete them in one call. The
filter is written as an exclusion so that codes added later are covered without touching this
code.

### Implementation

```csharp
var accessCodes = new List<BaseSignature>();
foreach (QrCodeSignature qr in
         signature.Search<QrCodeSignature>(new QrCodeSearchOptions { AllPages = true }))
{
    bool isCalendarCode = qr.Text != null && qr.Text.StartsWith("BEGIN:VEVENT");
    if (!isCalendarCode)
    {
        accessCodes.Add(qr);
    }
}

DeleteResult result = signature.Delete(accessCodes);
```

### Important Considerations

A re-issued ticket should lose its entrance code and its Aztec stub while the calendar entry
keeps working, and the calendar code on this ticket begins with `BEGIN:VEVENT`. Writing the
filter as "everything that is not the calendar code" means a ticket that later gains a second
access code is still handled.

One search covers both symbologies: `QrCodeSearchOptions` returns QR and Aztec codes together, so
the stub needs no second pass. `DeleteResult` carries `Succeeded` and `Failed`, and a partial
removal is exactly the case where reading only the success count misleads you.

## Method 3: Clear Every QR Code in One Call

### How It Works

`Delete(SignatureType.QrCode)` removes the QR-code signatures across all pages without a search.

### Implementation

```csharp
DeleteResult result = signature.Delete(SignatureType.QrCode);
foreach (BaseSignature removed in result.Succeeded)
{
    Console.WriteLine($"  removed QR code on page {removed.PageNumber}");
}
```

### Important Considerations

This is the right method when the intent is "no QR codes at all", as for a revoked certificate
whose copy should no longer carry its verification code on any page. It is the wrong method
whenever one code has to survive, because there is no filter.

Only codes added through the library's `Sign` method are signatures. A code that is part of the
page artwork (a report writer, a label template, a scan) was never added as a signature. A default
search can still return it, with no `SignatureId`. Set `SkipExternal = true` to search only the
codes GroupDocs.Signature added. `Delete` does not remove such a code: a list delete reports it in
`Failed`, and a delete by type skips it without reporting it.

## Method 4: Confirm What Is Left

### How It Works

Search the changed file and report every remaining code with its page, symbology and the first
line of its text.

### Implementation

```csharp
List<QrCodeSignature> found =
    signature.Search<QrCodeSignature>(new QrCodeSearchOptions { AllPages = true });
Console.WriteLine($"{Path.GetFileName(path)}: {found.Count} QR code(s) left");
foreach (QrCodeSignature qr in found)
{
    string firstLine = (qr.Text ?? string.Empty).Split('\n')[0].Trim();
    Console.WriteLine($"  page {qr.PageNumber}, {qr.EncodeType.TypeName}: {firstLine}");
}
```

### Important Considerations

A `true` from `Delete` says the call succeeded, not that the document is clean. The sample checks
the return values and the counts left: zero codes left on the invoice, exactly one on the ticket,
zero on the certificate. Printing the first payload line keeps the log readable, since EPC and
calendar payloads are both multi-line.

## Which method fits which intent?

Method 1 when one named code must go and the rest stay. Method 2 when several go and something
specific survives. Method 3 when nothing should remain. Method 4 always, because it is the only
step that reports the document rather than the call. The expensive mistake is reaching for
method 3 where method 2 was meant: there is no filter, so a kept code disappears quietly.

## Cost and Ordering

Each `Delete` call saves the document, so one call with a list saves it once instead of once per
code. That is the practical reason to prefer method 2 over a loop around method 1 whenever more
than one code has to go.

Order matters in one place: run the search before the delete. The sample searches and deletes on
the same open document.

## Common Questions

**Does removal leave a gap on the page?**
The signature is removed with its visible rendering; the page keeps its original content (with a
licence; in evaluation mode every changed file also gets an evaluation text).

**Can I remove a code somebody else's tool printed into the PDF?**
No. Only signatures added through the library are removable; printed artwork is page content.

**Is the original ever modified?**
Only if you open it. `Delete` writes to the open document, which is why every method here that
deletes copies first.

**What does `Failed` contain?**
Signatures the library found but could not remove. Treat a non-empty `Failed` as a partial
result, not a warning.

## Summary and Next Steps

One rule and four methods: copy before opening, then delete by payload, by filtered set, or by
type, and verify. I would wire method 4 into the pipeline rather than the test suite, because the
question "is this archived copy really clean" is the one an auditor asks.

## See Also

- [Full working example on GitHub](https://github.com/groupdocs-signature/remove-qr-codes-from-pdf-dotnet) - all four methods and the three documents
- [Adding the same codes](https://docs.groupdocs.com/signature/net/use-cases/qr-codes-on-pdf-invoices-tickets-payments/) - the companion sample that produced these inputs
- [In-depth article about this build](https://blog.groupdocs.com/signature/remove-qr-codes-from-pdf-net/) - the three scenarios explained
- [Delete QR code signatures from documents](https://docs.groupdocs.com/signature/net/delete-qr-code-signatures-from-documents/) - the delete API reference
- [Advanced search for QR code signatures](https://docs.groupdocs.com/signature/net/advanced-search-for-qr-code-signatures/) - the search options used above
- [Product documentation](https://docs.groupdocs.com/signature/net/) - getting started and advanced topics
