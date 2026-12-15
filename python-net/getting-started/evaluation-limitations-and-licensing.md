---
id: evaluation-limitations-and-licensing
url: signature/python-net/licensing
title: Evaluation Limitations and Licensing
linkTitle: Licensing
weight: 6
description: "GroupDocs.Signature for Python via .NET offers a Free Trial and a 30-day Temporary License for evaluation. Learn the evaluation limitations, which licenses work, how to apply one from an environment variable, a file, a stream, or metered keys, and what happens when a license cannot be applied."
keywords: free signature, license, temporary license, evaluation, trial, metered, GROUPDOCS_LIC_PATH, LicenseError, subscription, signature, API
productName: GroupDocs.Signature for Python via .NET
hideChildren: False
toc: True
---

To help you explore the library quickly, GroupDocs.Signature offers a Free Trial and a 30-day Temporary License for evaluation, along with various purchase plans.

{{< alert style="info" >}}
General policies and practices for evaluating, licensing, and purchasing our products are described in the [Purchase Policies and FAQ](https://purchase.groupdocs.com/policies/) section.
{{< /alert >}}

## Free Trial or Temporary License

You can try GroupDocs.Signature without purchasing a license.

### Free Trial

The evaluation version is the same package as the licensed one: it becomes fully licensed when you apply a license, as described below. Without a license, the following limitations apply:

| Operation | Limitation |
| --- | --- |
| Every operation | Documents with more than two pages are not processed. Signing, searching, verifying, previewing, or reading document information raises `GroupDocsSignatureException` with the message "The number of pages cannot exceed 2 in a trial version". |
| Sign | An evaluation line ("Created with evaluation version of GroupDocs.Signature") is added to the top of every page of the signed document, and barcode and QR code images carry a diagonal evaluation mark. |
| Search | Found signatures report masked values. A text signature's text is replaced by the evaluation line, and a barcode or QR code value keeps only its first part: the rest is replaced by asterisks and followed by an evaluation notice (`ABCDEFGHIJKLMN******Recognized by Aspose Barcode Reader evaluation version...` for `ABCDEFGHIJKLMNOPQRST`). |
| Verify | Text, barcode, and QR code verification compares against the masked values, so it reports `is_valid` as `False` even for a document that carries the expected signature. |

### Temporary License

To test GroupDocs.Signature without these limitations, request a 30-day Temporary License. For more information, see the [Get a Temporary License](https://purchase.groupdocs.com/temporary-license) page.

## Which Licenses Work

GroupDocs.Signature for Python via .NET accepts:

- a GroupDocs.Signature for Python via .NET license, and
- a GroupDocs.Signature Product Family license.

A license also covers only the versions released before its subscription ends. The license file is XML, and its `SubscriptionExpiry` element holds that date (`20271231` is 31 December 2027). A version released after it refuses the license and names both dates: "The subscription included in this license allows free upgrades until ..., but this version of the product was released on ...". Renew the subscription, or install a version released before that date.

## How to Set Up a License

{{< alert style="info" >}}
For information on pricing, visit the [Pricing Information](https://purchase.groupdocs.com/pricing/) page.
{{< /alert >}}

Once you have a license, apply it in one of the ways below. A license should be set:

- only once per application, and
- before you use any other GroupDocs.Signature class.

{{< alert style="tip" >}}
The license can be set more than once per application, but set it only once: each `set_license` call takes processing time.
{{< /alert >}}

### Set an Environment Variable

Set the `GROUPDOCS_LIC_PATH` environment variable to the full path of the license file. The license is then applied automatically at the first call into the library, so a variable set after `import groupdocs.signature` still counts, and your code needs no license call at all. The variable may also hold an HTTPS URL: the license is downloaded once and cached in the system's temporary folder.

{{< tabs "set-license-env-var">}}
{{< tab "Windows (Command Prompt)" >}}
```ps
set GROUPDOCS_LIC_PATH=C:\path\to\GroupDocs.Signature.lic
```
{{< /tab >}}
{{< tab "Windows (PowerShell)" >}}
```ps
$env:GROUPDOCS_LIC_PATH = "C:\path\to\GroupDocs.Signature.lic"
```
{{< /tab >}}
{{< tab "Linux" >}}
```bash
export GROUPDOCS_LIC_PATH="/path/to/GroupDocs.Signature.lic"
```
{{< /tab >}}
{{< tab "macOS" >}}
```bash
export GROUPDOCS_LIC_PATH="/path/to/GroupDocs.Signature.lic"
```
{{< /tab >}}
{{< /tabs >}}

{{< alert style="warning" >}}
A license in `GROUPDOCS_LIC_PATH` that cannot be applied raises `LicenseError` (`from groupdocs.signature import LicenseError`) at the first call into the library, and at every call after it until a license is applied. Its message names the variable, the file, and the reason, such as "the file does not exist" or "The license is not valid for this product.". The import itself never fails. To run in evaluation mode instead, with one `LicenseWarning`, set `GROUPDOCS_LIC_STRICT=0`.
{{< /alert >}}

### Set License from a File

The following code sets a license from a file:

{{< tabs "set_license_from_file">}}
{{< tab "Python" >}}
```python
import os

from groupdocs.signature import License


def set_license_from_file():
    # The license file next to the script; change the name to match yours
    license_path = os.path.abspath("GroupDocs.Signature.lic")
    if os.path.exists(license_path):
        # Apply the license once, before using any other GroupDocs.Signature API
        License().set_license(license_path)
        print("License set successfully.")
    else:
        print("License file not found; running in evaluation mode.")


if __name__ == "__main__":
    set_license_from_file()
```
{{< /tab >}}
{{< /tabs >}}

{{< alert style="warning" >}}
`set_license` raises when the license cannot be applied, with the reason as the message:

| Message | Cause |
| --- | --- |
| License file not found | The file does not exist. |
| The license is not valid for this product. | The license is for another product (see [Which Licenses Work](#which-licenses-work)). |
| The subscription included in this license allows free upgrades until ... | The subscription ended before this version was released. |
| Invalid license signature | The license file was modified. |
| The license file is not valid XML | The file is not a license file. |

A license that is applied removes every evaluation limitation.
{{< /alert >}}

### Set License from a Stream

`set_license` also accepts a readable binary stream, such as an open file or an `io.BytesIO` holding the license bytes:

{{< tabs "set_license_from_stream">}}
{{< tab "Python" >}}
```python
import os

from groupdocs.signature import License


def set_license_from_stream():
    license_path = os.path.abspath("GroupDocs.Signature.lic")
    if os.path.exists(license_path):
        with open(license_path, "rb") as stream:
            License().set_license(stream)
        print("License set successfully.")
    else:
        print("License file not found; running in evaluation mode.")


if __name__ == "__main__":
    set_license_from_stream()
```
{{< /tab >}}
{{< /tabs >}}

### Set Metered License

A [Metered License](https://reference.groupdocs.com/signature/python-net/groupdocs.signature/metered/) is an alternative to a license file. It is a usage-based licensing model that may suit customers who prefer to be billed for actual API usage. For more information, refer to the [Metered Licensing FAQ](https://purchase.groupdocs.com/faqs/licensing/metered).

To use it:

1. Create an instance of the `Metered` class.
2. Pass your public and private keys to the `set_metered_key` method.
3. Process your documents.
4. Call `Metered.get_consumption_quantity()` to get the amount of data processed so far, in megabytes.
5. Call `Metered.get_consumption_credit()` to get the number of credits consumed so far.

{{< tabs "set_metered_license">}}
{{< tab "Python" >}}
```python
from groupdocs.signature import Metered


def set_metered_license():
    public_key = "*****"  # Your public key
    private_key = "*****"  # Your private key

    # Skip the call while the placeholder keys are still in place
    if "*" in public_key or "*" in private_key:
        print("Provide your real metered keys to activate metered licensing.")
        return

    # Activate metered (pay-as-you-go) billing for this process
    Metered().set_metered_key(public_key, private_key)
    print("Metered license set successfully.")

    # ... process your documents here ...

    print(f"MB processed: {Metered.get_consumption_quantity()}")
    print(f"Credits used: {Metered.get_consumption_credit()}")


if __name__ == "__main__":
    set_metered_license()
```
{{< /tab >}}
{{< /tabs >}}
