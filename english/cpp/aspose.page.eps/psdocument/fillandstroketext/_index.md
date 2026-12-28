---
title: Aspose::Page::EPS::PsDocument::FillAndStrokeText method
linktitle: FillAndStrokeText
second_title: Aspose.Page for C++
description: 'Aspose::Page::EPS::PsDocument::FillAndStrokeText method. Adds a text string by filling interrior of glyphs and drawing glyphs contours in C++.'
type: docs
weight: 2500
url: /cpp/aspose.page.eps/psdocument/fillandstroketext/
---
## PsDocument::FillAndStrokeText(const System::String\&, const System::ArrayPtr\<float\>\&, const System::SharedPtr\<Aspose::Page::Font::DrFont\>\&, float, float, const System::SharedPtr\<System::Drawing::Brush\>\&, const System::SharedPtr\<System::Drawing::Pen\>\&) method


Adds a text string by filling interrior of glyphs and drawing glyphs contours.

```cpp
void Aspose::Page::EPS::PsDocument::FillAndStrokeText(const System::String &text, const System::ArrayPtr<float> &advances, const System::SharedPtr<Aspose::Page::Font::DrFont> &drFont, float x, float y, const System::SharedPtr<System::Drawing::Brush> &fillPaint, const System::SharedPtr<System::Drawing::Pen> &stroke)
```


| Parameter | Type | Description |
| --- | --- | --- |
| text | const System::String\& | The text to add. |
| advances | const System::ArrayPtr\<float\>\& | An array of glyphs width. It's length must comply with the number of glyphs in the string. |
| drFont | const System::SharedPtr\<Aspose::Page::Font::DrFont\>\& | [DrFont](../) that will be used to draw text. It can be used with custom font that is located in custom folder. |
| x | float | X coordinate for text origin. |
| y | float | Y coordinate for text origin. |
| fillPaint | const System::SharedPtr\<System::Drawing::Brush\>\& | The fill used for painting glyphs interior. |
| stroke | const System::SharedPtr\<System::Drawing::Pen\>\& | The stroke used for drawing glyphs contours. |

## See Also

* Class [String](../../../system/string/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DrFont](../../../aspose.page.font/drfont/)
* Class [Brush](../../../system.drawing/brush/)
* Class [Pen](../../../system.drawing/pen/)
* Class [PsDocument](../)
* Namespace [Aspose::Page::EPS](../../)
* Library [Aspose.Page for C++](../../../)
## PsDocument::FillAndStrokeText(const System::String\&, const System::ArrayPtr\<float\>\&, const System::SharedPtr\<System::Drawing::Font\>\&, float, float, const System::SharedPtr\<System::Drawing::Brush\>\&, const System::SharedPtr\<System::Drawing::Pen\>\&) method


Adds a text string by filling interrior of glyphs and drawing glyphs contours.

```cpp
void Aspose::Page::EPS::PsDocument::FillAndStrokeText(const System::String &text, const System::ArrayPtr<float> &advances, const System::SharedPtr<System::Drawing::Font> &font, float x, float y, const System::SharedPtr<System::Drawing::Brush> &fillPaint, const System::SharedPtr<System::Drawing::Pen> &stroke)
```


| Parameter | Type | Description |
| --- | --- | --- |
| text | const System::String\& | The text to add. |
| advances | const System::ArrayPtr\<float\>\& | An array of glyphs width. It's length must comply with the number of glyphs in the string. |
| font | const System::SharedPtr\<System::Drawing::Font\>\& | [System](../../../system/) font that will be used to draw text. |
| x | float | X coordinate for text origin. |
| y | float | Y coordinate for text origin. |
| fillPaint | const System::SharedPtr\<System::Drawing::Brush\>\& | The fill used for painting glyphs interior. |
| stroke | const System::SharedPtr\<System::Drawing::Pen\>\& | The stroke used for drawing glyphs contours. |

## See Also

* Class [String](../../../system/string/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Font](../../../system.drawing/font/)
* Class [Brush](../../../system.drawing/brush/)
* Class [Pen](../../../system.drawing/pen/)
* Class [PsDocument](../)
* Namespace [Aspose::Page::EPS](../../)
* Library [Aspose.Page for C++](../../../)
## PsDocument::FillAndStrokeText(const System::String\&, const System::SharedPtr\<Aspose::Page::Font::DrFont\>\&, float, float, const System::SharedPtr\<System::Drawing::Brush\>\&, const System::SharedPtr\<System::Drawing::Pen\>\&) method


Adds a text string by filling interrior of glyphs and drawing glyphs contours.

```cpp
void Aspose::Page::EPS::PsDocument::FillAndStrokeText(const System::String &text, const System::SharedPtr<Aspose::Page::Font::DrFont> &drFont, float x, float y, const System::SharedPtr<System::Drawing::Brush> &fillPaint, const System::SharedPtr<System::Drawing::Pen> &stroke)
```


| Parameter | Type | Description |
| --- | --- | --- |
| text | const System::String\& | The text to add. |
| drFont | const System::SharedPtr\<Aspose::Page::Font::DrFont\>\& | [DrFont](../) that will be used to draw text. It can be used with custom font that is located in custom folder. |
| x | float | X coordinate for text origin. |
| y | float | Y coordinate for text origin. |
| fillPaint | const System::SharedPtr\<System::Drawing::Brush\>\& | The fill used for painting glyphs interior. |
| stroke | const System::SharedPtr\<System::Drawing::Pen\>\& | The stroke used for drawing glyphs contours. |

## See Also

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DrFont](../../../aspose.page.font/drfont/)
* Class [Brush](../../../system.drawing/brush/)
* Class [Pen](../../../system.drawing/pen/)
* Class [PsDocument](../)
* Namespace [Aspose::Page::EPS](../../)
* Library [Aspose.Page for C++](../../../)
## PsDocument::FillAndStrokeText(const System::String\&, const System::SharedPtr\<System::Drawing::Font\>\&, float, float, const System::SharedPtr\<System::Drawing::Brush\>\&, const System::SharedPtr\<System::Drawing::Pen\>\&) method


Adds a text string by filling interrior of glyphs and drawing glyphs contours.

```cpp
void Aspose::Page::EPS::PsDocument::FillAndStrokeText(const System::String &text, const System::SharedPtr<System::Drawing::Font> &font, float x, float y, const System::SharedPtr<System::Drawing::Brush> &fillPaint, const System::SharedPtr<System::Drawing::Pen> &stroke)
```


| Parameter | Type | Description |
| --- | --- | --- |
| text | const System::String\& | The text to add. |
| font | const System::SharedPtr\<System::Drawing::Font\>\& | [System](../../../system/) font that will be used to draw text. |
| x | float | X coordinate for text origin. |
| y | float | Y coordinate for text origin. |
| fillPaint | const System::SharedPtr\<System::Drawing::Brush\>\& | The fill used for painting glyphs interior. |
| stroke | const System::SharedPtr\<System::Drawing::Pen\>\& | The stroke used for drawing glyphs contours. |

## See Also

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Font](../../../system.drawing/font/)
* Class [Brush](../../../system.drawing/brush/)
* Class [Pen](../../../system.drawing/pen/)
* Class [PsDocument](../)
* Namespace [Aspose::Page::EPS](../../)
* Library [Aspose.Page for C++](../../../)
