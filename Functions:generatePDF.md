## Generate PDF

With the **generatePDF** helper you can generate pdf files. This helper uses [Prince](https://www.princexml.com/doc/12/doc-prince/) version 12.5

The **generatePDF** helper expects the following arguments: the HTML content, the model name, the property name you want to upload a file for (this should be a file property) and a filename. It returns a promise which, once resolved, results in the file reference as a string. This file reference can be used to assign it to a new / existing record.

```ts
interface GeneratePDFOptions {
  html: string;
  fileName: string;
  modelName: string;
  propertyName: string;
}

const generatePDF = async ({
  html,
  fileName,
  modelName,
  propertyName
}: GeneratePDFOptions): Promise<string>
```

It is also possible to merge variables into your HTML. To do this you can use the Map option to create variables and then use the them in the HTML template to interpolate values like this: {{variable_name}}

Example function:
```js
import templayed from './templayed';

const generatePdf = async ({
  html,
  fileName,
  model: { name: modelName },
  property: [{ name: propertyName }],
  variables,
}) => {
  const variableMap = variables.reduce(
    (previousValue, { key, value }) => ({
      ...previousValue,
      [key]: value,
    }),
    {},
  );

  const htmlTemplate = templayed(html)(variableMap);

  const reference = await generatePDF({
    html: htmlTemplate,
    fileName,
    modelName,
    propertyName,
  });

  return {
    reference,
  };
};

export default generatePdf;
```