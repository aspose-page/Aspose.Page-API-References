---
title: AsposeXPSGetDocumentCount
second_title: Aspose.Page for JavaScript via C++
description: Count the documents in an XPS package.
type: docs
weight: 20
url: /javascript-cpp/xps/xpsgetdocumentcount/
---

## AsposeXPSGetDocumentCount function

Count the documents in an XPS package.

```js
AsposeXPSGetDocumentCount(fileBlob, fileName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileBlob | ArrayBuffer | Source XPS bytes, for example from await file.arrayBuffer(). |
| fileName | string | Name under which to store the input in the virtual file system. |

### Return Value

The function returns an object. Check `errorCode` before reading the result.

| Field | Description |
| --- | --- |
| errorCode | 0 on success, 1 on failure. |
| errorText | Error message, or an empty string on success. |
| documentCount | Number of documents in the package. |

### Browser example

Call this function with a selected File after the Aspose.Page runtime is ready.

```js
async function run(file) {
  const bytes = await file.arrayBuffer();
  const result = AsposeXPSGetDocumentCount(bytes, file.name);
  if (result.errorCode) throw new Error(result.errorText);
  console.log(result.documentCount);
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
        operation: 'AsposeXPSGetDocumentCount',
        params: [bytes, file.name]
      }, [bytes]);
      return;
    }
    worker.terminate();
    const { json: result, params } = data;
    if (result.errorCode) throw new Error(result.errorText);
    console.log(result.documentCount);
  };
}
```
