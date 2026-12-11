---
id: qr-codes-on-pdf-invoices-tickets-payments
url: /signature/net/use-cases/qr-codes-on-pdf-invoices-tickets-payments/
title: 6 Methods to Put QR Codes on Invoices, Tickets and Certificates in .NET
weight: 1
description: "Add QR codes to real PDF documents with GroupDocs.Signature for .NET: a SEPA payment code on an invoice, entrance and calendar codes on a ticket, a vCard with a logo on a letter, a verification code on every certificate page, and two methods that read the codes back."
keywords: qr code pdf, qr code c#, epc qr code, girocode, vcard qr code, event qr code, aztec code, qr code search
productName: GroupDocs.Signature for .NET
structuredData:
    showOrganization: True
toc: true
draft: false
---

{{< alert style="info" >}}
Full working example available on GitHub:
[real-life-qr-codes-on-pdf-dotnet](https://github.com/groupdocs-signature/real-life-qr-codes-on-pdf-dotnet)
{{< /alert >}}

## Overview

QR code signing is a GroupDocs.Signature capability for .NET that draws a QR code onto a page of
an existing document and encodes structured data into it when you give it a typed payload rather
than a string. That distinction is what makes the codes below useful: a banking app fills in a
transfer from the invoice code, a phone offers to save the event from the ticket code, and an
address book takes the sender straight off the letter.

Six methods are shown here, four that add codes and two that read them back. Every output quoted
comes from running the sample with GroupDocs.Signature 26.12.0 on .NET 10 against the four
fictional documents in the repository.

## What This Use Case Covers

The payload types `EPC`, `Event` and `VCard`; both placement models, absolute coordinates and
alignment with a margin; `AllPages`; the appearance options including a logo inside the code; and
searching a finished document to decode what is in it.

**Prerequisites:**
- .NET 10 SDK and GroupDocs.Signature 26.12.0 from NuGet
- Without a licence, evaluation mode accepts documents of up to 2 pages

## Why a Code Generator Plus a PDF Writer Falls Short

The common approach is a QR library that returns a bitmap and a PDF library that stamps it. It
works, and it leaves you owning the two things that break. The payload is written out by hand,
so an EPC block with a field in the wrong order produces a code that scans into gibberish in a
banking app while looking perfect on screen. The placement is in whatever unit the PDF library
uses, with a temporary image file in between.

What that pipeline never gives you is the reverse direction. Reading a code out of a finished
PDF means rasterising pages and running a decoder, which is enough work that most teams skip
verification entirely.

## Repository Structure

```
Program.cs              six methods, one per scenario plus two readers
documents/              invoice, event ticket, business letter, certificate, logo
Result/                 four signed outputs, written on each run
```

## Method 1: A Payment Code on an Invoice

### How It Works

An `EPC` object holds the beneficiary, IBAN, BIC, amount and remittance reference. Assigned to
`QrCodeSignOptions.Data`, it is encoded as the European Payments Council payload behind a
GiroCode, which banking apps read as a prepared transfer.

### Implementation

```csharp
var payment = new EPC
{
    Name = "Bluefield Office Supplies GmbH",
    IBAN = "DE50000000000123456789",
    BIC = "EXMPDEFFXXX",
    Amount = 1284.50,
    Remittance = "INV-2026-10457"
};

var options = new QrCodeSignOptions
{
    EncodeType = QrCodeTypes.QR,
    Data = payment,
    Left = 420, Top = 672, Width = 100, Height = 100
};

int added = signature.Sign(outputPath, options).Succeeded.Count;
```

### Important Considerations

Absolute `Left`/`Top` is the right choice here because the invoice already has an empty area
inside its payment box. Use it when the document dictates the spot, and alignment when the code
only has to stay in a corner. `Succeeded.Count` tells you how many codes were written, which is
worth checking rather than assuming.

## Method 2: Three Codes on One Ticket

### How It Works

A `List<SignOptions>` passed to one `Sign` call writes several codes in a single pass: a styled
entrance code, a small calendar code built from an `Event`, and an Aztec stub code rotated 90
degrees.

### Implementation

```csharp
var entrance = new QrCodeSignOptions("TICKET:HLDC26-A7K3-0198;PASS:FULL-2D;SEAT:F21",
    QrCodeTypes.QR)
{
    Left = 292, Top = 140, Width = 108, Height = 108,
    ForeColor = BrandBlue,
    Background = new Background { Color = BrandLight },
    Border = new Border { Visible = true, Color = BrandBlue, Weight = 1.5 },
    InnerMargins = new Padding(6)
};

var stub = new QrCodeSignOptions("HLDC26-A7K3-0198-STUB", QrCodeTypes.Aztec)
{
    Left = 450, Top = 200, Width = 82, Height = 82, RotationAngle = 90,
    InnerMargins = new Padding(4)
};

signature.Sign(outputPath, new List<SignOptions> { entrance, calendar, stub });
```

### Important Considerations

`InnerMargins` is the quiet zone. Add a background or a border without it and the pattern runs
into the frame, which scanners handle badly even though the PDF looks fine. `QrCodeTypes.Aztec`
suits a narrow strip because it stays square at small sizes, and `RotationAngle` turns it to fit
a vertical stub.

## Method 3: A Contact Card with a Logo

### How It Works

A `VCard` object with an `Address` becomes a contact a phone can save. `LogoStream` draws an
image in the middle of the code, and alignment with a margin keeps it in the corner regardless of
page size.

### Implementation

```csharp
using var logo = File.OpenRead(logoPath);

var options = new QrCodeSignOptions
{
    EncodeType = QrCodeTypes.QR,
    Data = card,
    LogoStream = logo,
    Width = 96, Height = 96,
    HorizontalAlignment = HorizontalAlignment.Right,
    VerticalAlignment = VerticalAlignment.Top,
    Margin = new Padding { Right = 40, Top = 96 }
};
```

### Important Considerations

The stream has to stay open until `Sign` returns, so open it with `using` in the same scope. A
logo works because QR error correction tolerates a covered centre; a large logo on a dense
payload does not, so test a scan after changing either.

## Method 4: The Same Code on Every Page

### How It Works

`AllPages = true` repeats one option on each page of the document, so every page carries the
verification link on its own.

### Implementation

```csharp
var options = new QrCodeSignOptions(CertificateUrl, QrCodeTypes.QR)
{
    AllPages = true,
    Width = 80, Height = 80,
    HorizontalAlignment = HorizontalAlignment.Left,
    VerticalAlignment = VerticalAlignment.Bottom,
    Margin = new Padding { Left = 58, Bottom = 92 },
    ForeColor = BrandBlue,
    Transparency = 0.1
};
```

### Important Considerations

This matters for documents that get separated: a single page pulled out of a certificate still
links back to the issuer. `Transparency` at 0.1 keeps the code readable over a decorated
background; raising it much further trades scannability for looks.

## Method 5: Reading the Payment Data Back

### How It Works

`Search<QrCodeSignature>` finds the codes, and `GetData<EPC>()` returns the payload as the object
it was built from, so checking it is field comparison rather than string parsing.

### Implementation

```csharp
var found = signature.Search<QrCodeSignature>(new QrCodeSearchOptions { AllPages = true });
foreach (QrCodeSignature qr in found)
{
    EPC? payment = qr.GetData<EPC>();
    if (payment == null) continue;

    return payment.IBAN == ExpectedIban
        && Math.Abs(payment.Amount - 1284.50) < 0.001;
}
```

### Important Considerations

`GetData<T>()` returns null when the code is not that payload type, so skip rather than throw
when a document holds several kinds of code. This is the check an accounts team wants before an
invoice batch is released.

## Method 6: Finding the Verification Codes

### How It Works

The same search narrowed by text: `Text` with `MatchType.Contains` returns only the codes whose
content includes the verification host, and the count confirms one per page.

### Implementation

```csharp
var options = new QrCodeSearchOptions
{
    AllPages = true,
    Text = "verify.example.org",
    MatchType = TextMatchType.Contains
};

var found = signature.Search<QrCodeSignature>(options);
foreach (QrCodeSignature qr in found)
{
    Console.WriteLine($"Verification QR on page {qr.PageNumber}: {qr.Text}");
}
```

### Important Considerations

Filtering in the search rather than in your own loop keeps the result small on long documents,
and `PageNumber` on each hit is what lets you report which page failed when a count comes back
short.

## Which Method Should You Reach for First?

Whichever of methods 1 to 4 matches your document, followed immediately by 5 or 6. Styling and
placement errors are visible the moment you open the output, so they fix themselves. A wrong
payload is invisible: the code renders and scans, and carries the wrong IBAN or a dead link
until somebody tries it.

## Common Questions

**Can one call write codes to different pages?**
Yes. Give each `QrCodeSignOptions` its own `PageNumber`, or use `PagesSetup` for first, last, even
or odd pages.

**Does the input document change in any other way?**
No. The code is added as a signature on the page; the rest of the file is written through
unchanged.

**What else can `Data` take?**
Besides `EPC`, `Event` and `VCard`, plain text through the constructor, and your own object when
you set a custom data encryption or serialisation.

**Why Aztec instead of QR for the stub?**
It stays square and dense at small sizes, which suits a narrow strip. Both are read by the same
`Search<QrCodeSignature>` call.

## Summary and When to Use Which Method

Methods 1 to 4 are one per document shape: a fixed box, several codes at once, a corner that must
survive resizing, and every page. Methods 5 and 6 are the verification pass, and I would treat
them as part of the signing job rather than an optional extra, because they are the only way to
know a finished batch is right.

## See Also

- [Full working example on GitHub](https://github.com/groupdocs-signature/real-life-qr-codes-on-pdf-dotnet) - the four documents and all six methods
- [In-depth article about this build](https://blog.groupdocs.com/signature/qr-codes-on-pdf-invoices-tickets-payments-net/) - the payload formats and placement decisions
- [eSign a document with a QR code signature](https://docs.groupdocs.com/signature/net/esign-document-with-qr-code-signature/) - the full option surface
- [Search for QR code e-signatures](https://docs.groupdocs.com/signature/net/search-for-qr-code-e-signatures/) - finding codes in a finished document
- [Advanced search for QR code signatures](https://docs.groupdocs.com/signature/net/advanced-search-for-qr-code-signatures/) - text matching and page selection
- [Delete QR code signatures from documents](https://docs.groupdocs.com/signature/net/delete-qr-code-signatures-from-documents/) - removing a code you added
- [Product documentation](https://docs.groupdocs.com/signature/net/) - getting started and advanced topics
