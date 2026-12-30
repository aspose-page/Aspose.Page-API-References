---
title: AsposeXPSInsertPage
second_title: Aspose.Page for Node.js via C++
description: Insert a blank page before an existing page.
type: docs
weight: 90
url: /nodejs-cpp/xps/xpsinsertpage/
---

## AsposeXPSInsertPage function

Insert a blank page before an existing page. The input is unchanged. The output name ends in `.edited.xps` or `.edited-N.xps` if the name is already in use. To append instead, use [AsposeXPSAddPage](../xpsaddpage/).

```js
page.AsposeXPSInsertPage(fileName, documentNumber, index, width, height)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | string | Path to the source XPS file. |
| documentNumber | integer | One-based document number in the package. |
| index | integer | One-based position of the existing page before which to insert. |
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
  const result = page.AsposeXPSInsertPage('./data/example.xps', 1, 1, 816, 1056);
  if (result.errorCode) throw new Error(result.errorText);
  console.log(result.fileNameResult);
}).catch(console.error);
```

### ES module example

```js
import AsposePage from 'asposepagenodejs';

const page = await AsposePage();
const result = page.AsposeXPSInsertPage('./data/example.xps', 1, 1, 816, 1056);
if (result.errorCode) throw new Error(result.errorText);
console.log(result.fileNameResult);
```
