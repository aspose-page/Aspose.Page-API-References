---
title: AsposeXPSRemovePage
second_title: Aspose.Page for JavaScript via C++
description: Remove a page from a document.
type: docs
weight: 100
url: /javascript-cpp/xps/xpsremovepage/
---

## AsposeXPSRemovePage function

Remove a page from a document. The page must not be the only page in the selected document. The input is unchanged. The output name ends in `.edited.xps` or `.edited-N.xps` if the name is already in use.

```js
AsposeXPSRemovePage(fileBlob, fileName, documentNumber, index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileBlob | ArrayBuffer | Source XPS bytes, for example from await file.arrayBuffer(). |
| fileName | string | Name under which to store the input in the virtual file system. |
| documentNumber | integer | One-based document number in the package. |
| index | integer | One-based position of the existing page to remove. |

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
  const result = AsposeXPSRemovePage(bytes, file.name, 1, 1);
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
        operation: 'AsposeXPSRemovePage',
        params: [bytes, file.name, 1, 1]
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
