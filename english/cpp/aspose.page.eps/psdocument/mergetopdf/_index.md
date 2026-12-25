---
title: Aspose::Page::EPS::PsDocument::MergeToPdf method
linktitle: MergeToPdf
second_title: Aspose.Page for C++
description: 'Aspose::Page::EPS::PsDocument::MergeToPdf method. Merges PS/EPS files to a device in C++.'
type: docs
weight: 3700
url: /cpp/aspose.page.eps/psdocument/mergetopdf/
---
## PsDocument::MergeToPdf(const System::SharedPtr\<System::IO::Stream\>\&, const System::ArrayPtr\<System::String\>\&, const System::SharedPtr\<SaveOptions\>\&) method


Merges PS/EPS files to a device.

```cpp
void Aspose::Page::EPS::PsDocument::MergeToPdf(const System::SharedPtr<System::IO::Stream> &pdfStream, const System::ArrayPtr<System::String> &filesForMerge, const System::SharedPtr<SaveOptions> &options)
```


| Parameter | Type | Description |
| --- | --- | --- |
| filesForMerge | const System::SharedPtr\<System::IO::Stream\>\& | PS/EPS files for merging with this file to an output device. |
| pdfStream | const System::ArrayPtr\<System::String\>\& | An output PDF stream. |
| options | const System::SharedPtr\<SaveOptions\>\& | Contains flags that specify output of errors thrown during conversion. |

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [SaveOptions](../../../aspose.page/saveoptions/)
* Class [PsDocument](../)
* Namespace [Aspose::Page::EPS](../../)
* Library [Aspose.Page for C++](../../../)
## PsDocument::MergeToPdf(const System::String\&, const System::ArrayPtr\<System::String\>\&, const System::SharedPtr\<SaveOptions\>\&) method


Merges PS/EPS files to a device.

```cpp
void Aspose::Page::EPS::PsDocument::MergeToPdf(const System::String &outPdfFilePath, const System::ArrayPtr<System::String> &filesForMerge, const System::SharedPtr<SaveOptions> &options)
```


| Parameter | Type | Description |
| --- | --- | --- |
| filesForMerge | const System::String\& | PS/EPS files for merging with this file to an output device. |
| outPdfFilePath | const System::ArrayPtr\<System::String\>\& | An output PDF file path. |
| options | const System::SharedPtr\<SaveOptions\>\& | Contains flags that specify output of errors thrown during conversion. |

## See Also

* Class [String](../../../system/string/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [SaveOptions](../../../aspose.page/saveoptions/)
* Class [PsDocument](../)
* Namespace [Aspose::Page::EPS](../../)
* Library [Aspose.Page for C++](../../../)
