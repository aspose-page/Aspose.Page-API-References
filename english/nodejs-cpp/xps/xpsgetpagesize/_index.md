---
title: AsposeXPSGetPageSize
second_title: Aspose.Page for Node.js via C++
description: Read the width and height of a page.
type: docs
weight: 40
url: /nodejs-cpp/xps/xpsgetpagesize/
---

## AsposeXPSGetPageSize function

Read the width and height of a page.

```js
page.AsposeXPSGetPageSize(fileName, documentNumber, pageNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | string | Path to the source XPS file. |
| documentNumber | integer | One-based document number in the package. |
| pageNumber | integer | One-based page number within the selected document. |

### Return Value

The function returns an object. Check `errorCode` before reading the result.

| Field | Description |
| --- | --- |
| errorCode | 0 on success, 1 on failure. |
| errorText | Error message, or an empty string on success. |
| width | Page width in units of 1/96 inch. |
| height | Page height in units of 1/96 inch. |

### CommonJS example

```js
const AsposePage = require('asposepagenodejs');

AsposePage().then(page => {
  const result = page.AsposeXPSGetPageSize('./data/example.xps', 1, 1);
  if (result.errorCode) throw new Error(result.errorText);
  console.log(result.width, result.height);
}).catch(console.error);
```

### ES module example

```js
import AsposePage from 'asposepagenodejs';

const page = await AsposePage();
const result = page.AsposeXPSGetPageSize('./data/example.xps', 1, 1);
if (result.errorCode) throw new Error(result.errorText);
console.log(result.width, result.height);
```
