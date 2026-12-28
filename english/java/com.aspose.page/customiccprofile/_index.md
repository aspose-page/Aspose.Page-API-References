---
title: CustomIccProfile
second_title: Aspose.Page for Java API Reference
description: Specifies parameters for custom ICC profile.
type: docs
weight: 11
url: /java/com.aspose.page/customiccprofile/
---
**Inheritance:**
java.lang.Object
```
public class CustomIccProfile
```

Specifies parameters for custom ICC profile.
## Constructors

| Constructor | Description |
| --- | --- |
| [CustomIccProfile(String iccProfile)](#CustomIccProfile-java.lang.String-) | Initializes a new instance of the [CustomIccProfile](../../com.aspose.page/customiccprofile) class with Relative Colorimetric rendering intent and using Black Point Correction. |
| [CustomIccProfile(String iccProfile, RenderingIntent renderingIntent)](#CustomIccProfile-java.lang.String-com.aspose.page.RenderingIntent-) | Initializes a new instance of the [CustomIccProfile](../../com.aspose.page/customiccprofile) class with using Black Point Correction. |
| [CustomIccProfile(String iccProfileFilePath, RenderingIntent renderingIntent, boolean useBpc)](#CustomIccProfile-java.lang.String-com.aspose.page.RenderingIntent-boolean-) | Initializes a new instance of the [CustomIccProfile](../../com.aspose.page/customiccprofile) class with using Black Point Correction. |
## Fields

| Field | Description |
| --- | --- |
| [Adobe_Coated_FOGRA39_ICC_Profile](#Adobe-Coated-FOGRA39-ICC-Profile) | Embedded resource with the European CMYK profile(Coated FOGRA39). |
| [Adobe_Japan_Color_2001_Coated_ICC_Profile](#Adobe-Japan-Color-2001-Coated-ICC-Profile) | Embedded resource with the default CMYK profile (Japan Color 2001 Coated). |
| [Adobe_US_Web_Coated_SWOP_v2_ICC_Profile](#Adobe-US-Web-Coated-SWOP-v2-ICC-Profile) | Embedded resource with the US CMYK profile (U.S. |
## Methods

| Method | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getIccProfile()](#getIccProfile--) | Specifies either the name of the predefined ICC profile (\#Adobe\_Japan\_Color\_2001\_Coated\_ICC\_Profile.Adobe\_Japan\_Color\_2001\_Coated\_ICC\_Profile, \#Adobe\_Coated\_FOGRA39\_ICC\_Profile.Adobe\_Coated\_FOGRA39\_ICC\_Profile, \#Adobe\_US\_Web\_Coated\_SWOP\_v2\_ICC\_Profile.Adobe\_US\_Web\_Coated\_SWOP\_v2\_ICC\_Profile) or file path to the custom ICC profile. |
| [getRenderingIntent()](#getRenderingIntent--) | Specifies the rendering intent for this profile. |
| [getUseBpc()](#getUseBpc--) | Specifies whether to use Black Point Correction for this profile. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### CustomIccProfile(String iccProfile) {#CustomIccProfile-java.lang.String-}
```
public CustomIccProfile(String iccProfile)
```


Initializes a new instance of the [CustomIccProfile](../../com.aspose.page/customiccprofile) class with Relative Colorimetric rendering intent and using Black Point Correction.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| iccProfile | java.lang.String | Specifies either the name of the predefined ICC profile (\#Adobe\_Japan\_Color\_2001\_Coated\_ICC\_Profile.Adobe\_Japan\_Color\_2001\_Coated\_ICC\_Profile, \#Adobe\_Coated\_FOGRA39\_ICC\_Profile.Adobe\_Coated\_FOGRA39\_ICC\_Profile, \#Adobe\_US\_Web\_Coated\_SWOP\_v2\_ICC\_Profile.Adobe\_US\_Web\_Coated\_SWOP\_v2\_ICC\_Profile) or file path to the custom ICC profile. |

### CustomIccProfile(String iccProfile, RenderingIntent renderingIntent) {#CustomIccProfile-java.lang.String-com.aspose.page.RenderingIntent-}
```
public CustomIccProfile(String iccProfile, RenderingIntent renderingIntent)
```


Initializes a new instance of the [CustomIccProfile](../../com.aspose.page/customiccprofile) class with using Black Point Correction.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| iccProfile | java.lang.String | Specifies either the name of the predefined ICC profile (\#Adobe\_Japan\_Color\_2001\_Coated\_ICC\_Profile.Adobe\_Japan\_Color\_2001\_Coated\_ICC\_Profile, \#Adobe\_Coated\_FOGRA39\_ICC\_Profile.Adobe\_Coated\_FOGRA39\_ICC\_Profile, \#Adobe\_US\_Web\_Coated\_SWOP\_v2\_ICC\_Profile.Adobe\_US\_Web\_Coated\_SWOP\_v2\_ICC\_Profile) or file path to the custom ICC profile. |
| renderingIntent | [RenderingIntent](../../com.aspose.page/renderingintent) | Specifies the rendering intent for this profile. |

### CustomIccProfile(String iccProfileFilePath, RenderingIntent renderingIntent, boolean useBpc) {#CustomIccProfile-java.lang.String-com.aspose.page.RenderingIntent-boolean-}
```
public CustomIccProfile(String iccProfileFilePath, RenderingIntent renderingIntent, boolean useBpc)
```


Initializes a new instance of the [CustomIccProfile](../../com.aspose.page/customiccprofile) class with using Black Point Correction.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| iccProfileFilePath | java.lang.String | Specifies either the name of the predefined ICC profile (\#Adobe\_Japan\_Color\_2001\_Coated\_ICC\_Profile.Adobe\_Japan\_Color\_2001\_Coated\_ICC\_Profile, \#Adobe\_Coated\_FOGRA39\_ICC\_Profile.Adobe\_Coated\_FOGRA39\_ICC\_Profile, \#Adobe\_US\_Web\_Coated\_SWOP\_v2\_ICC\_Profile.Adobe\_US\_Web\_Coated\_SWOP\_v2\_ICC\_Profile) or file path to the custom ICC profile. |
| renderingIntent | [RenderingIntent](../../com.aspose.page/renderingintent) | Specifies the rendering intent for this profile. |
| useBpc | boolean | Specifies whether to use Black Point Correction for this profile. |

### Adobe_Coated_FOGRA39_ICC_Profile {#Adobe-Coated-FOGRA39-ICC-Profile}
```
public static final String Adobe_Coated_FOGRA39_ICC_Profile
```


Embedded resource with the European CMYK profile(Coated FOGRA39).

### Adobe_Japan_Color_2001_Coated_ICC_Profile {#Adobe-Japan-Color-2001-Coated-ICC-Profile}
```
public static final String Adobe_Japan_Color_2001_Coated_ICC_Profile
```


Embedded resource with the default CMYK profile (Japan Color 2001 Coated).

### Adobe_US_Web_Coated_SWOP_v2_ICC_Profile {#Adobe-US-Web-Coated-SWOP-v2-ICC-Profile}
```
public static final String Adobe_US_Web_Coated_SWOP_v2_ICC_Profile
```


Embedded resource with the US CMYK profile (U.S. Web Coated (SWOP) v2).

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getIccProfile() {#getIccProfile--}
```
public String getIccProfile()
```


Specifies either the name of the predefined ICC profile (\#Adobe\_Japan\_Color\_2001\_Coated\_ICC\_Profile.Adobe\_Japan\_Color\_2001\_Coated\_ICC\_Profile, \#Adobe\_Coated\_FOGRA39\_ICC\_Profile.Adobe\_Coated\_FOGRA39\_ICC\_Profile, \#Adobe\_US\_Web\_Coated\_SWOP\_v2\_ICC\_Profile.Adobe\_US\_Web\_Coated\_SWOP\_v2\_ICC\_Profile) or file path to the custom ICC profile.

**Returns:**
java.lang.String
### getRenderingIntent() {#getRenderingIntent--}
```
public RenderingIntent getRenderingIntent()
```


Specifies the rendering intent for this profile.

**Returns:**
[RenderingIntent](../../com.aspose.page/renderingintent)
### getUseBpc() {#getUseBpc--}
```
public boolean getUseBpc()
```


Specifies whether to use Black Point Correction for this profile.

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

