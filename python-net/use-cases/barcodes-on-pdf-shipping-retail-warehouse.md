---
id: barcodes-on-pdf-shipping-retail-warehouse
url: /signature/python-net/use-cases/barcodes-on-pdf-shipping-retail-warehouse/
title: How to Add Barcodes to Shipping, Retail and Warehouse PDFs in Python - 4 Tutorials
weight: 1
description: "Add barcodes to PDF labels and documents with GroupDocs.Signature for Python via .NET. Four tutorials: carrier codes on a shipping label, retail codes with computed check digits, a code per contract page, and warehouse codes including a rotated one."
keywords: barcode pdf python, barcode python, code 128, gs1-128, ean-13, upc-a, itf-14, barcode search
productName: GroupDocs.Signature for Python via .NET
structuredData:
    showOrganization: True
toc: true
draft: false
---

{{< alert style="info" >}}
Full working example available on GitHub:
[pdf-barcodes-for-logistics-python](https://github.com/groupdocs-signature/pdf-barcodes-for-logistics-python)
{{< /alert >}}

## Getting Started

Barcode signing is a GroupDocs.Signature capability for Python via .NET that draws a linear
barcode of a chosen symbology onto a page of an existing document, with the human-readable text,
colours and frame you specify. Four tutorials below put seven symbologies on four documents that
carry physical goods and paper, and a fifth step reads every code back.

The symbology is the part you do not get to choose: a parcel carrier, a supermarket till and a
warehouse terminal each expect a different one, and a document that uses the wrong symbology looks
finished while failing at the far end. Everything here was run with GroupDocs.Signature 26.12.0
against the fictional label, product sheet, contract and pick list in the sample repository.

## What These Tutorials Cover

Choosing the symbology per scanner, letting the library compute check digits, printing or
suppressing the readable text, addressing pages individually and by rule, styling a code for a
human reader, and decoding a finished document.

**Prerequisites:**
- Python 3 with `groupdocs-signature-net` 26.12.0
- The font Arial, used for the printed code text
- Without a licence, evaluation mode accepts documents of up to 2 pages

## Understanding the Problem

A barcode has to satisfy somebody else's scanner. Carriers expect Code 128 for a tracking number
and GS1-128 for a logistics unit written in the `(AI)value` form. Retail expects EAN-13 in Europe
and UPC-A in North America, each with a correct check digit. Warehouses expect ITF-14 on an outer
carton. The data is usually right; the symbology, the digit count or the printed size is what goes
wrong, and nobody notices until a parcel is in a hub.

The second difficulty is pages. A contract needs a different code on every page so a scanned stack
can be reassembled, plus one archive code on the last page whatever the page count turns out to be.

## Tutorial 1: Carrier Codes on a Shipping Label

### What You Will Learn

How to write two wide codes that print their number under the bars, and how a GS1 code's text
differs from an ordinary one.

### Step 1: Build the options

```python
tracking = BarcodeSignOptions(TRACKING_NUMBER, BarcodeTypes.CODE128)
tracking.left = 70
tracking.top = 320
tracking.width = 455
tracking.height = 130
tracking.code_text_alignment = CodeTextAlignment.BELOW
tracking.font = make_font(14, bold=True)

sscc = BarcodeSignOptions(SSCC, BarcodeTypes.GS1_CODE128)
sscc.code_text_alignment = CodeTextAlignment.BELOW
sscc.font = make_font(11)
```

### Step 2: Write both in one call

```python
return len(signature.sign(output_path, [tracking, sscc]).succeeded)
```

### Common Issues

The GS1 text keeps its parentheses: `(00)020012340000004176`, application identifier 00 for a
serial shipping container code. Without them `sign` fails with "Expected '(' in GS1 element
string". `code_text_alignment` needs a `SignatureFont` to be worth setting, which is what
`make_font` provides; without a font the printed line uses a default that rarely matches the label.

## Tutorial 2: Retail Codes with Computed Check Digits

### What You Will Learn

How much of the retail code you actually have to supply.

### Step 1: Pass the data digits only

```python
ean = BarcodeSignOptions(EAN13, BarcodeTypes.EAN13)
ean.left = 70
ean.top = 605
ean.width = 185
ean.height = 115
ean.fore_color = BRAND_BLUE
ean.code_text_alignment = CodeTextAlignment.BELOW
ean.font = make_font(12)

upc = BarcodeSignOptions(UPC_A, BarcodeTypes.UPCA)
upc.fore_color = Color.black
```

### Step 2: Let the library finish the number

`EAN13` is 12 digits in the sample and `UPC_A` is 11. The check digit is calculated and printed
with the rest, so a code written as `200123400002` carries `2001234000024` on the bars and the
printed line. GroupDocs' `search` returns the data digits you passed, without the check digit.

### Common Issues

Passing 13 digits to an EAN-13 field is the classic mistake - the library expects the data digits
without the check digit. Retail symbologies also have a defined aspect ratio, so give them fixed
sizes and exact coordinates rather than alignment, and never squeeze the width to fit a layout.

## Tutorial 3: A Code on Every Contract Page

### What You Will Learn

Two ways to address pages, and when each one is right.

### Step 1: One option per page

```python
page_count = signature.get_document_info().page_count

options = []
for page in range(1, page_count + 1):
    page_code = BarcodeSignOptions(f"{CONTRACT_ID}-P{page}", BarcodeTypes.CODE39)
    page_code.page_number = page
    page_code.left = 395
    page_code.top = 78
    page_code.code_text_alignment = CodeTextAlignment.NONE
    options.append(page_code)
```

### Step 2: One option by rule

```python
last_page = PagesSetup()
last_page.last_page = True

archive = BarcodeSignOptions(f"ARCH-{CONTRACT_ID}", BarcodeTypes.CODE128)
archive.pages_setup = last_page
archive.font = make_font(12)
options.append(archive)
```

### Common Issues

Hard-coding the page count is what breaks when a template grows a clause, which is why the loop
reads `get_document_info().page_count` and the archive code uses `PagesSetup` instead of a number.
The per-page codes print no text, because at 160 by 34 points nobody would read it anyway.

## Tutorial 4: Warehouse Codes, Including a Rotated One

### What You Will Learn

The one size limit in this sample that was found by rendering rather than by reading a
specification.

### Step 1: Keep ITF-14 short

```python
# ITF-14 draws a bearer frame; keep it low (measured: 56 is fine, 60 and more
# turns solid black).
case_code = BarcodeSignOptions(ITF14, BarcodeTypes.ITF14)
case_code.height = 56
case_code.code_text_alignment = CodeTextAlignment.NONE
```

### Step 2: Make the bin code findable

```python
bin_border = Border()
bin_border.visible = True
bin_border.color = BRAND_BLUE
bin_border.dash_style = DashStyle.DASH

bin_code = BarcodeSignOptions("A-12-03", BarcodeTypes.CODE93)
bin_code.border = bin_border
bin_code.inner_margins = Padding(6)
```

### Common Issues

`inner_margins` is the quiet zone; it is not set by default, so set it when a border or a background is used.
The order code uses `rotation_angle = 90` to fit the narrow left margin and `transparency` to stay
in the background; both are properties on the same options object, so no second rendering pass is
involved.

## Which step should you add to your pipeline first?

The read-back. The four tutorials differ only in how an options object is filled, and their
mistakes are visible in the output. Decoding confirms the symbology and the data digits. It does
not return the check digit, and the GroupDocs reader is more tolerant than a phone or a hand
scanner, so also scan one printed page whenever you change a size.

## Reading the Codes Back

```python
options = BarcodeSearchOptions()
options.all_pages = True

found = signature.search([options]).signatures
for code in found:
    print(f"  page {code.page_number}, {code.encode_type.type_name}: {code.text}")
```

`search` takes a list and returns a result, so the hits live in `.signatures`.
`encode_type.type_name` reports the detected symbology and `text` the decoded content.

## Sizes That Survive Printing

Three numbers decide whether a code works on paper rather than on screen, and none of them are in
the data.

Height is symbology-specific. ITF-14 has the bearer-frame limit above, and at the other end a code
shortened to fit a crowded layout loses the aspect ratio a scanner expects. The retail codes in
Tutorial 2 keep a fixed `width` and `height` for that reason.

The quiet zone is `inner_margins`, and it is the clear band around the pattern. It is not set by
default; give styled codes one, and check them with a scan of a printed page rather than a PDF
viewer.

The printed text needs its font to exist where the document is rendered. `make_font` asks for
Arial, so a container image without it produces different metrics than a developer laptop does -
install the font in the image rather than changing the code.

## Common Questions

**Do I need a different options class per symbology?**
No. `BarcodeSignOptions` covers all of them; `BarcodeTypes` selects which.

**Can a code sit on a specific set of pages?**
Yes - `PagesSetup` has first, last, even and odd flags, and `page_number` targets exactly one.

**Why does my code look fine but scan badly from paper?**
Usually width or quiet zone. Print resolution is where a compressed code loses its narrow bars.

**Is the Python API different from C# here?**
Only in spelling: snake_case properties, upper-case enum members, `groupdocs.pydrawing.Color`, and
lists passed to `sign` and `search`.

## Summary and Next Steps

Four documents, seven symbologies, two page-addressing styles and one verification pass. I would
settle the symbology with whoever scans the codes before writing any of it, because that decision
dictates the digits, the size and whether the readable text is printed at all.

## See Also

- [Full working example on GitHub](https://github.com/groupdocs-signature/pdf-barcodes-for-logistics-python) - all five methods and the four documents
- [In-depth article about this build](https://blog.groupdocs.com/signature/barcodes-on-pdf-shipping-retail-warehouse-python-net/) - the symbology choices explained
- [The same build in C#](https://docs.groupdocs.com/signature/net/use-cases/barcodes-on-pdf-shipping-retail-warehouse/) - the .NET version of this sample
- [eSign a document with a barcode signature](https://docs.groupdocs.com/signature/python-net/esign-document-with-barcode-signature/) - the full option surface
- [Search for barcode e-signatures](https://docs.groupdocs.com/signature/python-net/search-for-barcode-e-signatures/) - reading codes from a finished document
- [Generate a barcode and sign a document using Python](https://docs.groupdocs.com/signature/python-net/how-to-generate-barcode-and-sign-document-using-python/) - the short introduction
- [Product documentation](https://docs.groupdocs.com/signature/python-net/) - getting started and advanced topics
