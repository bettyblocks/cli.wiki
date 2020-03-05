Component actions enable interaction between components by defining custom functions in target components that can be called by source components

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