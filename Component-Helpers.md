Component Helpers provide convenient objects and [Components](#components) that make it easier to integrate your [Components](#components) with the Betty Blocks platform. The following objects are available inside the JSX of a [Component](#components):

## classes

An object supplied by JSS to apply styling to elements. The keys and values are based on the `styles` object defined in the [Component](#components). [Read more about JSS](https://cssinjs.org/#react-jss-example).

## options

An object containing the values of the [Options](#options). The [Options](#options) are defined inside the `options` of the [Prefab](#prefabs), and their values are supplied by the builder in the Page Builder sidebar.

If an [Option](#options) with `name` `'titleText'` was defined in the [Prefab](#prefabs), its value may be used in JSX like so:

```jsx
<h1>{options.titleText}</h1>
```

Options have type `{ [key: string]: any }`.

## children

Marks the place to render child [Components](#components). [Read more about child components](https://reactjs.org/docs/react-api.html#reactchildren).

Children have type `JSX.Element | JSX.Element[] | undefined`.

## <B.Link>

The predefined `B.Link` Component creates a link to another Page.

Render the link to the endpoint with the `B.Link` Component:

```jsx
<div>
  <B.Link to={url}>Link to a page</B.Link>
</div>
```

See [the React Router documentation on the Link component](https://github.com/ReactTraining/react-router/blob/master/packages/react-router-dom/docs/api/Link.md) for more information.

B.Link is a `Component`.

## B.getRoute()

Use `B.getRoute` to get the URL of a selected endpoint.

Use an [Option](#options) of type `ENDPOINT` to allow the builder to select an Endpoint:

```javascript
{
  label: 'Link to an endpoint',
  key: 'linkTo',
  value: null,
  type: 'ENDPOINT'
}
```

Pass the option value to `B.getRoute` to get a URL that can be used with the `B.Link` Component:

```jsx
<div>
  <B.Link to={B.getRoute(options.linkTo)}>Link to a page</B.Link>
</div>
```

B.getRoute has type `(id: string) => string`.

## B.getVar()

If you know the `id` of an Input Variable, use `B.getVar` to retrieve the value:

```jsx
<div>
  <p>You are {B.getVar(id)} years old.</p>
</div>
```

If the Variable with id `id` has name `age`, and the URL contains a parameter `age`, the value of this parameter will be rendered inside the JSX.

B.getVar() has type `(id: string) => string`.

## <B.Query>

Use the `B.Query` Component to retrieve Betty Blocks Model data. To query data, you will need to provide a GraphQL query to the `B.Query` Component, along with the appropriate variables. Use `B.getModelQuery` to create such a query based on a Model.

The Component must contain a function exposing three objects:

- `loading` is a boolean indicating whether data is being retrieved.
- `error?` is a either an `Error` or `undefined`.
- `data` is `undefined`, or an object with two keys:
  - `results` contains a key-value map from Model name to a list of Model records. A Model record is itself also a key-value map from Property name to value.
  - `totalCount` contains the total number of Model records in the database.

Use these objects to render data inside your JSX. In the following example, we want to render a list of values of a certain Property for each record of a given Model.

```jsx
<B.Query query={modelQuery}>
  {({ loading, error, data }) => {
    if (loading) {
      return <span>Loading...</span>;
    }

    if (error) {
      return <span>Something went wrong: {error.message} :(</span>;
    }

    const modelName = Object.keys(data)[0];
    const { totalCount, results } = data[modelName];

    return (
      <div>
        <p>There are {totalCount} records.</p>
      </div>
      <ul>
        results.map({id} => <li key={id}>id</li>);
      </ul>
    );
  }}
</B.Query>
```

See [the Apollo GraphQL documentation on the queries](https://www.apollographql.com/docs/react/v2.5/essentials/queries/) for more information.

B.Query is a `Component`.

## B.getModelQuery()

The Builder can specify a Model through a [Component Option](#options) of type `MODEL`. Pass the value of this [Option](#options) to `B.getModelQuery` to create a GraphQL query.

The Model [Option](#options) listed in the [Prefab](#prefabs) might look like:

```javascript
{
  value: '',
  label: 'Model',
  key: 'model',
  type: 'MODEL',
}
```

Passing the value to `B.getModelQuery` returns a GraphQL query:

```javascript
const modelQuery = B.getModelQuery(options.model);
```

The query can be used to create a `B.Query` Component.

B.getModelQuery has type `(id: string) => string`.

## B.getProperty()

The Builder can specify a Property through a [Component Option](#options) of type `PROPERTY`. Pass the value of this [Option](#options) to `B.getProperty` to obtain information about the property:

The Property [Option](#options) listed in the [Prefab](#prefabs) might look like:

```javascript
{
  value: '',
  label: 'Property',
  key: 'property',
  type: 'PROPERTY',
}
```

Passing the value to `B.getProperty` returns information about the Property:

```javascript
const { kind, modelId, name } = B.getProperty(options.property);
```

You can use this information to interpret the data returned inside a `<B.Query>`, or to display the Property value differently for certain Property kinds.

B.getProperty has the following type:

```typescript
B.getProperty: (id: string) => Property;

interface Property {
  kind: string;
  modelId: string;
  name: string;
}
```

## useRouter()

Use `useRouter` to base the behavior of your [Component](#components) on history or the current URL. Calling `useRouter` returns an object with three keys:

```jsx
const { history, location, match } = useRouter();
```

- `history` returns an object with several useful methods that read and manipulate the history of the Application. [Read more about the `history` library](https://github.com/ReactTraining/history). Some of the more useful methods include:
  - `history.push`
  - `history.goBack`
  - `history.goForward`
- `location` contains information about the current location like path_name, hash, parameters, etc. [Read more about the `location` object](https://reacttraining.com/react-router/web/api/location).
- `match` tells you how the current route matches the current URL. [Read more about the `match` object](https://reacttraining.com/react-router/web/api/match).

**Note:** this function only works within the runtime environment. In the builder environment it does nothing.

useRouter has the following type:

```typescript
useRouter: () => RouterContext;

interface RouterContext {
  history: History; // ('history' package)
  location: Location; // ('react-router' package)
  match: match; // ('react-router' package)
}
```

## useState()

Use `useState` to keep track of state within your [Component](#components). In the following example, a button toggles the state of a paragraph:

```jsx
const [enabled, setEnabled] = useState(false);

return (
  <div>
    <p>I'm {enabled ? 'enabled' : 'disabled'}</p>
    <button onClick={() => setEnabled(prevState => !prevState)}>
      {enabled ? 'Disable' : 'Enable'}
    </button>
  </div>
);
```

useState has type `<T>(T) => [T, () => void]`.

## useReducer()
​
Use `useReducer` when you have complex state logic. It is an alternative to `useState`.
​
```jsx
const initialState = { count: 0 };
​
function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    default:
      throw new Error('Specify a valid action type.');
  }
}
​
const [state, dispatch] = useReducer(reducer, initialState);
​
return (
  <>
    {state && <p>{state.count}</p>}
    <button
      type="button"
      onClick={() => {
        dispatch({ type: 'increment' });
      }}
    >
      Count
    </button>
  </>
);
```
​
[Read more about the `useReducer` hook](https://reactjs.org/docs/hooks-reference.html#usereducer).
​
## useRef()
​
Use `useRef` to manage a mutable JavaScript object for the full lifetime of a component. Refs are primarily used as a way to access the DOM via the `ref` attribute. However it has a lot more usecases.
​
```jsx
const input = useRef(null);
​
const handleClick = () => {
  input.current.focus();
};
​
return (
  <>
    <input ref={input} type="text" />
    <button type="button" onClick={handleClick}>
      Focus input
    </button>
  </>
);
```
​
[Read more about the `useRef` hook](https://reactjs.org/docs/hooks-reference.html#useref).
​
## useEffect()
​
Use `useEffect` to handle side effects in you components. It accepts a function which is executed after every complete render.
​
```jsx
const [count, setCount] = useState(0);
​
useEffect(() => {
  document.title = `You clicked ${count} times`;
}, [count]);
​
return (
  <>
    <p>{count}</p>
    <button
      type="button"
      onClick={() => {
        setCount(prevCount => prevCount + 1);
      }}
    >
      Count
    </button>
  </>
);
```
​
[Read more about the `useEffect` hook](https://reactjs.org/docs/hooks-reference.html#useeffect).
​
## useCallback()
​
Use `useCallback` memoize a callback which will only be update when a specified dependency changes.
​
```jsx
const memoizedCallback = useCallback(
  () => {
    doSomething(a, b);
  },
  [a, b, doSomething],
);
```
​
[Read more about the `useCallback` hook](https://reactjs.org/docs/hooks-reference.html#usecallback).