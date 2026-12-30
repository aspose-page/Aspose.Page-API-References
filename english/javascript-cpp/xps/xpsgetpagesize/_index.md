---
title: AsposeXPSGetPageSize
second_title: Aspose.Page for JavaScript via C++
description: Read the width and height of a page.
type: docs
weight: 40
url: /javascript-cpp/xps/xpsgetpagesize/
---

## AsposeXPSGetPageSize function

Read the width and height of a page.

```js
AsposeXPSGetPageSize(fileBlob, fileName, documentNumber, pageNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileBlob | ArrayBuffer | Source XPS bytes, for example from await file.arrayBuffer(). |
| fileName | string | Name under which to store the input in the virtual file system. |
| documentNumber | integer | One-based document number in the package. |
| pageNumber | integer | One-based page number within the selected document. |

### Return Value

The function returns an object. Check `errorCode` before reading the result.

| Field | Description |
| --- | --- |
| errorCode | 0 on success, 1 on failure. |
| errorText | Error message, or an empty string on success. |
| width | Page width in units of 1/96 inch. |
| height | Page height in units of 1/96 inch. |

### Browser example

Call this function with a selected File after the Aspose.Page runtime is ready.

```js
async function run(file) {
  const bytes = await file.arrayBuffer();
  const result = AsposeXPSGetPageSize(bytes, file.name, 1, 1);
  if (result.errorCode) throw new Error(result.errorText);
  console.log(result.width, result.height);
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
        operation: 'AsposeXPSGetPageSize',
        params: [bytes, file.name, 1, 1]
      }, [bytes]);
      return;
    }
    worker.terminate();
    const { json: result, params } = data;
    if (result.errorCode) throw new Error(result.errorText);
    console.log(result.width, result.height);
  };
}
```
