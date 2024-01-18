## Function: documentParser

### Description
The `documentParser` function is an asynchronous function that takes in `DocumentParserArguments` as parameters and returns a `Promise` that resolves to `DocumentParserResult`. It is used to parse a document and extract the text content from it.

### Parameters

- `DocumentParserArguments`: An object that contains the `document` to be parsed and `parserOptions` which is an optional parameter that can contain `forceImage` and `density`.

### Returns
A `Promise` that resolves to `DocumentParserResult` which is an object that contains the `result` which is the extracted text from the parsed document.

### Example
```typescript
const context = { applicationId: '123' };
const args = { 
  document: 'http://example.com/document.pdf', 
  parserOptions: { forceImage: false, density: 300 } 
};

documentParser(context, args)
  .then(result => console.log(result))
  .catch(error => console.error(error));