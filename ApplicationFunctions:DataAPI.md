## DataAPI

***
### gql
A function to call the [DataAPI](https://academy.bettyblocks.com/documentation/api/data-api/getting-started-with-the-data-api-338036) with. No authentication is required, as this is built in.

All of the queries available in the DataAPI are available with the gql helper. As well as mutations to create, update and delete data.

Example - Read: 
```
const fetchPost = async() => {
  const query = `
    query {
      onePost(where: $where) {
        id
      }
    }
  `;

  const { data, errors } = await gql(query, { where: { id: { eq: id } } });

  if (errors) {
    throw new Error(errors);
  }

  const { "onePost": record } = data;
}
```

Example - Create: 
```
const createPost = async() => {
  const mutation = `
    mutation {
      createPost(input: $input) {
        id
      }
    }
  `;

  const { data, errors } = await gql(mutation, { input: {firstName: "Betty"} });

  if (errors) {
    throw new Error(errors);
  }

  const { "createPost": record } = data;
}
```