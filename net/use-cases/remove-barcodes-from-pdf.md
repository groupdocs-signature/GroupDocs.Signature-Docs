---
id: remove-barcodes-from-pdf
url: /signature/net/use-cases/remove-barcodes-from-pdf/
title: "Removing Barcodes from PDF Documents in .NET: Integration Guide"
weight: 1
description: "Remove barcodes from PDF documents with GroupDocs.Signature for .NET: delete by symbology, by payload with SkipExternal, by stored signature id, or all added barcodes at once - with a configuration reference and a production checklist."
keywords: remove barcode pdf, delete barcode c#, skipexternal, signatureid, signaturetype.barcode, deleteresult, barcode search
productName: GroupDocs.Signature for .NET
structuredData:
    showOrganization: True
toc: true
draft: false
---

{{< alert style="info" >}}
Full working example available on GitHub:
[remove-barcodes-from-pdf-dotnet](https://github.com/groupdocs-signature/remove-barcodes-from-pdf-dotnet)
{{< /alert >}}

## Overview

Barcode removal is a GroupDocs.Signature capability for .NET that deletes barcodes the library
added to a document, selected by symbology, by payload, by the signature id stored when the code
was written, or not selected at all. Which selector you use is the whole design decision, because
the four behave differently when the filter is wrong.

This guide covers wiring that into a document service: the one rule that protects the original, the
four selectors, what `SkipExternal` changes, and how to verify. Everything comes from the sample
running with GroupDocs.Signature 26.12.1 on .NET 10 against four documents produced by the
[barcode signing sample](https://docs.groupdocs.com/signature/net/use-cases/barcodes-on-pdf-shipping-retail-warehouse/).

## Quickstart

```bash
dotnet run
```

```
...
Product sheet: 1 UPCA code(s) removed, 0 failed -> Result/product-sheet-without-upc.pdf
  removed page-tracking code on page 1
  removed page-tracking code on page 2
Contract: 2 code(s) removed, 0 failed -> Result/contract-without-page-tracking.pdf
Shipping label: 2 code(s) removed, 0 failed -> Result/shipping-label-barcodes-removed.pdf
Pick list: barcode 5d3b288c-72d6-4c8d-a7fb-613db1eff2c3 removed: True -> Result/pick-list-without-bin-code.pdf
...
All barcodes were removed as expected.
```

## Prerequisites

- .NET 10 SDK and GroupDocs.Signature 26.12.1 from NuGet
- PDFs carrying barcodes added through the library
- Without a licence, evaluation mode accepts documents of up to 2 pages

## Core Concepts

Three objects do the work. `Signature` opens the document. `BarcodeSearchOptions` describes which
codes to find - `AllPages`, and `SkipExternal` to exclude barcodes the library did not add.
`BarcodeSignature` is what comes back, carrying `PageNumber`, `EncodeType` and `Text`.

`Delete` takes one signature, a list of signatures, a signature type or a list of types, an id or
a list of ids. The single-signature and single-id forms return a bool; the list and type forms
return a `DeleteResult` with `Succeeded` and `Failed`. The sample uses the list, type and id forms.

The rule that comes before all of them:

```csharp
File.Copy(sourcePath, outputPath, overwrite: true);
using var signature = new Signature(outputPath);
```

`Delete` writes into the open document and takes no output path.

Removal is not redaction. In a PDF, `Delete` appends the change as an incremental update, so the
earlier revision - removed code included - is still inside the file and can be recovered from it.
Use removal to change what the page shows and what a search returns, not to erase data.

## Integration Patterns

### Pattern 1: select by symbology

```csharp
foreach (BarcodeSignature code in
         signature.Search<BarcodeSignature>(new BarcodeSearchOptions { AllPages = true }))
{
    if (code.EncodeType.TypeName == type.TypeName)
    {
        toRemove.Add(code);
    }
}

DeleteResult result = signature.Delete(toRemove);
```

Pass the symbology in as a `BarcodeType` so the call site states the intent:
`RemoveBarcodesOfType(sheet, output, BarcodeTypes.UPCA)`. Compare on `EncodeType.TypeName` - that
is the value the search reports and the type exposes.

Use it when the document carries one code per market or per system and only one of them should
survive, as with an EAN-13 and a UPC-A on the same product sheet.

### Pattern 2: select by payload, with SkipExternal

```csharp
var options = new BarcodeSearchOptions { AllPages = true, SkipExternal = true };

bool isPageCode = code.EncodeType.TypeName == BarcodeTypes.Code39.TypeName
                  && code.Text != null && code.Text.StartsWith($"{contractId}-P");
```

`SkipExternal = true` restricts the search to codes GroupDocs.Signature added. Without it the
search also returns barcodes printed into the page by whatever produced the PDF - which no delete
call can remove - so filter counts stop matching removal counts and the logs become confusing.

The two-part filter here keeps the Code 128 archive code on the last page while removing the Code
39 per-page tracking codes. Internal codes come off before the contract leaves the building; the
archive reference stays.

### Pattern 3: select nothing - remove the lot

```csharp
DeleteResult result = signature.Delete(SignatureType.Barcode);
```

The barcodes added with `Sign`, on all pages and symbologies, in one call, with no search. The
right call for a cancelled shipping label whose tracking code and SSCC must both stop scanning. The
wrong call anywhere a code has to survive, and it reports success while taking it. Check `Failed`,
then search again to confirm nothing is left.

### Pattern 4: select by stored id

```csharp
bool removed = signature.Delete(signatureId);
```

`Sign` returns each added code in `SignResult.Succeeded` with a `SignatureId`. Store those ids
beside your own records and a later removal needs no search and no pattern: it names the signature.
For a pick list whose bin moved, this removes that bin code and cannot touch the case code or the
order code by accident.

This is the pattern to design for if you own the signing side. The other three are what you use
when you do not.

## Configuration Reference

| Setting | Where | Effect |
|---------|-------|--------|
| `AllPages` | `BarcodeSearchOptions` | search the whole document, not page 1 |
| `SkipExternal` | `BarcodeSearchOptions` | return only codes the library added |
| `EncodeType.TypeName` | `BarcodeSignature` | the detected symbology, for comparisons |
| `Text` | `BarcodeSignature` | the payload, for prefix and content filters |
| `PageNumber` | `BarcodeSignature` | which page a hit is on, for logging |
| `SignatureId` | `SignResult.Succeeded` | the id to store for pattern 4 |

## Error Handling

A `DeleteResult` with a non-empty `Failed` is a partial removal: the library found those
signatures and could not remove them. Retrying the same call rarely changes that, so route those
documents to review rather than into a retry loop.

`Delete(signatureId)` returning false means no signature with that id is in the document. In a
service that usually points at a bookkeeping problem - the id belongs to another document, or the
code was already removed - rather than at the library.

A filter that matches nothing is not an error at any level: the search returns an empty list, the
delete removes nothing, and both report success. Only a count check distinguishes that from a
successful removal.

## Where the Signature Id Lives

Pattern 4 only works if the id was captured, and the capture happens one system away from the
removal. At signing time, `SignResult.Succeeded` yields one entry per code with its `SignatureId`;
writing those into the same row that tracks the document - the shipment, the contract, the pick
list - is a small schema change with a large payoff later.

Two practical notes. The id is per signature, not per document, so a label with two codes produces
two ids and they have to be distinguishable by role rather than by order. And removal by id does
not need the payload, the symbology or the page, which means the removal side keeps working when
the layout, the region or the page count changes.

## Production Readiness Checklist

- Copy the source and open the copy; never open the original
- Set `SkipExternal` whenever filtering documents you did not generate
- Persist `SignatureId` values at signing time so later removals can use pattern 4
- Treat a non-empty `Failed` as a partial result needing review
- Verify by checking the return values and listing the written file for the counts left
- Decide what a zero-match means for your workflow before it happens in production

## Which pattern fails most quietly?

Pattern 3. A type-wide delete cannot express an exception, so using it where pattern 1 or 2 was
meant removes the code that had to survive and still returns a healthy-looking result. Patterns 1
and 2 fail loudly by comparison: a wrong filter removes nothing, and the count check catches it on
the next line.

## Frequently Asked Questions

**Can I remove a barcode that was printed into the page?**
No. Only signatures the library added are removable; `SkipExternal` exists to keep the two apart.

**Does the page keep a hole where the code was?**
No. The signature is removed with its rendering, and the page's own content is untouched (with a
licence; in evaluation mode every changed file also gets an evaluation text).

**Is one call with a list faster than a loop?**
Each `Delete` call saves the document, so one call with a list saves it once instead of once per
code.

**Where does SignatureId come from?**
`SignResult.Succeeded` at signing time. Search returns an id for most codes but not for every one,
so store the id that `Sign` returned.

## Conclusion

Four selectors, one rule and one check. I would design for pattern 4 from the signing side and
keep patterns 1 and 2 for documents that arrive from elsewhere, because an id is the only selector
that cannot match the wrong code.

## See Also

- [Full working example on GitHub](https://github.com/groupdocs-signature/remove-barcodes-from-pdf-dotnet) - all five methods and four documents
- [Adding these barcodes](https://docs.groupdocs.com/signature/net/use-cases/barcodes-on-pdf-shipping-retail-warehouse/) - the companion sample
- [In-depth article about this build](https://blog.groupdocs.com/signature/remove-barcodes-from-pdf-net/) - the workflow behind each removal
- [Delete barcode signatures from documents](https://docs.groupdocs.com/signature/net/delete-barcode-signatures-from-documents/) - the delete API reference
- [Advanced search for barcode signatures](https://docs.groupdocs.com/signature/net/advanced-search-for-barcode-signatures/) - search options including SkipExternal
- [Product documentation](https://docs.groupdocs.com/signature/net/) - getting started and advanced topics
