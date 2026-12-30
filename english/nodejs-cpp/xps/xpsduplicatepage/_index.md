---
title: AsposeXPSDuplicatePage
second_title: Aspose.Page for Node.js via C++
description: Append a copy of a page to the same document.
type: docs
weight: 110
url: /nodejs-cpp/xps/xpsduplicatepage/
---

## AsposeXPSDuplicatePage function

Append a copy of a page to the same document. The input is unchanged. The output name ends in `.edited.xps` or `.edited-N.xps` if the name is already in use.

```js
page.AsposeXPSDuplicatePage(fileName, documentNumber, pageNumber)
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
| fileNameResult | Path of the edited XPS copy on disk. |

### CommonJS example

```js
const AsposePage = require('asposepagenodejs');

AsposePage().then(page => {
  const result = page.AsposeXPSDuplicatePage('./data/example.xps', 1, 1);
  if (result.errorCode) throw new Error(result.errorText);
  console.log(result.fileNameResult);
}).catch(console.error);
```

### ES module example

```js
import AsposePage from 'asposepagenodejs';

const page = await AsposePage();
const result = page.AsposeXPSDuplicatePage('./data/example.xps', 1, 1);
if (result.errorCode) throw new Error(result.errorText);
console.log(result.fileNameResult);
```
