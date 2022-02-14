*THIS VERSION OF WRITING PREFABS IS EXPERIMENTAL AND SUBJECT TO CHANGE*

A Prefab is something you can drag onto the canvas inside the Page Builder. Prefabs appear in the sidebar of the Page Builder. The following screenshot shows four Prefabs in the category `NAVIGATION` in the sidebar of the Page Builder.

![A category in the sidebar with several Prefabs.](https://github.com/bettyblocks/cli-wiki-images/raw/master/sidebar_category.png)

A Prefab is configured by a typescript file returning a prefab structure.

### Example

This example configures a heading Prefab containing a single `Heading` Component:

```javascript
import { component, prefab, text } from '@betty-blocks/component-sdk';

const attributes = {
  category: 'CONTENT',
  icon: 'HEADING_ICON',
}

const options = {
  text: text('Heading text')
}

export default prefab('Hello World', attributes, undefined, [
  component('Heading', { options }, []);
])

```

Checkout https://github.com/bettyblocks/component-sdk to see what is supported in the SDK.

#### beforeCreate

A React component which will be rendered in a pop-up when the user drags the prefab on the canvas.

Use this feature to guide your user when he/she is using your prefab. Maybe your prefab works best when certain options are filled in? Make sure to let the user set those options in the pop-up! For example, a data table is of no use when it doesn't display any data. Let the user select the data to show in the data table before it is dropped on the canvas!

![Data table before create example](https://github.com/bettyblocks/cli-wiki-images/raw/master/prefab-beforecreate-example.png)

Go to [this page](https://github.com/bettyblocks/cli/wiki/Components:beforecreate) for more info on how to use it.

#### structure

An array of Component Configurations for the Components in the Prefab. Read more about Component Configurations in the next section.

The structure has type `ComponentConfiguration[]`.

## Component Configurations

Component Configurations are defined in the `structure` of a Prefab, and recursively in the `descendants` of another Component Configuration.

### Type

```typescript
interface ComponentConfiguration {
  descendants: ComponentConfiguration[];
  name: string;
  options: ComponentOption[];
}
```

## References

With references we can link [entities](https://github.com/bettyblocks/cli/wiki/Components:Additional-entities) in a prefab in a readable manner. References are used when one entity has a dependency on another entity. For example, we can create a variable that is linked to an action.

#### How references work

In this example, we have one action that has a ref-object. Before the prefab is send to the backend, all the keys inside the ref-object will be converted to an `UUID` and will move to the parent object. For example:  
```js
ref: {
  id: '#actionId',
  endpointId: '#endpointId',
}
```
will be replaced with: 
```js
id: '35044618145647a6a6ae8cadb27c772b',
endpointId: '65b2461514a647a6a6ae8cad92767123'
```
Note that the object `ref` does not exist anymore.

An array of references is also possible:
```js
ref: {
  path: ['#ref1', '#ref2']
}
```

Which results in:

```js
path: ['a321141814ab47a6a6ae8cccb21c77cc', '12b246abc4a647a6a6698cad92764444']
```
#### References used with entities:

```js
actions: [
  {
    name: 'Create form action',
    ref: {
      id: '#actionId',                  // *1
      endpointId: '#endpointId'         // *2
    },
    useNewRuntime: false,
  },
],
```
To link this action to a component option, of type ACTION, we can use the same `ref` as we did in the example above: `#actionId`.

```js
structure: [
  {
    name: 'Button',
    options: [
      {
        key: 'actionId',
        type: 'ACTION',
        ref: {
          value: '#actionId',          // *1
        },
      },
    ]
  }
]
```
*1 : As you can see, the `action component option` is now linked to the `action` inside the `actions entity` by the `#actionId` ref. They will both use the same `uuid`, so they are connected.

*2 : The action is linked to an endpoint through the `endpointId` ref.
