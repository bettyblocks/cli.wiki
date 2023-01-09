## Add child

With the add child option it is possible to add a predefined child structure in the parent component, after which it can be used to add a set of prefabs to the parent component.

To show a modal for adding a new child, an `addChildWizardType` must be described. This determines what kind of modal should be opened. Currently it is only possible to use the `ChildSelector`.
This opens a modal with options marked with the `showInAddChild` key.

When the user adds a new child, it is always placed last.

For example, a dataTableColumn (child) to a dataTable (parent):

```js
const reconfigure = {
  children: [
    DataTableColumn({
      options: {
        ...dataTableColumnOptions,
        property: property('Property', {
          value: '',
          showInAddChild: true,
        }),
      },
    }),
  ],
  addChildWizardType: 'ChildSelector',
};
```

```js

export default makePrefab(
  'Datatable',
  attrs,
  beforeCreate,
  [DataTable({})],
  reconfigure, // <---- don't forget to pass the reconfigure object to the makePrefab function
);

```

## Reconfigure

To reconfigure the children in the parent, you can enable this with the reconfigure option. This gives the user a clear overview of all children in the parent.

To show a modal for displaying the reconfigure, a `reconfigureWizardType` must be described. This determines what kind of modal should be opened. Currently it is only possible to use `PropertiesSelector` or `ChildrenSelector`.

### PropertiesSelector
This shows a modal where the user can only select properties of the selected model of the parent component.

### ChildrenSelector
This shows a modal that displays a list of children and their options.
The options can be defined in the reconfigure object with the key `showInReconfigure`:

```js
const reconfigure = {
  children: [
    DataTableColumn({
      options: {
        ...dataTableColumnOptions,
        property: property('Property', {
          value: '',
          showInReconfigure: true,
        }),
      },
    }),
  ],
  reconfigureWizardType: 'ChildrenSelector',
};
```

## Wrapper in reconfigure
The `ChildrenSelector` and the `ChildSelector` can also handle the `wrapper`. For this you can add a wrapper as a child in the reconfigure object:

```js
const reconfigure = {
  children: [
    wrapper(
      {
        label: 'Wrapper',
        options: {
          buttonText: linked({
            label: 'Button text',
            value: {
              ref: {
                componentId: '#button',
                optionId: '#buttonText',
              },
            },
            showInReconfigure: true,
            showInAddChild: true,
          }),
        },
      },
      [
        Box({}, [
          Button(
            {
              ref: { id: '#button' },
              options: {
                ...buttonOptions,
                buttonText: variable('Button text', {
                  value: ['Button'],
                  ref: { id: '#buttonText' },
                }),
              },
            },
            [],
          ),
        ]),
      ],
    ),
  ],
  reconfigureWizardType: 'ChildrenSelector',
  addChildWizardType: 'ChildSelector',
};
```