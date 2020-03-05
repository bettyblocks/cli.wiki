Component actions enable interaction between components by defining custom functions in target components that can be called by source components.

Actions are initiated by triggers (events). The following triggers are supported at the moment:

- `Click`
- `Change`
- `Focus`
- `Blur`
- `Submit`

The `Success` trigger is only supported in the context of the `Login` action. This will be expanded on in the future.

Two types of actions are supported at the moment:
- Default actions, provided by the platform
- Custom actions, provided by a component set

The following default actions are provided at the moment:
- `Toggle`
- `Login`

Default actions are linked to component options. See the examples below.

Custom actions can be defined by using the `B.defineFunction` helper in the JSX body of a component.

The define function signature looks like the following:

`B.defineFunction(name: string, action: Function): void`

This helper should be called in a `useEffect` hook to avoid redefining the action on every (re)render of the component, like so:

```javascript
useEffect(() => {
  B.defineFunction('Increment', () => setAmount(n => n + 1));
}, []);
```

Make sure the root element of a component supports the triggers you want to enable, like a `<form />` element for the `Submit` trigger, and a `<input />` element for the `Change` trigger. Wrapping these elements in a parent, like a `<div />` or a `<section />` element won't work.

Only one action per component is supported at the moment, although multiple actions on the same page will work as long as all of the following conditions are met:
- Only one custom action is defined on each component
- Only one action is linked to each source component
- Only one action is linked to each target component

## Examples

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