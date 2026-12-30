---
title: AsposeXPSGetDocumentCount
second_title: Aspose.Page for Node.js via C++
description: Count the documents in an XPS package.
type: docs
weight: 20
url: /nodejs-cpp/xps/xpsgetdocumentcount/
---

## AsposeXPSGetDocumentCount function

Count the documents in an XPS package.

```js
page.AsposeXPSGetDocumentCount(fileName)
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
| documentCount | Number of documents in the package. |

### CommonJS example

```js
const AsposePage = require('asposepagenodejs');

AsposePage().then(page => {
  const result = page.AsposeXPSGetDocumentCount('./data/example.xps');
  if (result.errorCode) throw new Error(result.errorText);
  console.log(result.documentCount);
}).catch(console.error);
```

### ES module example

```js
import AsposePage from 'asposepagenodejs';

const page = await AsposePage();
const result = page.AsposeXPSGetDocumentCount('./data/example.xps');
if (result.errorCode) throw new Error(result.errorText);
console.log(result.documentCount);
```
