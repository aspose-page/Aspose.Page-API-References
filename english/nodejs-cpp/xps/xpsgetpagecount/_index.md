---
title: AsposeXPSGetPageCount
second_title: Aspose.Page for Node.js via C++
description: Count all pages across all documents in an XPS package.
type: docs
weight: 10
url: /nodejs-cpp/xps/xpsgetpagecount/
---

## AsposeXPSGetPageCount function

Count all pages across all documents in an XPS package.

```js
page.AsposeXPSGetPageCount(fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | string | Path to the source XPS file. |

### Return Value

The function returns an object. Check `errorCode` before reading the result.

| Field | Description |
| --- | --- |
| errorCode | 0 on success, 1 on failure. |
| errorText | Error message, or an empty string on success. |
| pageCount | Number of pages in the entire package. |

### CommonJS example

```js
const AsposePage = require('asposepagenodejs');

AsposePage().then(page => {
  const result = page.AsposeXPSGetPageCount('./data/example.xps');
  if (result.errorCode) throw new Error(result.errorText);
  console.log(result.pageCount);
}).catch(console.error);
```

### ES module example

```js
import AsposePage from 'asposepagenodejs';

const page = await AsposePage();
const result = page.AsposeXPSGetPageCount('./data/example.xps');
if (result.errorCode) throw new Error(result.errorText);
console.log(result.pageCount);
```
