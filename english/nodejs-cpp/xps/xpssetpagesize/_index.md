---
title: AsposeXPSSetPageSize
second_title: Aspose.Page for Node.js via C++
description: Change the page dimensions without scaling the content.
type: docs
weight: 120
url: /nodejs-cpp/xps/xpssetpagesize/
---

## AsposeXPSSetPageSize function

Change the page dimensions without scaling the content. The input is unchanged. The output name ends in `.edited.xps` or `.edited-N.xps` if the name is already in use. Content outside the new page bounds may be clipped.

```js
page.AsposeXPSSetPageSize(fileName, documentNumber, pageNumber, width, height)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | string | Path to the source XPS file. |
| documentNumber | integer | One-based document number in the package. |
| pageNumber | integer | One-based page number within the selected document. |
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
  const result = page.AsposeXPSSetPageSize('./data/example.xps', 1, 1, 816, 1056);
  if (result.errorCode) throw new Error(result.errorText);
  console.log(result.fileNameResult);
}).catch(console.error);
```

### ES module example

```js
import AsposePage from 'asposepagenodejs';

const page = await AsposePage();
const result = page.AsposeXPSSetPageSize('./data/example.xps', 1, 1, 816, 1056);
if (result.errorCode) throw new Error(result.errorText);
console.log(result.fileNameResult);
```
