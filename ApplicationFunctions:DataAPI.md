## DataAPI

In order to work with application data in functions, the runtime exposes the `gql` helper, which connects with the [DataAPI](https://academy.bettyblocks.com/documentation/api/data-api/getting-started-with-the-data-api-338036).
All of the queries available in the DataAPI are available with the gql helper. 
Next to this, we also supported (limited) mutations to create, update and delete data.

*** 
### Read

Example: 
```
const fetchPost = async() => {
  const query = `
    query {
      onePost(where: $where) {
        id
      }
    }
  `;

  const { data, errors } = await gql(query, { where: { id: { eq: 1 } } });

  if (errors) {
    throw new Error(errors);
  }

  const { "onePost": record } = data;
}
```

*** 
### Create

Example: 
```
const mutation = `
  mutation {
    createPost(input: $input) {
      id
    }
  }
`;

const { data, errors } = await gql(mutation, { input: {title: "How to fetch records with functions"} });
```

*** 
### Update
Example:
```
const mutation = `
  mutation { 
    updatePost(id: 2, input: $input) {
      id
    }
  }
`;
const {data, errors} = gql(mutation, { input: { title: 'How to update records with functions)', tags: { id: [1] } } })
```

*** 
### Delete
Example:
```
const mutation = `
  mutation {
    deletePost(id: $id)
  }
`
const {data, errors} = gql(mutation, {id: 1})
```