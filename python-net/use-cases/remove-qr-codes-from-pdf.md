---
id: remove-qr-codes-from-pdf
url: /signature/python-net/use-cases/remove-qr-codes-from-pdf/
title: How to Remove QR Codes from PDF Documents in Python - 4 Tutorials
weight: 1
description: "Remove QR codes from PDF documents with GroupDocs.Signature for Python via .NET. Four tutorials: delete one code found by its payload, delete a filtered set while keeping one, clear all library-added codes by signature type, and verify the result."
keywords: remove qr code pdf python, delete qr code python, signaturetype.qr_code, epc payment code, qr code search, signature removal, python via .net
productName: GroupDocs.Signature for Python via .NET
structuredData:
    showOrganization: True
toc: true
draft: false
---

{{< alert style="info" >}}
Full working example available on GitHub:
[remove-qr-codes-from-pdf-python](https://github.com/groupdocs-signature/remove-qr-codes-from-pdf-python)
{{< /alert >}}

## Getting Started

QR code removal is a GroupDocs.Signature capability for Python via .NET that deletes codes the
library can find in a document, either one at a time after a search or all at once by signature
type. Four tutorials below work through the cases that come up once a document has been issued: a
paid invoice, a re-issued ticket, a revoked certificate, and the check that proves each result.

Every snippet comes from the sample repository running with `groupdocs-signature-net` 26.12.0
against documents produced by the companion
[QR code signing sample](https://docs.groupdocs.com/signature/python-net/use-cases/qr-codes-on-pdf-invoices-tickets-payments/).

## What These Tutorials Cover

Finding a code by its payload, deleting one signature, deleting a filtered list, deleting a whole
signature type, and reading the document back. Also the two facts that decide whether any of it
behaves: `delete()` writes into the open document, and only codes the library added are
removable.

**Prerequisites:**
- Python 3.5-3.14 (the package's range; tested on 3.13) with `groupdocs-signature-net` 26.12.0
- PDFs that already carry QR codes added through the library
- Without a licence, evaluation mode accepts documents of up to 2 pages

## Understanding the Problem

A document that has left the building is a record. When the code on it has to go - the payment is
settled, the ticket was replaced, the certificate was withdrawn - re-generating the file is rarely
an option: the result is a different file with a new timestamp, anything added after generation is
lost, and the source may not exist any more.

Removal works on the file you hold. The difficulty moves to identification: a ticket carries three
codes in two symbologies, and the one you want is defined by what it contains rather than where it
sits.

## Tutorial 1: Remove One Code Found by Its Payload

### Step 1: Copy, then open the copy

```python
shutil.copyfile(source_path, output_path)
with Signature(output_path) as signature:
```

`delete()` saves into the document that is open and takes no output path. This is the single most
important line in all four tutorials.

### Step 2: Find the code by what it contains

```python
options = QrCodeSearchOptions()
options.all_pages = True
found = signature.search([options]).signatures
payment = next((qr for qr in found if (qr.text or "").startswith("BCD")), None)
if payment is None:
    print("Invoice: no payment QR code found")
    return False
```

### Step 3: Delete it

```python
removed = signature.delete(payment)
```

### Common Issues

`BCD` is the EPC service tag that begins every SEPA payment payload, which makes it a stable
identifier across layouts. `None` from `next()` is a legitimate result - an invoice archived
twice gives exactly that - so treat it as a return value, not an exception. `delete()` with a
single signature returns a bool.

## Tutorial 2: Remove a Set and Keep One Code

### Step 1: Express the rule as an exclusion

```python
access_codes = [qr for qr in signature.search([options]).signatures
                if not (qr.text or "").startswith("BEGIN:VEVENT")]
```

### Step 2: Delete the list in one call

```python
result = signature.delete(access_codes)
print(f"Ticket: {len(result.succeeded)} access code(s) removed, {len(result.failed)} failed -> {output_path}")
```

### Common Issues

The calendar code on this ticket begins with `BEGIN:VEVENT`, so "everything that is not the
calendar code" covers the entrance code, the Aztec stub and any access code added later. Listing
what to remove instead goes stale as documents change.

One search returns QR and Aztec codes together, so the stub needs no second pass. The result's
`succeeded` and `failed` are both lists: a non-empty `failed` is a partial removal, which for a
document about to be archived is a different outcome from success.

## Tutorial 3: Clear Every QR Code

### Step 1: Delete by signature type

```python
result = signature.delete(SignatureType.QR_CODE)
for removed in result.succeeded:
    print(f"  removed QR code on page {removed.page_number}")
```

### Common Issues

Note the spelling - `SignatureType.QR_CODE`, upper case with an underscore, against C#'s
`SignatureType.QrCode`. There is no search and no filter, so this is right when nothing should
remain and wrong whenever one code has to survive; the call reports success either way.

## Tutorial 4: Verify the Result

### Step 1: Search the written file

```python
found = signature.search([options]).signatures
print(f"{os.path.basename(path)}: {len(found)} QR code(s) left")
for qr in found:
    first_line = (qr.text or "").split("\n")[0].strip()
    print(f"  page {qr.page_number}, {qr.encode_type.type_name}: {first_line}")
```

### Common Issues

A `True` from `delete()` reports the call, not the document. `main()` in the sample checks the
return values and the counts left: zero on the invoice, one on the ticket, zero on the
certificate. Printing a single payload line keeps the output readable, since both EPC and
calendar payloads span several lines.

## Which tutorial should you start from?

Tutorial 4. The three removal methods differ only in how much they take, and their mistakes raise
no error: a filter that matched nothing (`delete([])` returns 0 removed and 0 failed) and a filter
that matched everything both come back without one. Searching the written file is the only step
that describes the document, and it costs six lines.

## What Cannot Be Removed

Only signatures added through the library's own `sign()` are removable. A code that is part of
the page artwork (a report writer, a label template, a scan) was never added as a signature. A
default search can still return it, with no signature id. Set `skip_external = True` on the search
options to search only the codes GroupDocs.Signature added. `delete()` does not remove such a code:
a list delete reports it in `failed`, and a delete by type skips it without reporting it.

The practical test takes one line - run tutorial 4 with `skip_external = True` before promising
anything. If the count comes back zero on a document you can see a code on, the code is page
content, and the request needs a different answer: re-generating the page, or redacting it as
content.

Removal is not redaction. In a PDF, `delete()` appends the change as an incremental update, so the
earlier revision - removed code included - is still inside the file and can be recovered from it.
Use removal to change what the page shows and what a search returns, not to erase data.

## Cost, Ordering and the Context Manager

Each `delete()` call saves the document, so one call with a list saves it once instead of once per
code. That is the practical reason tutorial 2 builds a list instead of looping over tutorial 1.

The sample searches and deletes on the same open document, inside one `with Signature(...)` block:
copy, open, search, delete, close.

The sample also separates the two phases: each removal method closes its document, and `main()`
calls the verification method afterwards on the written path. Copying that ordering - remove,
close, then verify in a fresh `Signature` - keeps the check honest, because it reads the file as
any later consumer would.

## Common Questions

**Is the original ever changed?**
Only if you open it. `delete()` writes to the open document, which is why every tutorial that
deletes copies first; tutorial 4 only reads.

**Can I delete a code on one page only?**
Yes - find it with a search and delete that signature; `page_number` on each hit tells you which
is which.

**What is in `failed`?**
Signatures the library found and could not remove. Treat it as a partial result.

**Does the page keep a gap where the code was?**
No. The signature is removed with its rendering and the original page content stays as it was
(with a licence; in evaluation mode every changed file also gets an evaluation text).

## Summary and Next Steps

Copy before opening, identify by payload, delete one, a filtered list, or a type, then count what
is left. I would wire tutorial 4 into the pipeline rather than the tests, because "is this
archived copy clean" is a question about the file, not about the code that produced it.

## See Also

- [Full working example on GitHub](https://github.com/groupdocs-signature/remove-qr-codes-from-pdf-python) - all four methods and the three documents
- [Adding the same codes in Python](https://docs.groupdocs.com/signature/python-net/use-cases/qr-codes-on-pdf-invoices-tickets-payments/) - the companion sample
- [In-depth article about this build](https://blog.groupdocs.com/signature/remove-qr-codes-from-pdf-python-net/) - the three scenarios explained
- [Delete QR code signatures from documents](https://docs.groupdocs.com/signature/python-net/delete-qr-code-signatures-from-documents/) - the delete API reference
- [Search for QR code e-signatures](https://docs.groupdocs.com/signature/python-net/search-for-qr-code-e-signatures/) - the search the filters use
- [Product documentation](https://docs.groupdocs.com/signature/python-net/) - getting started and advanced topics
