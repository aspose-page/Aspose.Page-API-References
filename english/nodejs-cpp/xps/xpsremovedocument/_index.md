---
title: AsposeXPSRemoveDocument
second_title: Aspose.Page for Node.js via C++
description: Remove a document and all its pages.
type: docs
weight: 70
url: /nodejs-cpp/xps/xpsremovedocument/
---

## AsposeXPSRemoveDocument function

Remove a document and all its pages. The document must not be the only document in the package. The input is unchanged. The output name ends in `.edited.xps` or `.edited-N.xps` if the name is already in use.

```js
page.AsposeXPSRemoveDocument(fileName, index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | string | Path to the source XPS file. |
| index | integer | One-based position of the existing document to remove. |

### Return Value

The function returns an object. Check `errorCode` before reading the result.

| Field | Description |
| --- | --- |
| errorCode | 0 on success, 1 on failure. |
| errorText | Error message, or an empty string on success. |
| fileNameResult | Path of the edited XPS copy on disk. |

The examples append a blank document first so that the source may contain just one document.

### CommonJS example

```js
const AsposePage = require('asposepagenodejs');

AsposePage().then(page => {
  const copy = page.AsposeXPSAddDocument('./data/example.xps', 816, 1056);
  if (copy.errorCode) throw new Error(copy.errorText);
  const result = page.AsposeXPSRemoveDocument(copy.fileNameResult, 1);
  if (result.errorCode) throw new Error(result.errorText);
  console.log(result.fileNameResult);
}).catch(console.error);
```

### ES module example

```js
import AsposePage from 'asposepagenodejs';

const page = await AsposePage();
const copy = page.AsposeXPSAddDocument('./data/example.xps', 816, 1056);
if (copy.errorCode) throw new Error(copy.errorText);
const result = page.AsposeXPSRemoveDocument(copy.fileNameResult, 1);
if (result.errorCode) throw new Error(result.errorText);
console.log(result.fileNameResult);
```
