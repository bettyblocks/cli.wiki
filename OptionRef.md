The OptionRef allows you to **inherit** information from a **[property option](https://github.com/bettyblocks/cli/wiki/Components:Component-Options#property)** via the [addChild](https://github.com/bettyblocks/cli/wiki/Add-child) popup.  
This way you can configure your components to distribute information of a property to multiple components.

## Source & Receiver

When using the OptionRef, you need at least two components:

1. A component with a property option (the source):

   ```javascript
   Component(
     {
       options: {
         ...componentOptions,
         property: property("Property", {
           value: "",
           showInAddChild: true,

           // property optionRef with the id #componentPropertyRef
           optionRef: {
             id: "#componentPropertyRef",
           },
         }),
       },
     },
     []
   );
   ```

2. A component which receives property info (the receiver):

   ```javascript
   Text(
     {
       options: {
         ...textOptions,
         contentOption: variable("Content", {
           value: [],

           // inherit 'name' from the option with optionRef id #componentPropertyRef
           optionRef: {
             sourceId: "#componentPropertyRef",
             inherit: "name",
           },
         }),
       },
     },
     []
   );
   ```

## Keys

### id

Make sure that for every property you want to distribute, the id key is unique.  
A good practice is to combine it like this `{component}{option}ref` and optionally add a unique id

```javascript
optionRef: {
  id: '#componentPropertyRef',
},
```

<hr>

### sourceId

The `sourceId` key is related to the id key where you want to inherit from.
You can have multiple options with the same sourceId key, to inherit information from the same property

```javascript
optionRef: {
  sourceId: '#componentPropertyRef',
  inherit: 'label'
}
```

<hr>

### Inherit

The `inherit` key allows you to choose what to inherit from the selected property.  
These are the current available inherit values you can use:

1. **Name**  
   This will use the `database name` of the property.  
   In case of the id property, `id` (snake_case) will be set

   ```javascript
   optionRef: {
     sourceId: '#componentPropertyRef',
     inherit: 'name'
   }
   ```

   Screenshot id property:  
    ![image](https://github.com/user-attachments/assets/dda503b4-a704-4fee-9bba-e87de3177f0c)

2. **Label**  
   This will use the `label` of the model property.  
   In case of the id property, `Id` (with a capital letter) will be set

   ```javascript
   optionRef: {
     sourceId: '#componentPropertyRef',
     inherit: 'label'
   }
   ```

   Screenshot id property:  
   ![image](https://github.com/user-attachments/assets/733872bd-8277-4962-a932-4e16b5b0a141)

3. **Array with object**  
   In case of a [variable option](https://github.com/bettyblocks/cli/wiki/Components:Component-Options#variable), you want to set the value to an array with an object, so it contains a nugget of the selected property.

   - `type: 'PROPERTY'`:

     ```javascript
     optionRef: {
       sourceId: '#componentPropertyRef',
       inherit: [{ name: '$name', id: '$id', type: 'PROPERTY' }]
     }
     ```

     This will create a nugget which inherits the property **value**:  
     ![image](https://github.com/user-attachments/assets/25c472e2-4438-4c44-9c76-628a979e295d)

   - `type 'PROPERTY_LABEL'`:

     ```javascript
     optionRef: {
       sourceId: '#componentPropertyRef',
       inherit: [{ name: '$name', id: '$id', type: 'PROPERTY_LABEL' }]
     }
     ```

     This will create a nugget which inherits the property **label**:  
     ![image](https://github.com/user-attachments/assets/6725ed70-eac6-437a-a314-32c758f0a9ac)

## Use case

When you click the addChild button you only want to show a property select and save the property information to multiple components:

- The property label to a text component to show which property it is
- The property value to another text component to show the value of the property
- And the property value again to a conditional component so that it only shows your components if the value is not empty

Component tree:  
![image](https://github.com/user-attachments/assets/2feb5298-8b65-4226-8009-bbd430f0a486)

AddChild:  
![image](https://github.com/user-attachments/assets/99dd1594-c70f-489a-a624-5114e97489b8)

Component in canvas:  
![image](https://github.com/user-attachments/assets/e2b59b3f-e6d4-4b24-b2eb-23c40a37aa5f)

Component in runtime:  
![image](https://github.com/user-attachments/assets/18b129ac-4fa8-43de-9d68-897e10001b1d)

## Component (with property selector)

```javascript
Component(
  {
    options: {
      ...componentOptions,
      property: property("Property", {
        value: "",
        showInAddChild: true,
        optionRef: {
          id: "#componentPropertyRef",
        },
      }),
    },
  },
  []
);
```

This component has:

- A property option to select and save the property
- A showInAddChild key to show the property selector in the addChild popup
- An optionRef key with the id `#componentPropertyRef` to identify the information source

## Text component (to inherit the property label)

```javascript
Text(
  {
    options: {
      ...textOptions,
      content: variable("Content", {
        value: [],
        optionRef: {
          sourceId: "#componentPropertyRef",
          inherit: [{ name: "$name", id: "$id", type: "PROPERTY_LABEL" }],
        },
      }),
    },
  },
  []
);
```

This component has:

- A content option to store the label text
- An optionRef with:
  - a sourceId with `#componentPropertyRef` to point to the Component property option
  - an inherit with an array to say that it should inherit the label of the property

## Text component (to inherit the property value)

```javascript
Text(
  {
    options: {
      ...textOptions,
      content: variable("Content", {
        value: [],
        optionRef: {
          sourceId: "#componentPropertyRef",
          inherit: [{ name: "$name", id: "$id", type: "PROPERTY" }],
        },
      }),
    },
  },
  []
);
```

This component has:

- A content option to store the value
- An optionRef with:
  - a sourceId with `#componentPropertyRef` to point to the Component property option
  - an inherit with an array to say that it should inherit the value of the property

## Conditional component (to inherit the property value)

```javascript
Conditional(
  {
    options: {
      ...conditionalOptions,
      left: variable("Conditional property", {
        value: [],
        optionRef: {
          sourceId: "#componentPropertyRef",
          inherit: [{ name: "$name", id: "$id", type: "PROPERTY" }],
        },
      }),
    },
  },
  []
);
```

This component has:

- A variable option to store the property value
- An optionRef with:
  - a sourceId with `#componentPropertyRef` to point to the Component property option
  - an inherit with an array to say that it should inherit the value of the property
