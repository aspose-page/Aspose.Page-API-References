---
title: AsposeXPSRemovePage
second_title: Aspose.Page for Node.js via C++
description: Remove a page from a document.
type: docs
weight: 100
url: /nodejs-cpp/xps/xpsremovepage/
---

## AsposeXPSRemovePage function

Remove a page from a document. The page must not be the only page in the selected document. The input is unchanged. The output name ends in `.edited.xps` or `.edited-N.xps` if the name is already in use.

```js
page.AsposeXPSRemovePage(fileName, documentNumber, index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | string | Path to the source XPS file. |
| documentNumber | integer | One-based document number in the package. |
| index | integer | One-based position of the existing page to remove. |

### Return Value

The function returns an object. Check `errorCode` before reading the result.

| Field | Description |
| --- | --- |
| errorCode | 0 on success, 1 on failure. |
| errorText | Error message, or an empty string on success. |
| fileNameResult | Path of the edited XPS copy on disk. |

The examples append a blank page first so that the source may contain just one page.

### CommonJS example

```js
const AsposePage = require('asposepagenodejs');

AsposePage().then(page => {
  const copy = page.AsposeXPSAddPage('./data/example.xps', 1, 816, 1056);
  if (copy.errorCode) throw new Error(copy.errorText);
  const result = page.AsposeXPSRemovePage(copy.fileNameResult, 1, 1);
  if (result.errorCode) throw new Error(result.errorText);
  console.log(result.fileNameResult);
}).catch(console.error);
```

### ES module example

```js
import AsposePage from 'asposepagenodejs';

const page = await AsposePage();
const copy = page.AsposeXPSAddPage('./data/example.xps', 1, 816, 1056);
if (copy.errorCode) throw new Error(copy.errorText);
const result = page.AsposeXPSRemovePage(copy.fileNameResult, 1, 1);
if (result.errorCode) throw new Error(result.errorText);
console.log(result.fileNameResult);
```
