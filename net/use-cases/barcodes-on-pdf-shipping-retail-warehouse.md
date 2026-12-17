---
id: barcodes-on-pdf-shipping-retail-warehouse
url: /signature/net/use-cases/barcodes-on-pdf-shipping-retail-warehouse/
title: 5 Ways to Add Barcodes to Shipping, Retail and Warehouse PDFs in .NET
weight: 1
description: "Compare five barcode methods with GroupDocs.Signature for .NET: Code 128 and GS1-128 on a shipping label, EAN-13 and UPC-A with computed check digits, a Code 39 code per contract page, ITF-14 and Code 93 on a pick list, and a reader that names each symbology."
keywords: barcode pdf, barcode c#, code 128, gs1-128, ean-13, upc-a, itf-14, check digit, barcode search
productName: GroupDocs.Signature for .NET
structuredData:
    showOrganization: True
toc: true
draft: false
---

{{< alert style="info" >}}
Full working example available on GitHub:
[pdf-barcodes-shipping-retail-warehouse-dotnet](https://github.com/groupdocs-signature/pdf-barcodes-shipping-retail-warehouse-dotnet)
{{< /alert >}}

## Introduction

Barcode signing is a GroupDocs.Signature capability for .NET that draws a linear barcode of a
chosen symbology onto a page of an existing document, with the human-readable text, colours and
frame you specify. Unlike most document features, the choice here is not yours: the symbology is
dictated by the scanner at the other end, and a parcel carrier, a supermarket till and a
warehouse terminal each want a different one.

This guide compares five methods across four documents, with seven symbologies between them. All
of it comes from running the sample with GroupDocs.Signature 26.12.0 on .NET 10 against the
fictional label, product sheet, contract and pick list in the repository.

## What This Guide Covers

Which symbology belongs on which document, how check digits are handled, when to print the code
text and when to suppress it, addressing pages individually and by rule, styling a code for a
human reader, and reading the codes back with the symbology they were detected as.

**Prerequisites:**
- .NET 10 SDK and GroupDocs.Signature 26.12.0 from NuGet
- The font Arial for the printed code text
- Without a licence, evaluation mode accepts documents of up to 2 pages

## Quick Decision Matrix

| If the document is | Use | Because |
|---|---|---|
| A carrier shipping label | Code 128 and GS1-128 | carriers expect them, and GS1 adds application identifiers |
| A retail product sheet | EAN-13 or UPC-A | region decides: EAN-13 in Europe, UPC-A in North America |
| An outer carton or case label | ITF-14 | the standard trade-unit code, with its bearer frame |
| A multi-page contract | Code 39 per page, Code 128 for archive | short alphanumeric ids, one per page, plus one summary code |
| A warehouse pick list | Code 93 and Code 128 | compact alphanumeric codes for bins and orders |

## Method Comparison Overview

| Method | Symbologies | Data passed | Check digit | Code text |
|---|---|---|---|---|
| 1. Shipping label | Code 128, GS1-128 | tracking number, `(00)` SSCC | n/a | printed below |
| 2. Retail sheet | EAN-13, UPC-A | 12 and 11 digits | added by the library | printed below |
| 3. Contract pages | Code 39, Code 128 | id plus page number | n/a | suppressed, then printed |
| 4. Pick list | ITF-14, Code 93, Code 128 | 13 digits, bin, order | added for ITF-14 | mixed |
| 5. Reader | all of the above | none | n/a | returned as text |

## Detailed Method Analysis

### Method 1: Shipping Label

Two wide codes, both read from a distance, both printing their number below the bars.

```csharp
var tracking = new BarcodeSignOptions(TrackingNumber, BarcodeTypes.Code128)
{
    Left = 70, Top = 320, Width = 455, Height = 130,
    CodeTextAlignment = CodeTextAlignment.Below,
    Font = new SignatureFont { FamilyName = "Arial", Size = 14, Bold = true }
};

var sscc = new BarcodeSignOptions(Sscc, BarcodeTypes.GS1Code128)
{
    Left = 70, Top = 505, Width = 455, Height = 125,
    CodeTextAlignment = CodeTextAlignment.Below,
    Font = new SignatureFont { FamilyName = "Arial", Size = 11 }
};
```

The GS1-128 text is written in the `(AI)value` form - here `(00)020012340000004176`, application
identifier 00 for a serial shipping container code. Keep the parentheses: they are how the
application identifier is expressed in the human-readable text.

### Method 2: Retail Product Sheet

```csharp
var ean = new BarcodeSignOptions(Ean13, BarcodeTypes.EAN13)
{
    Left = 70, Top = 605, Width = 185, Height = 115,
    ForeColor = BrandBlue,
    CodeTextAlignment = CodeTextAlignment.Below,
    Font = new SignatureFont { FamilyName = "Arial", Size = 12 }
};
```

Pass the data digits only: 12 for EAN-13, 11 for UPC-A. The library computes the check digit and
prints it, so the arithmetic that usually gets copied from a blog post is not your problem. Both
codes get fixed sizes and exact coordinates, because retail symbologies have a defined shape and
the sheet has frames drawn for them.

### Method 3: A Code on Every Contract Page

```csharp
int pageCount = signature.GetDocumentInfo().PageCount;

for (int page = 1; page <= pageCount; page++)
{
    options.Add(new BarcodeSignOptions($"{ContractId}-P{page}", BarcodeTypes.Code39)
    {
        PageNumber = page,
        Left = 395, Top = 78, Width = 160, Height = 34,
        CodeTextAlignment = CodeTextAlignment.None
    });
}

options.Add(new BarcodeSignOptions($"ARCH-{ContractId}", BarcodeTypes.Code128)
{
    PagesSetup = new PagesSetup { LastPage = true },
    Left = 40, Top = 590, Width = 340, Height = 70,
    CodeTextAlignment = CodeTextAlignment.Below,
    Font = new SignatureFont { FamilyName = "Arial", Size = 12 }
});
```

Each page carries a different text, so a scanned stack can be sorted back into documents with the
page order intact. The per-page codes print no text, since they are small and nobody reads them.
The archive code is placed by rule rather than number: `PagesSetup { LastPage = true }` works for
any page count, which matters when contract templates grow.

### Method 4: Warehouse Pick List

```csharp
// ITF-14 draws a bearer frame; keep the height low.
var caseCode = new BarcodeSignOptions(Itf14, BarcodeTypes.ITF14)
{
    Left = 130, Top = 410, Width = 200, Height = 56,
    CodeTextAlignment = CodeTextAlignment.None
};

var orderCode = new BarcodeSignOptions("SO-2026-77104", BarcodeTypes.Code128)
{
    Left = 10, Top = 360, Width = 220, Height = 46,
    RotationAngle = 90,
    Transparency = 0.25,
    CodeTextAlignment = CodeTextAlignment.None
};
```

The measured detail here is the ITF-14 height. Its bearer frame fills in at 60 points and above,
printing the code as a solid black block; 56 renders correctly. The bin code, left out above,
goes the other way and is styled to be found by eye: a dashed border, a light background and
`InnerMargins` for the quiet zone. The order code is rotated into the narrow left margin and
dimmed so it does not compete with the picking instructions.

### Method 5: Reading Every Code Back

```csharp
var found = signature.Search<BarcodeSignature>(new BarcodeSearchOptions { AllPages = true });
foreach (BarcodeSignature code in found)
{
    Console.WriteLine($"  page {code.PageNumber}, {code.EncodeType.TypeName}: {code.Text}");
}
```

`EncodeType.TypeName` reports the symbology that was detected and `Text` the data as it was passed
in - for EAN-13, UPC-A and ITF-14 that is without the check digit, which the library computes and
prints in the readable line rather than returning here. A receiving system usually needs both
values: a code that decodes to the right digits but as the wrong symbology is still rejected
downstream.

## Side-by-Side Feature Comparison

| Concern | Code 128 | GS1-128 | EAN-13 / UPC-A | ITF-14 | Code 39 / 93 |
|---|---|---|---|---|---|
| Content | alphanumeric | AI-structured | fixed-length digits | 14 digits | alphanumeric |
| Check digit | none | none | added by library | added by library | none |
| Typical use | tracking, orders | logistics units | retail products | outer cartons | internal ids |
| Density | high | high | fixed | low | lower |
| Height caution | none | none | keep the aspect | 56 points or less | none |

## Common Pitfalls

Height and quiet zone cause more failures than data does. ITF-14 above 56 points fills its
bearer frame. A styled code without `InnerMargins` loses the clear band a scanner needs. A code
compressed below its symbology's minimum width will scan from a screen and fail from paper,
because print is where the resolution is lost.

On the data side, the mistakes cluster around digit counts: 13 digits in an EAN-13 field when the
library expects 12 plus a computed check digit, or an SSCC written without its `(00)` prefix.

Two more are worth knowing before they cost you a print run. The printed code text needs the font
you name to exist on the machine that renders the document, so a container image without Arial
produces a different metric than your laptop did. And a per-page loop built from a hard-coded page
count drifts the moment a template gains a page, which is why method 3 reads
`GetDocumentInfo().PageCount` and places the archive code by rule instead of by number.

## Which method should you implement first?

The reader. Methods 1 to 4 place an option; their mistakes show in the output. Method 5 tells you
the code decodes as the symbology and digits you intended, which nobody can confirm by eye. The
check digit is not in that answer: the library prints it under the bars and the search returns
what you passed in, so a printed page stays the final check.

## Real-World Use Cases

Fulfilment: a label service writes Code 128 and GS1-128 for the carrier and keeps the decoded
values with the shipment record. Retail onboarding: a product sheet generator stamps EAN-13 or
UPC-A per region from one article number. Document archives: a contract pipeline barcodes each
page before scanning, so a mixed stack can be reassembled automatically.

## Conclusion

Four documents, seven symbologies, five methods. I would start from the decision matrix rather
than from the API: once the symbology is settled by whoever scans the code, the rest of the work
is sizes, text and where on the page it goes.

## See Also

- [Full working example on GitHub](https://github.com/groupdocs-signature/pdf-barcodes-shipping-retail-warehouse-dotnet) - the four documents and all five methods
- [In-depth article about this build](https://blog.groupdocs.com/signature/barcodes-on-pdf-shipping-retail-warehouse-net/) - the symbology choices explained
- [eSign a document with a barcode signature](https://docs.groupdocs.com/signature/net/esign-document-with-barcode-signature/) - the full option surface
- [Search for barcode e-signatures](https://docs.groupdocs.com/signature/net/search-for-barcode-e-signatures/) - reading codes from a finished document
- [Advanced search for barcode signatures](https://docs.groupdocs.com/signature/net/advanced-search-for-barcode-signatures/) - page selection and symbology filters
- [Delete barcode signatures from documents](https://docs.groupdocs.com/signature/net/delete-barcode-signatures-from-documents/) - removing a code you added
- [Product documentation](https://docs.groupdocs.com/signature/net/) - getting started and advanced topics
