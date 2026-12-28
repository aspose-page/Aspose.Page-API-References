---
title: Aspose::Page::XPS::Presentation::Pdf::PdfDigitalSignatureDetails::PdfDigitalSignatureDetails constructor
linktitle: PdfDigitalSignatureDetails
second_title: Aspose.Page for C++
description: 'Aspose::Page::XPS::Presentation::Pdf::PdfDigitalSignatureDetails::PdfDigitalSignatureDetails constructor. Initializes a new instance of the PdfDigitalSignatureDetails class in C++.'
type: docs
weight: 100
url: /cpp/aspose.page.xps.presentation.pdf/pdfdigitalsignaturedetails/pdfdigitalsignaturedetails/
---
## PdfDigitalSignatureDetails::PdfDigitalSignatureDetails constructor


Initializes a new instance of the [PdfDigitalSignatureDetails](../) class.

```cpp
Aspose::Page::XPS::Presentation::Pdf::PdfDigitalSignatureDetails::PdfDigitalSignatureDetails(const System::SharedPtr<System::Security::Cryptography::X509Certificates::X509Certificate2> &certificate, const System::String &reason, const System::String &location, System::DateTime signatureDate, PdfDigitalSignatureHashAlgorithm hashAlgorithm)
```


| Parameter | Type | Description |
| --- | --- | --- |
| certificate | const System::SharedPtr\<System::Security::Cryptography::X509Certificates::X509Certificate2\>\& | The certificate. |
| reason | const System::String\& | The reason. |
| location | const System::String\& | The location. |
| signatureDate | System::DateTime | The signature date. |
| hashAlgorithm | PdfDigitalSignatureHashAlgorithm | The hash algorithm. |

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [X509Certificate2](../../../system.security.cryptography.x509certificates/x509certificate2/)
* Class [String](../../../system/string/)
* Class [DateTime](../../../system/datetime/)
* Enum [PdfDigitalSignatureHashAlgorithm](../../pdfdigitalsignaturehashalgorithm/)
* Class [PdfDigitalSignatureDetails](../)
* Namespace [Aspose::Page::XPS::Presentation::Pdf](../../)
* Library [Aspose.Page for C++](../../../)
