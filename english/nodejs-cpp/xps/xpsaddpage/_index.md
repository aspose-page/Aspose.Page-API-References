---
title: AsposeXPSAddPage
second_title: Aspose.Page for Node.js via C++
description: Append a blank page to a document.
type: docs
weight: 80
url: /nodejs-cpp/xps/xpsaddpage/
---

## AsposeXPSAddPage function

Append a blank page to a document. The input is unchanged. The output name ends in `.edited.xps` or `.edited-N.xps` if the name is already in use.

```js
page.AsposeXPSAddPage(fileName, documentNumber, width, height)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | string | Path to the source XPS file. |
| documentNumber | integer | One-based document number in the package. |
| width | number | Positive page width in units of 1/96 inch. |
| height | number | Positive page height in units of 1/96 inch. |

### Return Value

The function returns an object. Check `errorCode` before reading the result.

| Field | Description |
| --- | --- |
| errorCode | 0 on success, 1 on failure. |
| errorText | Error message, or an empty string on success. |
| fileNameResult | Path of the edited XPS copy on disk. |

### CommonJS example

```js
const AsposePage = require('asposepagenodejs');

AsposePage().then(page => {
  const result = page.AsposeXPSAddPage('./data/example.xps', 1, 816, 1056);
  if (result.errorCode) throw new Error(result.errorText);
  console.log(result.fileNameResult);
}).catch(console.error);
```

### ES module example

```js
import AsposePage from 'asposepagenodejs';

const page = await AsposePage();
const result = page.AsposeXPSAddPage('./data/example.xps', 1, 816, 1056);
if (result.errorCode) throw new Error(result.errorText);
console.log(result.fileNameResult);
```
