## DataAPI

In order to work with application data in functions, the runtime exposes the `gql` helper, which connects with the [DataAPI](https://docs.bettyblocks.com/en/articles/5775378-getting-started-with-the-data-api).
All of the queries available in the DataAPI are available with the gql helper. 
Next to this, we also supported mutations to create, update and delete data. 

For more info/details on [DataAPI Mutations](/bettyblocks/cli/wiki/Functions:DataAPI:Mutations)

Couple of examples:

*** 
### Read

Example: 
```javascript
const query = `
  query {
    onePost(where: $where) {
      id
      title
    }
  }
`;
const {data, errors} = await gql(query, { where: { id: { eq: id } } });
```

*** 
### Create

Example: 
```javascript
const mutation = `
  mutation {
    createPost(input: $input) {
      id
    }
  }
`;
const {data, errors} = await gql(mutation, { input: { title: "New Post" } });
```

*** 
### Update
Example:
```javascript
const mutation = `
  mutation {
    updatePost(id: $id, input: $input) {
      id
    }
  }
`;
const {data, errors} = await gql(mutation, { id: id, input: { title: "Updated Post" } });
```

*** 
### Delete
Example:
```javascript
const mutation = `
  mutation {
    deletePost(id: $id) {
      id
    }
  }
`;
const {data, errors} = await gql(mutation, { id: id });
```