---
title: AsposeXPSInsertPage
second_title: Aspose.Page for JavaScript via C++
description: Insert a blank page before an existing page.
type: docs
weight: 90
url: /javascript-cpp/xps/xpsinsertpage/
---

## AsposeXPSInsertPage function

Insert a blank page before an existing page. The input is unchanged. The output name ends in `.edited.xps` or `.edited-N.xps` if the name is already in use. To append instead, use [AsposeXPSAddPage](../xpsaddpage/).

```js
AsposeXPSInsertPage(fileBlob, fileName, documentNumber, index, width, height)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileBlob | ArrayBuffer | Source XPS bytes, for example from await file.arrayBuffer(). |
| fileName | string | Name under which to store the input in the virtual file system. |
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
| fileNameResult | Path of the edited XPS copy in the virtual file system. |

### Browser example

Call this function with a selected File after the Aspose.Page runtime is ready.

```js
async function run(file) {
  const bytes = await file.arrayBuffer();
  const result = AsposeXPSInsertPage(bytes, file.name, 1, 1, 816, 1056);
  if (result.errorCode) throw new Error(result.errorText);
  DownloadFile(result.fileNameResult, 'application/vnd.ms-xpsdocument');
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
        operation: 'AsposeXPSInsertPage',
        params: [bytes, file.name, 1, 1, 816, 1056]
      }, [bytes]);
      return;
    }
    worker.terminate();
    const { json: result, params } = data;
    if (result.errorCode) throw new Error(result.errorText);
    console.log(result.fileNameResult, params[0]); // Edited XPS bytes
  };
}
```
