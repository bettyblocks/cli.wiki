## generateDocx

With the generateDocx helper you can generate docx files. This helper uses the [docxtemplater package](https://www.npmjs.com/package/docxtemplater).

The generateDocx helper expects the following arguments: a URL for the template file, an object containing the data you want to use, and the docx options used by the docxtemplater. It returns a promise that, once resolved, results in an ArrayBuffer. You can use the storeFile helper to store this ArrayBuffer as a file in the asset store.