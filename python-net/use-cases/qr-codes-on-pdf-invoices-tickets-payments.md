---
id: qr-codes-on-pdf-invoices-tickets-payments
url: /signature/python-net/use-cases/qr-codes-on-pdf-invoices-tickets-payments/
title: "QR Codes on Invoices, Tickets and Certificates in Python: Integration Guide"
weight: 1
description: "Integrate GroupDocs.Signature for Python via .NET to put QR codes on real PDF documents: EPC payment codes, calendar and vCard payloads, per-page verification links, and reading the codes back by parsing the EPC text."
keywords: qr code pdf python, epc qr code, girocode, vcard qr code, event qr code, aztec code, qr code search, python via .net
productName: GroupDocs.Signature for Python via .NET
structuredData:
    showOrganization: True
toc: true
draft: false
---

{{< alert style="info" >}}
Full working example available on GitHub:
[qr-codes-on-invoices-and-tickets-python](https://github.com/groupdocs-signature/qr-codes-on-invoices-and-tickets-python)
{{< /alert >}}

## Overview

QR code signing is a GroupDocs.Signature capability for Python via .NET that draws a QR code onto
a page of an existing document and encodes structured data into it when you assign a typed payload
to the options. That last part is what separates a code a phone understands from a code that
scans into a wall of text: a banking app fills in a transfer from an `EPC` payload, a calendar
offers the event from an `Event`, an address book saves the sender from a `VCard`.

This guide covers the integration itself - how the options object is assembled in Python, how
placement works, and how to read a finished document back. Everything here comes from the sample
repository running with GroupDocs.Signature 26.12.0 against four fictional documents: an invoice,
an event ticket, a letter and a two-page certificate.

## Quickstart

```bash
pip install -r requirements.txt
python qr_codes_on_pdf_demo.py
```

```
Invoice: SEPA payment QR: 1 code(s) -> Result/invoice-with-payment-qr.pdf
Ticket: entrance QR, calendar QR, Aztec stub: 3 code(s) -> Result/event-ticket-with-qr-codes.pdf
Letter: vCard QR with logo: 1 code(s) -> Result/business-letter-with-contact-qr.pdf
Certificate: verification QR on all pages: 2 code(s) -> Result/certificate-with-verification-qr.pdf
```

## Prerequisites

- Python 3 with `groupdocs-signature-net` 26.12.0
- Four PDFs and a logo image to work on
- Without a licence, evaluation mode accepts documents of up to 2 pages

## Core Concepts

Three objects carry the whole integration. `Signature` opens the document and is used as a context
manager. `QrCodeSignOptions` describes one code: payload, position, size, appearance.
`QrCodeSearchOptions` describes a lookup over a finished file.

Two details of the binding shape the code you write. Objects are assembled field by field, with no
initializer syntax, so a `Background` or a `Border` is built and then assigned. And enum members
are upper case - `QrCodeTypes.AZTEC`, `TextMatchType.CONTAINS` - which is the first thing to check
when a name from a C# example does not resolve.

## Integration Patterns

### Pattern 1: a typed payload at a fixed position

When the document already has a box reserved for the code, place it with absolute coordinates and
let the payload object carry the data.

```python
payment = EPC()
payment.name = "Bluefield Office Supplies GmbH"
payment.iban = PAYMENT_IBAN
payment.bic = "EXMPDEFFXXX"
payment.amount = PAYMENT_AMOUNT
payment.remittance = "INV-2026-10457"

options = QrCodeSignOptions()
options.encode_type = QrCodeTypes.QR
options.data = payment
options.left = 420
options.top = 672
options.width = 100
options.height = 100

added = len(signature.sign(output_path, options).succeeded)
```

Notes that matter in production:

- `sign` returns a result; `succeeded` holds what was written, so the count is worth asserting.
- `options.data` accepts `EPC`, `Event` or `VCard`; a plain string goes through the constructor
  instead, as `QrCodeSignOptions(text, QrCodeTypes.QR)`.
- Absolute coordinates are in points from the top left of the page.

### Pattern 2: several codes, styled, in one call

```python
entrance = QrCodeSignOptions("TICKET:HLDC26-A7K3-0198;PASS:FULL-2D;SEAT:F21", QrCodeTypes.QR)
entrance.fore_color = BRAND_BLUE
entrance_background = Background()
entrance_background.color = BRAND_LIGHT
entrance.background = entrance_background
entrance.inner_margins = Padding(6)

stub = QrCodeSignOptions("HLDC26-A7K3-0198-STUB", QrCodeTypes.AZTEC)
stub.rotation_angle = 90
stub.inner_margins = Padding(4)

signature.sign(output_path, [entrance, calendar, stub])
```

A list of options goes to one `sign` call, so all codes on the page are written in one pass.
`inner_margins` is the quiet zone, the clear band between the pattern and a background or border;
it is not set by default, so set it on styled codes.

For the corner case - a code that must survive a change of page size - swap coordinates for
alignment:

```python
options.horizontal_alignment = HorizontalAlignment.RIGHT
options.vertical_alignment = VerticalAlignment.TOP
options.margin = Padding(right=40, top=96)
options.logo_stream = logo        # an open file, kept open until sign returns
```

### Pattern 3: reading the codes back

```python
options = QrCodeSearchOptions()
options.all_pages = True

for qr in signature.search([options]).signatures:
    lines = qr.text.splitlines()
    if len(lines) < 11 or lines[0] != "BCD":
        continue
    name, iban, amount, remittance = lines[5], lines[6], lines[7], lines[10]
    amount_value = float(amount.replace("EUR", ""))
```

This is the one place where the Python integration is not a transliteration of the .NET one. There
is no typed `get_data` for EPC in the binding, so the payload is read as the text it is: service tag
`BCD`, version, character set, `SCT`, BIC, name, IBAN, amount, purpose, reference, remittance,
information - one per line, in that order. Check the line count and the service tag before
indexing, because a document can hold other kinds of code.

`search` takes a list and returns a result object, so the hits come from `.signatures`, each with
`page_number` and `text`.

## Configuration Reference

| Setting | Property | Note |
|---------|----------|------|
| Symbology | `encode_type` | `QrCodeTypes.QR`, `AZTEC`, `DATA_MATRIX` |
| Payload | `data` or the constructor | object for typed payloads, string for text |
| Position | `left` / `top` | points from the top left of the page |
| Position by rule | `horizontal_alignment`, `vertical_alignment`, `margin` | survives a page-size change |
| Pages | `all_pages`, `page_number`, `PagesSetup` | one option can cover every page |
| Appearance | `fore_color`, `background`, `border`, `inner_margins`, `transparency` | keep the quiet zone |
| Logo | `logo_stream` | file object, opened with the document |
| Search filter | `text` + `match_type` | `TextMatchType.CONTAINS` and friends |

## Error Handling

A missing input file is the common first failure, and the sample checks all five paths before it
signs anything rather than leaving a half-written output set behind.

An exception from `sign` comes out of the call directly; GroupDocs errors carry a .NET stack trace
after the first line, so logging `str(error).splitlines()[0]` keeps a log readable.

A returned count lower than the number of options you passed is the quiet failure mode, so treat
it as an error. The count does not catch everything: a code at coordinates far outside the page is
still counted as signed, so check coordinates against the page size yourself.

A `search` that finds nothing on a document you just signed is nearly always a scope problem -
`all_pages` left at its default, or a `text` filter that does not match the payload you wrote.

## Production Readiness Checklist

- Build payloads as `EPC`, `Event` or `VCard` objects, never as hand-written strings
- Assert the count returned by `sign` for every document
- Keep `inner_margins` on any styled code, and scan a printed page before raising `transparency`
- Open the logo file in the same `with` statement as the document
- Guard the EPC parse on the `BCD` service tag and the line count
- Read one document per batch back and compare the fields against your records

## Which part of this should you verify first?

The payload. Placement and styling show up the moment you open the output, so those mistakes fix
themselves. A payload error is invisible: the code renders, scans, and carries a wrong IBAN or a
dead link through the whole batch. Decode one finished document in the same run and compare the
fields with what you meant to write.

## Frequently Asked Questions

**Can one call write codes to different pages?**
Yes. Give each options object its own `page_number`, or use `PagesSetup` for first, last, even or
odd pages.

**Does the rest of the document change?**
The page content does not: the code is added on the page and the rest is kept. The PDF is saved
again, so its producer and modification date change.

**Why is there no typed `get_data` here?**
The Python binding has no equivalent of .NET's `GetData<EPC>()` - its `get_data()` expects JSON -
so structured payloads are read from `text`. For EPC that is a fixed line order, which is stable and documented
by the EPC specification.

**Does a logo always work?**
Up to a point. Error correction tolerates a covered centre, but a large logo over a long payload
stops scanning, so test a real phone after changing either.

## Conclusion

Four documents, three payload types, two placement models and one read-back. I expected the port
from C# to be mechanical and it almost was - only the EPC decode needed real work, and the result
is arguably clearer about what an EPC payload actually contains.

## See Also

- [Full working example on GitHub](https://github.com/groupdocs-signature/qr-codes-on-invoices-and-tickets-python) - all six methods and the four documents
- [In-depth article about this build](https://blog.groupdocs.com/signature/qr-codes-on-pdf-invoices-tickets-payments-python-net/) - the payload formats and the EPC parsing
- [The same build in C#](https://docs.groupdocs.com/signature/net/use-cases/qr-codes-on-pdf-invoices-tickets-payments/) - where the read-back uses `GetData<EPC>()`
- [eSign a document with a QR code signature](https://docs.groupdocs.com/signature/python-net/esign-document-with-qr-code-signature/) - the full option surface
- [Search for QR code e-signatures](https://docs.groupdocs.com/signature/python-net/search-for-qr-code-e-signatures/) - finding codes in a finished document
- [Generate a QR code and sign a document using Python](https://docs.groupdocs.com/signature/python-net/how-to-generate-qrcode-and-sign-document-using-python/) - the short introduction
- [Product documentation](https://docs.groupdocs.com/signature/python-net/) - getting started and advanced topics
