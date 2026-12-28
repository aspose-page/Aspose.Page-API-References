---
title: Aspose::Page::CustomIccProfile class
linktitle: CustomIccProfile
second_title: Aspose.Page for C++
description: 'Aspose::Page::CustomIccProfile class. Specifies parameters for custom ICC profile in C++.'
type: docs
weight: 400
url: /cpp/aspose.page/customiccprofile/
---
## CustomIccProfile class


Specifies parameters for custom ICC profile.

```cpp
class CustomIccProfile : public System::Object
```

## Methods

| Method | Description |
| --- | --- |
| static [Adobe_Coated_FOGRA39_ICC_Profile](./adobe_coated_fogra39_icc_profile/)() | Embedded resource with the European CMYK profile(Coated FOGRA39). |
| static [Adobe_Japan_Color_2001_Coated_ICC_Profile](./adobe_japan_color_2001_coated_icc_profile/)() | Embedded resource with the default CMYK profile (Japan Color 2001 Coated). |
| static [Adobe_US_Web_Coated_SWOP_v2_ICC_Profile](./adobe_us_web_coated_swop_v2_icc_profile/)() | Embedded resource with the US CMYK profile (U.S. Web Coated (SWOP) v2). |
| [CustomIccProfile](./customiccprofile/)(const System::String\&) | Initializes a new instance of the [CustomIccProfile](./) class with Relative Colorimetric rendering intent and using Black Point Correction. |
| [CustomIccProfile](./customiccprofile/)(const System::String\&, Aspose::Page::RenderingIntent) | Initializes a new instance of the [CustomIccProfile](./) class with using Black Point Correction. |
| [CustomIccProfile](./customiccprofile/)(const System::String\&, Aspose::Page::RenderingIntent, bool) | Initializes a new instance of the [CustomIccProfile](./) class with using Black Point Correction. |
| [get_IccProfile](./get_iccprofile/)() const | Specifies either the name of the predefined ICC profile ([CustomIccProfile::Adobe_Japan_Color_2001_Coated_ICC_Profile](./adobe_japan_color_2001_coated_icc_profile/), [CustomIccProfile::Adobe_Coated_FOGRA39_ICC_Profile](./adobe_coated_fogra39_icc_profile/), [CustomIccProfile::Adobe_US_Web_Coated_SWOP_v2_ICC_Profile](./adobe_us_web_coated_swop_v2_icc_profile/)) or file path to the custom ICC profile. |
| [get_RenderingIntent](./get_renderingintent/)() const | Specifies the rendering intent for this profile. |
| [get_UseBpc](./get_usebpc/)() const | Specifies whether to use Black Point Correction for this profile. |
## See Also

* Class [Object](../../system/object/)
* Namespace [Aspose::Page](../)
* Library [Aspose.Page for C++](../../)
