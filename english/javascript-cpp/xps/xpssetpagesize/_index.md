---
title: AsposeXPSSetPageSize
second_title: Aspose.Page for JavaScript via C++
description: Change the page dimensions without scaling the content.
type: docs
weight: 120
url: /javascript-cpp/xps/xpssetpagesize/
---

## AsposeXPSSetPageSize function

Change the page dimensions without scaling the content. The input is unchanged. The output name ends in `.edited.xps` or `.edited-N.xps` if the name is already in use. Content outside the new page bounds may be clipped.

```js
AsposeXPSSetPageSize(fileBlob, fileName, documentNumber, pageNumber, width, height)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileBlob | ArrayBuffer | Source XPS bytes, for example from await file.arrayBuffer(). |
| fileName | string | Name under which to store the input in the virtual file system. |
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
| fileNameResult | Path of the edited XPS copy in the virtual file system. |

### Browser example

Call this function with a selected File after the Aspose.Page runtime is ready.

```js
async function run(file) {
  const bytes = await file.arrayBuffer();
  const result = AsposeXPSSetPageSize(bytes, file.name, 1, 1, 816, 1056);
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
        operation: 'AsposeXPSSetPageSize',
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
