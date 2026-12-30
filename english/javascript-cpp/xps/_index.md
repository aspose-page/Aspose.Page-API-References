---
title: "XPS functions"
second_title: Aspose.Page for JavaScript via C++
description: Inspect and edit documents and pages in XPS packages.
weight: 42
type: docs
url: /javascript-cpp/xps/
---

## XPS functions

An XPS package can contain several documents. Document and page numbers start at 1. Page sizes use units of 1/96 inch. Editing functions save a separate copy.

| Function | Description |
| --- | --- |
| [AsposeXPSGetPageCount](./xpsgetpagecount/) | Count all pages across all documents in an XPS package. |
| [AsposeXPSGetDocumentCount](./xpsgetdocumentcount/) | Count the documents in an XPS package. |
| [AsposeXPSGetDocumentPageCount](./xpsgetdocumentpagecount/) | Count the pages in one document within an XPS package. |
| [AsposeXPSGetPageSize](./xpsgetpagesize/) | Read the width and height of a page. |
| [AsposeXPSAddDocument](./xpsadddocument/) | Append a document with one blank page. |
| [AsposeXPSInsertDocument](./xpsinsertdocument/) | Insert a document with one blank page before an existing document. |
| [AsposeXPSRemoveDocument](./xpsremovedocument/) | Remove a document and all its pages. |
| [AsposeXPSAddPage](./xpsaddpage/) | Append a blank page to a document. |
| [AsposeXPSInsertPage](./xpsinsertpage/) | Insert a blank page before an existing page. |
| [AsposeXPSRemovePage](./xpsremovepage/) | Remove a page from a document. |
| [AsposeXPSDuplicatePage](./xpsduplicatepage/) | Append a copy of a page to the same document. |
| [AsposeXPSSetPageSize](./xpssetpagesize/) | Change the page dimensions without scaling the content. |

## Loading the browser library

For builds compiled with `-pthread`, serve the page over HTTPS or localhost. Keep `AsposePageforJS.worker.js` alongside `AsposePageforJS.js` and `AsposePageforJS.wasm`. Set these response headers to enable cross-origin isolation and shared WebAssembly memory.

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Check that `window.crossOriginIsolated` is `true` before loading the library. The pthread worker is managed by Emscripten. Use the main JavaScript file for the application worker shown below.

```html
<script src="AsposePageforJS.js"></script>
```

Wait for the runtime to initialize before calling a function. To process files in a Web Worker, create the worker and wait for its `ready` message instead.

```js
const worker = new Worker('AsposePageforJS.js');
```

For browser calls, use `DownloadFile(result.fileNameResult, 'application/vnd.ms-xpsdocument')` to download an edited file. In a worker response, `data.params[0]` contains the edited bytes.
