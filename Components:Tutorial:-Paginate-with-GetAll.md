In this tutorial we will create a component which contains a list of data which is paginated. This tutorial assumes that you've gone ahead and [set up your own Component Set](https://github.com/bettyblocks/cli/wiki/Components:Usage).

## End result

Skip to the [end](#result) the see the end result and full Component code.

## Steps

1. [Prefab and component](#prefab-and-component)
2. [Data](#data)
3. [Pagination](#pagination)
4. [Pagination with routing](#pagination-with-routing)

## Prefab and component

Our goal is to show a list of data. To start of we need a Prefab and a Component.

### Prefab

The Prefab configures two Options:
* model: to select a Betty Model to load data from;
* take: to let the user decide how many records our data list should show per page.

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

The Component contains a simple HTML unordered list.

```jsx
(() => ({
  name: 'List',
  type: 'CONTENT_COMPONENT',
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

If we use this Prefab in the Page Builder we should see something like the following:

![Page Builder page with list Component](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/getall_tut_1.png)

For more info about Prefabs and Components checkout [this](https://github.com/bettyblocks/cli/wiki/Components:Tutorial:-Input-Component) tutorial and these pages: [prefab](https://github.com/bettyblocks/cli/wiki/Components:Prefabs) and [component](https://github.com/bettyblocks/cli/wiki/Components:Components).

## Data

To show data using the data API we provide a Component helper: [`GetAll`](https://github.com/bettyblocks/cli/wiki/Components:Component-Helpers#bgetall). Replace the `jsx` in the Component for the following piece of code:

```jsx
<div>
  <B.GetAll modelId={options.model}>
    {({ loading, error, data, refetch }) => {
      if (B.env === 'dev') {
        return (
          <ul>
            {[1, 2, 3, 4, 5].map(() => (
              <li>Data item</li>
            ))}
          </ul>
        );
      }

      if (loading) {
        return (
          <ul>
            <li>Loading...</li>
          </ul>
        );
      }

      if (error) {
        return (
          <ul>
            <li>Error...</li>
          </ul>
        );
      }

      const { results } = data;

      return (
        <ul>
          {results.map(result => (
            <li>{result.name}</li>
          ))}
        </ul>
      );
    }}
  </B.GetAll>
</div>
```

Let's break this apart.

### GetAll helper

```jsx
<B.GetAll modelId={options.model}>
  {({ loading, error, data }) => {}}
</B.GetAll>
```

We use the `GetAll` component to retrieve a list of data. All the `GetAll` component needs is a Betty model id provided to its `modelId` prop. We can use the model option we set up in the [prefab](#prefab) by doing: `modelId={options.model}`.

In the background the `GetAll` component will use [ApolloClient](https://www.apollographql.com/docs/react/) to setup a GraphQL query and send it to our data API. In the progress of doing a request, the `GetAll` component provides us with three variabels:

* `loading`: either `true` or `false`;
* `error`: either `undefined` or contains an error object;
* `data`: either `undefined` or contains a data object.

We can use these variables to handle states in our interface of our Component.

### Placeholder in dev environment

```jsx
if (B.env === 'dev') {
  return (
    <ul>
      {[1, 2, 3, 4, 5].map(() => (
        <li>Data item</li>
      ))}
    </ul>
  );
}
```

We are only able to request data in the runtime environment. The data API is not available in the Page Builder. We can use the [`B.env`](https://github.com/bettyblocks/cli/wiki/Components:Component-Helpers#benv) helper to check the current environment and show some dummy content.

### Loading state

```jsx
if (loading) {
  return (
    <ul>
      <li>Loading...</li>
    </ul>
  );
}
```

As loading data can take some time we can use the `loading` variable to return a custom piece of JSX which will represent our loading state. Right now we're using simple text, but this will be the place to create a nice animating loading spinner for example.

### Error state

```jsx
if (error) {
  return (
    <ul>
      <li>Error...</li>
    </ul>
  );
}
```

A request either succeeds or fails. In the latter case we can use the `error` variable and its contents to show a custom error message.

### List data

```jsx
const { results } = data;

return (
  <ul>
    {results.map(result => (
      <li>{result.name}</li>
    ))}
  </ul>
);
```

When the request succeeds we get a `data` object which contains the data of our model. The data object returned from the `GetAll` helper is structured as follows:

```javascript
{
  results: [],
  totalCount
}
```

In this example we destructure the results from the data object and use the JavaScript `map` method to loop over our results.

### Result

Now, when we use the Prefab in the Page Builder it looks something like this:

![Page Builder page with list Component showing placeholder items](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/getall_tut_2.png)

And in runtime:

![Runtime page with list Component showing data](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/getall_tut_3.png)

**NOTE:** When your data is not loading make sure you set up authentication correctly. Follow [this](https://github.com/bettyblocks/cli/wiki/Components:Tutorial:-Protect-your-data) tutorial to find out how.

## Pagination

For pagination we'll build some interface elements which we'll use to trigger functions which will send a new request with new variables to the server. In this case we will use `skip`, `take` and `totalCount` variables to keep track of the page we're currently at and use the refetch function provided by the `GetAll` component to send the new request and re-render our list.

**What we will build**

* Previous and next buttons.
* Total amount of records indicator.
* Page indicator (e.g. 1 of 5)

### Refetch function

Besides `loading`, `error` and `data`, the `GetAll` component hands us a `refetch` variable as well. `refetch` is a function which we can use to re-fetch our request where we can optionally provide new variables. Let's add a button which calls the `refetch` function after the `ul` which contains the data in our Component:

```jsx
const { results } = data;

return (
  <>
    <ul>
      {results.map(result => (
        <li>{result.name}</li>
      ))}
    </ul>
    <button
      type="button"
      onClick={() => {
        refetch({ skip: 5 });
      }}
    >
      Refetch
    </button>
  </>
);
```

In this case when someone clicks the button, it will update the variables used in the last request, overwrite the `skip` variable, and call the `refetch` function with the variables object. By default the variables object contains `skip` and `take` like this:

```javascript
{
  skip: 0,
  take: 15
}
```

In our case the variables object will be updated like this:

```javascript
{
  skip: 5,
  take: 15
}
```

Now when a user clicks the refetch button, a request will be sent with the new variable object and the interface will re-render and show our updated list of data.

Read more about the `refetch` function [here](https://www.apollographql.com/docs/react/data/queries/#refetching).

### Skip, take and totalCount

Now that we now how the refetch function works we can start creating pagination. To be able to create pagination we need to learn about the following concepts:

* `skip`
* `take`
* `totalCount`

#### skip

`skip` represents the number of records which need to be skipped when returning our data. For example this list of data lives in our database: `[1, 2, 3, 4, 5]`. Now we request data with `skip: 2` in our variables object. The response we will get on our request will be: `[3, 4, 5]`.

When a user triggers a page change we want to update the `skip` value and use it to request new data. We will keep track of this value in state like this:

```javascript
const [skip, setSkip] = useState(0);
```

#### take

`take` represents the number of records returned in the response of a request. `take` can be a number between `0` and `50`. For example again this list of data lives in our database: `[1, 2, 3, 4, 5]`. Now we request data with `take: 2` in our variables object. The response we will get on our request will be: `[1, 2]`.

We use the value of `take` to determine how many records we want to show on our pages. In the [first section](#prefab-and-component) of this tutorial we created an Option for this. We will use this Option to read value for `take`.

```js
const take = parseInt(options.take, 10);
```

#### totalCount

`totalCount` is a value we get in the response of a request with the `GetAll` component. It is a number which represents the total amound of records attached to our model in the database.

We use the value of `totalCount` to determine if there will be another page available for our user to navigate to and to calculate the current page our user is currently at.

### Controls

Now we understand all the concepts, let's create the pagination. We will create the following elements:

* previous button;
* next button;
* total count text;
* current page text.

#### Previous button

There's three things we need to do to make the previous button work:

1. When the button is clicked, the `skip` variable in the state should be updated.
2. When the button is clicked, the `refetch` function should be called.
3. When `skip - take < 0` the button should be disabled.

```jsx
<button
  type="button"
  disabled={skip - take < 0}
  onClick={() => {
    refetch({ skip: skip - take });
    setSkip(prevSkip => prevSkip - take);
  }}
>
  Previous
</button>
```

#### Next button

The next button is pretty much the same as the previous button. The only differences are that we should add `take` to the `skip` variable and we should check `skip + take >= totalCount` for the buttons disabled state.

```jsx
<button
  type="button"
  disabled={skip + take >= totalCount}
  onClick={() => {
    refetch({ skip: skip + take });
    setSkip(prevSkip => prevSkip + take);
  }}
>
  Next
</button>
```

#### Total count text

We want to show our users how many records are available in total. We use the `totalCount` value for this.

```jsx
<span className={classes.totalCount}>
  {totalCount} Item{totalCount !== 1 ? 's' : ''}
</span>
```

#### Current page text

We want to show our users on which page they currently are and how many pages there are in total. We use `skip`, `take` and `totalCount` for this.

```jsx
<span className={classes.spacingRight}>
  {skip / take + 1} of {Math.ceil(totalCount / take)}
</span>
```

### Result

When you have followed all previous steps, your Component should look something like this:

```jsx
(() => ({
  name: 'List',
  type: 'DATALIST',
  allowedTypes: [],
  orientation: 'HORIZONTAL',
  jsx: (
    <div>
      {(() => {
        const [skip, setSkip] = useState(0);
        const take = parseInt(options.take, 10);

        return (
          <B.GetAll modelId={options.model} skip={0} take={take}>
            {({ loading, error, data, refetch }) => {
              if (B.env === 'dev') {
                return (
                  <>
                    <ul>
                      {[1, 2, 3, 4, 5].map(() => (
                        <li>Data item</li>
                      ))}
                    </ul>
                    <span className={classes.spacingRight}>x Items</span>
                    <span className={classes.spacingRight}>x of x</span>
                    <button type="button">Previous</button>
                    <button type="button">Next</button>
                  </>
                );
              }

              if (loading) {
                return (
                  <ul>
                    <li>Loading...</li>
                  </ul>
                );
              }

              if (error) {
                return (
                  <ul>
                    <li>Error...</li>
                  </ul>
                );
              }

              const { results, totalCount } = data;

              return (
                <>
                  <ul>
                    {results.map(result => (
                      <li>{result.name}</li>
                    ))}
                  </ul>
                  <span className={classes.spacingRight}>
                    {totalCount} Item{totalCount !== 1 ? 's' : ''}
                  </span>
                  <span className={classes.spacingRight}>
                    {skip / take + 1} of {Math.ceil(totalCount / take)}
                  </span>
                  <button
                    type="button"
                    disabled={skip - take < 0}
                    onClick={() => {
                      refetch({ skip: skip - take });
                      setSkip(prevSkip => prevSkip - take);
                    }}
                  >
                    Previous
                  </button>
                  <button
                    type="button"
                    disabled={skip + take >= totalCount}
                    onClick={() => {
                      refetch({ skip: skip + take });
                      setSkip(prevSkip => prevSkip + take);
                    }}
                  >
                    Next
                  </button>
                </>
              );
            }}
          </B.GetAll>
        );
      })()}
    </div>
  ),
  styles: () => () => ({
    spacingRight: {
      marginRight: 10,
    },
  }),
}))();
```

The following GIF shows the result in the Page Builder:

![GIF of user setting up the list Component in the Page Builder](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/getall_tut_4.gif)

The result in the runtime:

![GIF of user using list Component in the runtime](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/getall_tut_5.gif)

## Pagination with routing

Will be added later...
