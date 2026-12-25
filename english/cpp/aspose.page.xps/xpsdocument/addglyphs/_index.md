---
title: Aspose::Page::XPS::XpsDocument::AddGlyphs method
linktitle: AddGlyphs
second_title: Aspose.Page for C++
description: 'Aspose::Page::XPS::XpsDocument::AddGlyphs method. Adds new glyphs to the active page in C++.'
type: docs
weight: 500
url: /cpp/aspose.page.xps/xpsdocument/addglyphs/
---
## XpsDocument::AddGlyphs(const System::SharedPtr\<XpsModel::XpsFont\>\&, float, float, float, const System::String\&) method


Adds new glyphs to the active page.

```cpp
System::SharedPtr<XpsModel::XpsGlyphs> Aspose::Page::XPS::XpsDocument::AddGlyphs(const System::SharedPtr<XpsModel::XpsFont> &font, float fontRenderingEmSize, float originX, float originY, const System::String &unicodeString)
```


| Parameter | Type | Description |
| --- | --- | --- |
| font | const System::SharedPtr\<XpsModel::XpsFont\>\& | [Font](../../../aspose.page.font/) resource. |
| fontRenderingEmSize | float | [Font](../../../aspose.page.font/) size. |
| originX | float | Glyphs origin X coordinate. |
| originY | float | Glyphs origin Y coordinate. |
| unicodeString | const System::String\& | String to be printed. |

### ReturnValue

Added glyphs.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XpsGlyphs](../../../aspose.page.xps.xpsmodel/xpsglyphs/)
* Class [XpsFont](../../../aspose.page.xps.xpsmodel/xpsfont/)
* Class [String](../../../system/string/)
* Class [XpsDocument](../)
* Namespace [Aspose::Page::XPS](../../)
* Library [Aspose.Page for C++](../../../)
## XpsDocument::AddGlyphs(const System::String\&, float, System::Drawing::FontStyle, float, float, const System::String\&) method


Adds new glyphs to the active page.

```cpp
System::SharedPtr<XpsModel::XpsGlyphs> Aspose::Page::XPS::XpsDocument::AddGlyphs(const System::String &fontFamily, float fontRenderingEmSize, System::Drawing::FontStyle fontStyle, float originX, float originY, const System::String &unicodeString)
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontFamily | const System::String\& | [Font](../../../aspose.page.font/) family. |
| fontRenderingEmSize | float | [Font](../../../aspose.page.font/) size. |
| fontStyle | System::Drawing::FontStyle | [Font](../../../aspose.page.font/) style. |
| originX | float | Glyphs origin X coordinate. |
| originY | float | Glyphs origin Y coordinate. |
| unicodeString | const System::String\& | String to be printed. |

### ReturnValue

Added glyphs.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XpsGlyphs](../../../aspose.page.xps.xpsmodel/xpsglyphs/)
* Class [String](../../../system/string/)
* Enum [FontStyle](../../../system.drawing/fontstyle/)
* Class [XpsDocument](../)
* Namespace [Aspose::Page::XPS](../../)
* Library [Aspose.Page for C++](../../../)
