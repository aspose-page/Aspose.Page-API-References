---
title: AsposeXPSGetDocumentPageCount
second_title: Aspose.Page for Node.js via C++
description: Count the pages in one document within an XPS package.
type: docs
weight: 30
url: /nodejs-cpp/xps/xpsgetdocumentpagecount/
---

## AsposeXPSGetDocumentPageCount function

Count the pages in one document within an XPS package.

```js
page.AsposeXPSGetDocumentPageCount(fileName, documentNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | string | Path to the source XPS file. |
| documentNumber | integer | One-based document number in the package. |

### Return Value

The function returns an object. Check `errorCode` before reading the result.

| Field | Description |
| --- | --- |
| errorCode | 0 on success, 1 on failure. |
| errorText | Error message, or an empty string on success. |
| pageCount | Number of pages in the selected document. |

### CommonJS example

```js
const AsposePage = require('asposepagenodejs');

AsposePage().then(page => {
  const result = page.AsposeXPSGetDocumentPageCount('./data/example.xps', 1);
  if (result.errorCode) throw new Error(result.errorText);
  console.log(result.pageCount);
}).catch(console.error);
```

### ES module example

```js
import AsposePage from 'asposepagenodejs';

const page = await AsposePage();
const result = page.AsposeXPSGetDocumentPageCount('./data/example.xps', 1);
if (result.errorCode) throw new Error(result.errorText);
console.log(result.pageCount);
```
