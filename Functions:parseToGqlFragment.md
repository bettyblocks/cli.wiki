## Parse to GQL Fragment

This helper function will return a Gql fragment based on the PropertyMap option which can be used to query a record. This function expects the value of the PropertyMap option and a model name `{ propertyMap, modelName }` and will return an object containing `{ name, gql }`

Example:
```javascript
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
const modelName = 'Task'

const fragment = await parseToGqlFragment({
  propertyMap,
  modelName,
});
```
The returned fragment can now be used to create a query to fetch all the fields that where passed in the PropertyMap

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