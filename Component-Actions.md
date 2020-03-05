A Component is a function returning a JavaScript object telling Betty Blocks how to render a part of your Page. A Component is always part of a Prefab.

## Examples

### Toggle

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
    <div className={options.show ? classes.root : classes.hidden}>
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

    return <div className={show ? classes.show : classes.hide}>Some Panel...</div>;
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