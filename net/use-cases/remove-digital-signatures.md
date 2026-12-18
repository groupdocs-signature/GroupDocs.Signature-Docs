---
id: remove-digital-signatures
url: /signature/net/use-cases/remove-digital-signatures/
title: Removing Digital Signatures in .NET - PDF and Word Compared
weight: 1
description: "Remove digital signatures from documents with GroupDocs.Signature for .NET: list the signers, withdraw one party's signature from a PDF, reopen a fully signed PDF, and remove the signature from a Word document - where the API behaves differently."
keywords: remove digital signature, delete signature c#, digitalsearchoptions, subjectname, signaturetype.digital, certificate subject, withdraw signature
productName: GroupDocs.Signature for .NET
structuredData:
    showOrganization: True
toc: true
draft: false
---

{{< alert style="info" >}}
Full working example available on GitHub:
[remove-digital-signatures-dotnet](https://github.com/groupdocs-signature/remove-digital-signatures-dotnet)
{{< /alert >}}

## Introduction

Digital signature removal is a GroupDocs.Signature capability for .NET that deletes certificate
signatures from a document, either one signer's or all of them. Contract workflows need it more
often than signing tutorials suggest: a clause changes and the client has to sign again, an
approval is granted on a purchase that is then revised, an executed agreement has to be reopened
for a correction.

This guide compares the four methods in the sample and, more importantly, the two formats. Per the
docs, PDF supports removing one signature out of several and the other formats do not; that single
fact shapes any service that handles both. Everything here was run with GroupDocs.Signature
26.12.1 on .NET 10 against a two-party signed PDF and a signed DOCX.

## What This Guide Covers

Reading the signers off a document, withdrawing one of them, clearing a PDF completely, clearing a
Word document, and what each of those means for the file afterwards.

**Prerequisites:**
- .NET 10 SDK and GroupDocs.Signature 26.12.1 from NuGet
- A signed PDF and a signed Word document
- Without a licence, evaluation mode accepts documents of up to 2 pages

## Quick Decision Matrix

| If you need to | Use | Works on |
|---|---|---|
| Know who signed and whether it is valid | `Search<DigitalSignature>` | PDF and Word in the sample |
| Withdraw one signer, keep the others | `DigitalSearchOptions.SubjectName` then `Delete(signature)` | PDF |
| Reopen a fully signed document | search all, then `Delete(list)` | PDF |
| Clear signatures from a non-PDF format | `Delete(SignatureType.Digital)` | Word in the sample; most others per the docs |

## Method Comparison Overview

| Method | Selector | Returns | Keeps other signatures |
|---|---|---|---|
| 1. List | none, read-only | `List<DigitalSignature>` | n/a |
| 2. Withdraw one | certificate subject | bool | yes |
| 3. Clear a PDF | the whole search result | `DeleteResult` | no |
| 4. Clear a DOCX | signature type | `DeleteResult` | no, by design |

## The Rule That Applies to Methods 2, 3 and 4

```csharp
File.Copy(sourcePath, outputPath, overwrite: true);
using var signature = new Signature(outputPath);
```

`Delete` writes into the open document and takes no output path. On an executed agreement there is
no spare copy, so this is the line that keeps a clean copy to go back to.

Removal is not redaction. In a PDF, `Delete` appends the change as an incremental update, so the
earlier revision - with the removed signature - is still inside the file and can be recovered from
it. Use removal to change what the page shows and what a search returns, not to erase data.

## Method 1: List the Signers

```csharp
using var signature = new Signature(path);
List<DigitalSignature> found = signature.Search<DigitalSignature>(new DigitalSearchOptions());
foreach (DigitalSignature digital in found)
{
    Console.WriteLine($"  {digital.Certificate?.Subject}, "
                      + $"signed {digital.SignTime:yyyy-MM-dd HH:mm}, valid: {digital.IsValid}");
}
```

`Certificate.Subject` identifies the signer, `SignTime` is the moment stored in the document, and
`IsValid` says whether GroupDocs.Signature finds the signature valid for the document as it is.
This is the method that turns a business instruction - "withdraw the client's signature" - into a
string you can match, and it is how you confirm the result afterwards.

## Method 2: Withdraw One Signer

```csharp
var options = new DigitalSearchOptions { SubjectName = subjectName };
DigitalSignature? signerSignature = signature.Search<DigitalSignature>(options).FirstOrDefault();
if (signerSignature == null)
{
    Console.WriteLine($"Agreement: no signature by {subjectName} found");
    return false;
}

bool removed = signature.Delete(signerSignature);
```

`SubjectName` filters on certificates whose subject contains the text, case ignored. On the
two-party agreement, `"CN=Riley Hart"` finds the client's signature and leaves the supplier's
alone; the sample asserts one signature remaining afterwards.

Two cautions. A contains match on a short fragment can hit two certificates, so keep the value
specific and check the count before deleting. And per the docs this per-signer removal is a PDF
capability - for other formats, see method 4.

## Method 3: Reopen a Fully Signed PDF

```csharp
var toRemove = new List<BaseSignature>(
    signature.Search<DigitalSignature>(new DigitalSearchOptions()));
DeleteResult result = signature.Delete(toRemove);
```

Everything the search returns goes to one `Delete`. `DeleteResult` reports `Succeeded` and
`Failed` per signature, and the visible signature boxes are removed with the signatures, so the
document has no signatures and no signature boxes left in its current revision. Check `Failed` and
search again: 0 in `Failed` alone does not prove that no signature is left.

This is the right method before a correction: the signatures were given for the old content, so
they come off before the edit, and the corrected document is signed again.

## Method 4: Clear a Word Document

```csharp
DeleteResult result = signature.Delete(SignatureType.Digital);
```

No search first, and no per-signer option. The docs say only PDF supports removing one of several
digital signatures; for most other formats they recommend `Delete(SignatureType.Digital)`, which
removes them all at once. The sample's approval carries one signature.

The consequence for an API is concrete: per the docs, a "withdraw approver" endpoint is a PDF
feature. What a DOCX endpoint can offer is "return the document to unsigned", which is a different
promise and has to be labelled as one.

## Side-by-Side: PDF versus Word

| Concern | PDF | Word (one signature in the sample) |
|---|---|---|
| Remove one signature of several | supported | not available, per the docs |
| Remove everything | search then `Delete(list)` | `Delete(SignatureType.Digital)` |
| Search needed first | yes, to select | no |
| Visible signature rendering | removed with the signature | not checked in the sample |
| Typical workflow | withdraw one party, re-sign | revise, then re-approve |

## Common Pitfalls

Matching a subject fragment that is too short. Certificate subjects contain more than a name, and
a loose `SubjectName` on a multi-signer document can select the wrong party.

Assuming the Word path behaves like the PDF path. The docs say it does not, and the difference
would show up when somebody tries to withdraw one approval out of two - a case the sample does not
cover.

Reading `Succeeded` and ignoring `Failed`. A partial removal leaves a document that is neither
signed nor clean, which is the worst state to archive. Check `Failed` and search again: 0 in
`Failed` alone does not prove that no signature is left.

Treating `IsValid` as a trust decision. It reports whether GroupDocs.Signature finds the signature
valid for the document as it is; it is not a decision to trust the certificate. The sample's
self-signed demo certificates report `valid: True` too.

## Which method should you call first?

Method 1, always. It is read-only, it costs one search, and it converts an instruction into the
certificate subject you need for method 2 - as well as telling you whether the document has one
signature or five. Running a removal without it is how the wrong party's signature comes off a
two-party agreement.

## What to Record Around a Removal

The listing is cheap and the question it answers comes back later, so run it on both sides of every
removal and keep both results. The first names the signers and their signing times; the second
proves what is left. A log line that says only "signatures removed: 1" cannot distinguish a
withdrawal from a full clear, and on a DOCX the docs offer only the second of those.

Keep the untouched original outside the service's reach as well. Copying before opening protects
you from the API; it does not protect you from a `SubjectName` that matched the wrong party, and
the untouched copy is the clean way back from that.

## Real-World Use Cases

A clause changes before counter-signature: method 2 withdraws the client's signature, the clause is
amended, the client signs again. A fully executed agreement needs a correction: method 3 reopens
it. A purchase approval is revised: method 4 returns the DOCX to unsigned and it goes back through
approval. In all three the listing runs before and after, because the count is the record.

## Conclusion

Four methods, one protective copy, and one format difference that has to be visible in whatever
API you build on top. I would expose the listing to callers as its own operation rather than hiding
it inside the removals, because "who signed this and does it still validate" is a question people
ask far more often than they ask for a removal.

## See Also

- [Full working example on GitHub](https://github.com/groupdocs-signature/remove-digital-signatures-dotnet) - all four methods, a signed PDF and a signed DOCX
- [In-depth article about this build](https://blog.groupdocs.com/signature/remove-digital-signatures-net/) - the contract workflow behind each method
- [Delete digital signatures from documents](https://docs.groupdocs.com/signature/net/delete-digital-signatures-from-documents/) - the delete API reference
- [Search for digital e-signatures](https://docs.groupdocs.com/signature/net/search-for-digital-e-signatures/) - the search and its options
- [Certificate validity, digests and log levels](https://docs.groupdocs.com/signature/net/use-cases/certificate-validity-hash-and-logging/) - what IsValid checks
- [Product documentation](https://docs.groupdocs.com/signature/net/) - getting started and advanced topics
