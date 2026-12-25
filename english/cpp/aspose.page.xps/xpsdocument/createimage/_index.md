---
title: Aspose::Page::XPS::XpsDocument::CreateImage method
linktitle: CreateImage
second_title: Aspose.Page for C++
description: 'Aspose::Page::XPS::XpsDocument::CreateImage method. Creates a new image resource out of stream  in C++.'
type: docs
weight: 1700
url: /cpp/aspose.page.xps/xpsdocument/createimage/
---
## XpsDocument::CreateImage(const System::SharedPtr\<System::IO::Stream\>\&) method


Creates a new image resource out of *stream* .

```cpp
System::SharedPtr<XpsModel::XpsImage> Aspose::Page::XPS::XpsDocument::CreateImage(const System::SharedPtr<System::IO::Stream> &stream)
```


| Parameter | Type | Description |
| --- | --- | --- |
| stream | const System::SharedPtr\<System::IO::Stream\>\& | The stream containing the image to take as a resource. |

### ReturnValue

New image resource.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XpsImage](../../../aspose.page.xps.xpsmodel/xpsimage/)
* Class [Stream](../../../system.io/stream/)
* Class [XpsDocument](../)
* Namespace [Aspose::Page::XPS](../../)
* Library [Aspose.Page for C++](../../../)
## XpsDocument::CreateImage(const System::String\&) method


Creates a new image resource out of image file located at the *imagePath* .

```cpp
System::SharedPtr<XpsModel::XpsImage> Aspose::Page::XPS::XpsDocument::CreateImage(const System::String &imagePath)
```


| Parameter | Type | Description |
| --- | --- | --- |
| imagePath | const System::String\& | The path to the image to take as a resource. |

### ReturnValue

New image resource.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XpsImage](../../../aspose.page.xps.xpsmodel/xpsimage/)
* Class [String](../../../system/string/)
* Class [XpsDocument](../)
* Namespace [Aspose::Page::XPS](../../)
* Library [Aspose.Page for C++](../../../)
