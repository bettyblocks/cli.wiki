To have options inherit meta data (label, name) of a model property you can use the `optionRef` key on a property option and target options like this:

Linked property option on a wrapper:
```js
  property: linked({
    label: 'Question',
    value: {
      ref: {
        componentId: '#dropdownInput',
        optionId: '#dropdownInputProperty',
      },
    },
    optionRef: { 
      id: '#dropdownInputPropertyRef', // this will be the identifier of the option which sets a value to distribute to options with the same id as sourceId
    },
    configuration: {
      showOnDrop: true,
    },
  }),
```

The original property option:
```js
  property: property('Question', {
    value: '',
    ref: {
      id: '#dropdownInputProperty',
    },
    showInAddChild: true,
  }),
```

In the target option:
```js
  label: variable('Label', {
    value: [''],
    ref: { id: '#dropdownInputLabel' },
    optionRef: {
      sourceId: '#dropdownInputPropertyRef', // this sourceId is the same as the optionRef id defined in the linked option above
      inherit: 'name', // the name of the model property will be used to set the value of the label
    },
    configuration: {
      allowPropertyName: true,
    },
  }),
```

Now, when you select a property and save the component via the addChild or onDrop, the name of the model property will be set in the variable option value.

The `inherit` key can have different values:
 - `name`: this will use the `database name` of the model property. In case of the id property. `id` will be set to the option value
 - `label`: this will use the `name` of the model property. In case of the id property, the value `Id` (with a capital letter) will be set to the option value
