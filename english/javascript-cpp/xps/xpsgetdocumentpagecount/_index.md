---
title: AsposeXPSGetDocumentPageCount
second_title: Aspose.Page for JavaScript via C++
description: Count the pages in one document within an XPS package.
type: docs
weight: 30
url: /javascript-cpp/xps/xpsgetdocumentpagecount/
---

## AsposeXPSGetDocumentPageCount function

Count the pages in one document within an XPS package.

```js
AsposeXPSGetDocumentPageCount(fileBlob, fileName, documentNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileBlob | ArrayBuffer | Source XPS bytes, for example from await file.arrayBuffer(). |
| fileName | string | Name under which to store the input in the virtual file system. |
| documentNumber | integer | One-based document number in the package. |

### Return Value

The function returns an object. Check `errorCode` before reading the result.

| Field | Description |
| --- | --- |
| errorCode | 0 on success, 1 on failure. |
| errorText | Error message, or an empty string on success. |
| pageCount | Number of pages in the selected document. |

### Browser example

Call this function with a selected File after the Aspose.Page runtime is ready.

```js
async function run(file) {
  const bytes = await file.arrayBuffer();
  const result = AsposeXPSGetDocumentPageCount(bytes, file.name, 1);
  if (result.errorCode) throw new Error(result.errorText);
  console.log(result.pageCount);
}
```

### Web Worker example

Pass a selected File to `runInWorker`. The worker receives ownership of the input buffer.

```js
async function runInWorker(file) {
  const bytes = await file.arrayBuffer();
  const worker = new Worker('AsposePageforJS.js');
  worker.onmessage = ({ data }) => {
    if (data === 'ready') {
      worker.postMessage({
        operation: 'AsposeXPSGetDocumentPageCount',
        params: [bytes, file.name, 1]
      }, [bytes]);
      return;
    }
    worker.terminate();
    const { json: result, params } = data;
    if (result.errorCode) throw new Error(result.errorText);
    console.log(result.pageCount);
  };
}
```
