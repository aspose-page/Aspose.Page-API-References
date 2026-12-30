---
title: "XPS functions"
second_title: Aspose.Page for Node.js via C++
description: Inspect and edit documents and pages in XPS packages.
weight: 42
type: docs
url: /nodejs-cpp/xps/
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

## Loading the Node.js module

```js
import AsposePage from 'asposepagenodejs';
const page = await AsposePage();
```

CommonJS applications can load the same factory with `require('asposepagenodejs')`. To apply several edits in order, check `errorCode` after each call and pass the returned `fileNameResult` to the next function.
