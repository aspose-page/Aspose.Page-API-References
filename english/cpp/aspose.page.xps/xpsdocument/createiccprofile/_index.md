---
title: Aspose::Page::XPS::XpsDocument::CreateIccProfile method
linktitle: CreateIccProfile
second_title: Aspose.Page for C++
description: 'Aspose::Page::XPS::XpsDocument::CreateIccProfile method. Creates a new ICC profile resource out of stream  in C++.'
type: docs
weight: 1600
url: /cpp/aspose.page.xps/xpsdocument/createiccprofile/
---
## XpsDocument::CreateIccProfile(const System::SharedPtr\<System::IO::Stream\>\&) method


Creates a new ICC profile resource out of *stream* .

```cpp
System::SharedPtr<XpsModel::XpsIccProfile> Aspose::Page::XPS::XpsDocument::CreateIccProfile(const System::SharedPtr<System::IO::Stream> &stream)
```


| Parameter | Type | Description |
| --- | --- | --- |
| stream | const System::SharedPtr\<System::IO::Stream\>\& | The stream containing the ICC profile to take as a resource. |

### ReturnValue

New ICC profile resource.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XpsIccProfile](../../../aspose.page.xps.xpsmodel/xpsiccprofile/)
* Class [Stream](../../../system.io/stream/)
* Class [XpsDocument](../)
* Namespace [Aspose::Page::XPS](../../)
* Library [Aspose.Page for C++](../../../)
## XpsDocument::CreateIccProfile(const System::String\&) method


Creates a new ICC profile resource out of ICC profile file located at the *iccProfilePath* .

```cpp
System::SharedPtr<XpsModel::XpsIccProfile> Aspose::Page::XPS::XpsDocument::CreateIccProfile(const System::String &iccProfilePath)
```


| Parameter | Type | Description |
| --- | --- | --- |
| iccProfilePath | const System::String\& | The path to the ICC profile to take as a resource. |

### ReturnValue

New ICC profile resource.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XpsIccProfile](../../../aspose.page.xps.xpsmodel/xpsiccprofile/)
* Class [String](../../../system/string/)
* Class [XpsDocument](../)
* Namespace [Aspose::Page::XPS](../../)
* Library [Aspose.Page for C++](../../../)
