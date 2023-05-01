## Parse to GQL Fragment

The `parseToGqlFragment` returns a Gql fragment based on the PropertyMap option which can be used to query a record. This function expects the value of the PropertyMap option and a model name and will return an object containing the information for the fragment.

Example:
```javascript
// PropertyMap option
const propertyMap = [
  {
    key: [
      {
        name: 'firstName',
        kind: 'STRING',
      },
    ],
    value: 'John',
  },
  {
    key: [
      {
        name: 'lastName',
        kind: 'STRING',
      },
    ],
    value: 'Doe',
  },
];

// Model option
const modelName = 'Task'

const fragment = await parseToGqlFragment({
  propertyMap,
  modelName,
});
```
The returned fragment can now be used to create a query to fetch all the fields that were passed in the PropertyMap.

Example:
```javascript
const { name, gql: fragmentGql } = fragment;

const query = `
  ${fragmentGql || ''}
  query($where: ${modelName}FilterInput) {
    ${queryName}(where: $where) {
      id
      ${fragmentGql ? `...${name}` : ''}
    }
  }
`;
```