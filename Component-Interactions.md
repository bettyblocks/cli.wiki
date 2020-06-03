Component interactions enable interaction between components by defining custom functions in target components that can be called by source components.

## Interaction Types

Two types of actions are supported at the moment:
- Standard interactions, provided by the platform
- Custom interactions, provided by a component set

### Standard Interactions

The following standard actions are provided at the moment:
- `Toggle`
- `Login`

Standard interactions are linked to component options. See the examples below.

### Custom Interactions

Custom interactions can be defined by using the `B.defineFunction` helper in the JSX body of a component.

The `B.defineFunction` signature looks as follows: `(name: string, interaction: (e: Event) => void): void`.

This helper should be called in a `useEffect` hook to avoid redefining the interaction on every render of the component, like so:

```javascript
useEffect(() => {
  B.defineFunction('Increment', e => setAmount(n => n + 1));
}, []);
```

Make sure the root element of a component supports the triggers you want to enable, like a `<form />` element for the `Submit` trigger and an `<input />` element for the `Change` trigger. Wrapping these elements in a parent, like a `<div />` or a `<section />` element won't work.

Multiple interactions and function definitions per component are now supported! :-)

Whenever you attach something like a `Change` or `Click` to call a `B.defineFunction` the original event will be available as the first argument in your function.

Return values are ignored at the moment.

## Triggers

Interactions are initiated by triggers (events).

Two types of actions are supported at the moment:
- Standard triggers, provided by the platform
- Custom triggers, provided by a component set

### Standard triggers

The following standard triggers are supported at the moment:

- `Click`
- `Change`
- `Focus`
- `Blur`
- `Submit`

The `Success` trigger is only supported in the context of the `Login` action. This will be expanded on in the future.

### Custom Triggers

Custom triggers can be triggered by using the `B.triggerEvent` helper in the JSX body of a component.

The `B.triggerEvent` signature looks as follows: `(name: string, data?: any): void`.

```javascript
const handleClick = event => {
  B.triggerEvent("CustomClick", event);
};
```

It is advised to use custom triggers only in combination with custom functions. In addition it is advised to use custom triggers only in the react function body, instead of inlined at JSX level, like the examples below. But of course that's the best practice for any code.

## Examples

Examples of interactions and triggers

### Default Toggle

#### Prefab

```javascript
(() => ({
  name: 'Panel',
  icon: 'PanelIcon',
  category: 'CONTENT',
  structure: [
    {
      name: 'Panel',
      options: [
        {
          type: 'TOGGLE',
          label: 'Show',
          key: 'show',
          value: true,
        },
      ],
      descendants: [],
    },
  ],
}))();
```

#### Component

```javascript
(() => ({
  name: 'Panel',
  type: 'PANEL',
  icon: 'PanelIcon',
  allowedTypes: [],
  orientation: 'HORIZONTAL',
    jsx: (() => (
    <div className={options.show ? classes.show : classes.hide}>
      Some Panel...
    </div>
  ))(),
  styles: () => () => ({
    show: {
      display: 'block',
    },
    hide: {
      display: 'none',
    },
  }),
}))();
```

### Custom Toggle

#### Prefab

```javascript
(() => ({
  name: 'Panel',
  icon: 'PanelIcon',
  category: 'CONTENT',
  structure: [
    {
      name: 'Panel',
      options: [],
      descendants: [],
    },
  ],
}))();
```

#### Component

```javascript
(() => ({
  name: 'Panel',
  type: 'PANEL',
  icon: 'PanelIcon',
  allowedTypes: [],
  orientation: 'HORIZONTAL',
  jsx: (() => {
    const [show, setShow] = useState(true);

    useEffect(() => {
      B.defineFunction('Toggle', () => setShow(s => !s));
    }, []);

    return (
      <div className={show ? classes.show : classes.hide}>
        Some Panel...
      </div>
    );
  })(),
  styles: () => () => ({
    show: {
      display: 'block',
    },
    hide: {
      display: 'none',
    },
  }),
}))();
```
### Custom Trigger

```javascript
(() => ({
  name: "Button",
  type: "BUTTON",
  icon: "ButtonIcon",
  orientation: "VERTICAL",
  allowedTypes: [],
  jsx: (() => {
    const handleClick = event => {
      B.triggerEvent("CustomClick", event);
    };
    return (
      <button onClick={handleClick} className={classes.root}>
        Button
      </button>
    );
  })(),
  styles: () => () => ({
    root: {},
  }),
}))();
```

### Custom Filter on GetAll with event

#### Prefab

```javascript
(() => ({
  name: 'List',
  icon: 'SelectIcon',
  category: 'CONTENT',
  structure: [
    {
      name: 'List',
      options: [
        {
          type: 'MODEL',
          label: 'Model',
          key: 'model',
          value: '',
        },
        {
          type: 'PROPERTY',
          label: 'Filter property',
          key: 'filterProperty',
          value: '',
        }
      ],
      descendants: [],
    },
  ],
}))();
```

#### Component

```javascript
(() => ({
  name: 'List',
  type: 'LIST',
  icon: 'SelectIcon',
  allowedTypes: [],
  orientation: 'HORIZONTAL',
  jsx: (() => {
    const { filterProperty, model } = options;
    const { GetAll } = B;

    const [filter, setFilter] = useState({});

    useEffect(() => {
      B.defineFunction('Filter', event => {
        const properties = Array.isArray(filterProperty)
          ? filterProperty
          : [filterProperty];

        const rawFilter = properties.reduceRight(
          (acc, curr) => ({
            [curr]: acc,
          }),
          { eq: event.target.value },
        );

        setFilter({
          ...filter,
          ...rawFilter,
        });
      });
    }, []);

    return (
      <div>
        <ul>
          <GetAll modelId={model} filter={filter} skip={0} take={50}>
            {({ data }) => {
              if (data && data.results) {
                return data.results.map(item => <li>{item.name}</li>);
              }

              return '';
            }}
          </GetAll>
        </ul>
      </div>
    );
  })(),
  styles: (() => ({}))(),
}))();
```

Put an input on the page and configure an interaction to call the Filter function onChange on this List component.
