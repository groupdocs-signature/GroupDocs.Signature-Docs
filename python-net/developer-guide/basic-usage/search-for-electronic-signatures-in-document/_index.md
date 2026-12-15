---
id: search-for-electronic-signatures-in-document
url: signature/python-net/search-for-electronic-signatures-in-document
title: Search for Electronic Signatures in Document
linkTitle: Search
weight: 4
description: "This topic explains how to search for document electronic signatures and their details using Python"
keywords: electronic signature, search for document electronic signature, python signature search
productName: GroupDocs.Signature for Python via .NET
hideChildren: False
structuredData:
    showOrganization: True
    application:    
        name: Search for electronic signatures in Python    
        description: Search and find electronic signatures in documents using Python language by GroupDocs.Signature for Python via .NET APIs
        productCode: signature
        productPlatform: python-net 
    showVideo: True
    howTo:
        name: How to search for electronic signatures in documents using Python 
        description: Learn how to find and analyze electronic signatures in documents using Python
        steps:
        - name: Load document for searching
          text: Create an instance of the Signature object by passing file path or stream as a constructor parameter.
        - name: Set up search options 
          text: Create appropriate search options based on the type of signature you want to find.
        - name: Search for signatures and process results 
          text: Call the search method with search options and process the returned signatures.
---
Electronically signed documents can be searched for specific signatures for different purposes, such as signature properties review, verification, and analysis.

[**GroupDocs.Signature for Python via .NET**](https://products.groupdocs.com/signature/python-net) API allows you to search signatures within documents based on various search filters and returns a [SearchResult](https://reference.groupdocs.com/signature/python-net/groupdocs.signature.domain/searchresult/) whose `signatures` property lists the electronic signatures that match the search criteria.

Here's a basic example of how to search for signatures in a document using Python:

{{< tabs "search-for-electronic-signatures-in-document-example-36">}}
{{< tab "Python" >}}
```python
from groupdocs.signature import Signature
from groupdocs.signature.options import TextSearchOptions

# Open the signed document
with Signature("signed.pdf") as signature:
    # Search for text signatures: pass a list of search options
    result = signature.search([TextSearchOptions()])

    # Process found signatures
    for text_signature in result.signatures:
        print(f"Found text signature: {text_signature.text}")
        print(f"Page number: {text_signature.page_number}")
        print(f"Position: X={text_signature.left}, Y={text_signature.top}")
```
{{< /tab >}}
{{< tab "signed.pdf" >}}
{{< tab-text >}}
`signed.pdf` is the sample file used in this example. Click [here](/signature/python-net/_sample_files/developer-guide/basic-usage/search-for-electronic-signatures-in-document/signed.pdf) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< /tabs >}}

The following articles discover how to find e-signatures of different types inside documents:
