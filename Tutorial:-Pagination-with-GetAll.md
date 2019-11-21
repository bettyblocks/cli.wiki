In this tutorial we will create a component which contains a list of data which is paginated. This tutorial assumes that you've gone ahead and [set up your own Component Set](https://github.com/bettyblocks/cli/wiki/Usage).

## End result

We'll be working towards the following end result:

IMAGE

Skip to the end(LINK) the see the full component code.

## Steps

1. Prefab and component(LINK)
2. Data(LINK)
3. Pagination(LINK)
4. Bonus: Pagination with routing(LINK)

## Prefab and component

Our goal is to show a list of data. To start of we need a prefab and a component.

### Prefab

The prefab configures two options:
* model: to select a Betty model to load data from
* take: to let the user decide how many records our data list should show per page

```jsx
(() => ({
  name: 'List',
  icon: 'UnorderedListIcon',
  category: 'CONTENT',
  structure: [
    {
      name: 'List',
      options: [
        {
          value: '',
          label: 'Model',
          key: 'model',
          type: 'MODEL',
        },
        {
          value: 15,
          label: 'Rows per page (max 50)',
          key: 'take',
          type: 'NUMBER',
        },
      ],
      descendants: [],
    },
  ],
}))();
```

### Component

The component contains a simple html unordered list.

```jsx
(() => ({
  name: 'List',
  type: 'DATALIST',
  allowedTypes: [],
  orientation: 'HORIZONTAL',
  jsx: (
    <ul>
      <li>List item</li>
    </ul>
  ),
  styles: () => () => ({}),
}))();
```

If we use this prefab in the Page Builder we should see something like the following:

IMAGE

For more info about prefabs and components checkout [this](https://github.com/bettyblocks/cli/wiki/Tutorial:-Input-Component) tutorial and these pages: [prefab](https://github.com/bettyblocks/cli/wiki/Prefabs) and [component](https://github.com/bettyblocks/cli/wiki/Components).

## Data

To show data using the data API we provide a component helper: [`GetAll`](https://github.com/bettyblocks/cli/wiki/Component-Helpers#bgetall). Replace the `jsx` in the component for the following piece of code:

```jsx
<ul>
  <B.GetAll modelId={options.model}>
    {({ loading, error, data }) => {
      if (B.env === 'dev') {
        return [1, 2, 3, 4, 5].map(() => <li>Data item</li>);
      }

      if (loading) {
        return <li>Loading...</li>;
      }

      if (error) {
        return <li>Error...</li>;
      }

      const { results } = data;

      return results.map(result => <li>{result.title}</li>);
    }}
  </B.GetAll>
</ul>
```

Let's break this apart.

### GetAll helper

```jsx
<B.GetAll modelId={options.model}>
  {({ loading, error, data }) => {}}
</B.GetAll>
```

We use the `GetAll` component to retrieve a list of data. All the `GetAll` component needs is a Betty model id provided to its `modelId` prop. We can use the model option we set up in the [prefab](#prefab) by doing: `modelId={options.model}`.

In the background the `GetAll` component will setup a GraphQL query to send to our data API. In the progress of doing a request, the `GetAll` components provides us with three variabels:

- `loading` -> either `true` or `false`
- `error` -> either `undefined` or contains an error object
- `data` -> either `undefined` or contains a data object

We can use these variables to handle states in our interface of our component.

### Placeholder in dev environment

```jsx
if (B.env === 'dev') {
  return [1, 2, 3, 4, 5].map(() => <li>Data item</li>);
}
```

We are only able to request data in the runtime environment. The data API is not available in the Page Builder. We can use the `B.env`(LINK) helper to check the current environment and show some dummy content.

### Loading state

```jsx
if (loading) {
  return <li>Loading...</li>;
}
```

As loading data can take some time we can use the `loading` variable to return a custom piece of JSX which will represent our loading state. Right now we're using simple text, but this will be the place to create a nice animating loading spinner for example.

### Error state

```jsx
if (error) {
  return <li>Error...</li>;
}
```

A request either succeeds or fails. In the latter case we can use the `error` variable and its contents to show a custom error message.

### List data

```jsx
const { results } = data;

return results.map(result => <li>{result.title}</li>);
```

When the request succeeds we get a `data` object which contains the data of our model. The data object returned from the `GetAll` helper is structured as follows:

```javascript
{
  results: [],
  totalCount
}
```

In this example we destructure the results from the data object and use a JavaScript `map` function to loop over our results.

## Pagination

* Pagination maken met refetch function

## Bonus: Pagination with routing

* Pagination met page in query param maken
