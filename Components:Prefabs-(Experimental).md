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

### Options

Options are created by functions that can be imported from the component-sdk, they take a label as the first argument and the second argument takes a configuration object that looks the same as it did in the old prefab system.

Examples:

```javascript
const options = {
  content: variable('Content', { value: ['Default text']}),
  show: toggle('Show', { value: false }),
  backgroundColor: color('Background Color', { value: 'Accent3' })
}
```

There are some convenience functions for creating conditions in configurations, these are used to show or hide options based on the value of another option (e.g. show styling options, show advanced options, etc.)

```javascript
const backgroundColor = color('Background color', { 
  value: 'Accent3',
  configuration: { 
    condition: showIfTrue('styling'),
    /* condition: showIf('styling', false) */
    /* condition: hideIf('styling', false) */
  }
})
```

Refer to the component-sdk documentation for all the types of options and convenience functions we support.

### Reusing code

Now that the component set is being properly transpiled by the typescript compiler, it is now possible to import files and/or libraries to generate your prefabs. **This needs to be thoroughly tested**.

When you want to create a React component in the `beforeCreate` make sure you import React the following way and give your file the `.tsx` extension.

```javascript
import * as React from 'react';
```
Another important note, files in the root of the prefabs directory are assumed to result in a prefab. If you want to reuse pieces of code, please put them in a subdirectory (e.g. `./src/prefabs/data-table/Column.tsx`)

### Real world example

Following is an example for a login form that we created in the experimental set, it also contains an example of how to include an interaction. It looks much the same as it did in the previous prefab style.

```typescript
import * as React from 'react';
import {
  component,
  option,
  prefab,
  BeforeCreateArgs,
  PrefabInteraction,
  InteractionType,
} from '@betty-blocks/component-sdk';

const beforeCreate = ({
  close,
  components: { CreateLoginFormWizard },
  prefab,
  prefabs,
  save,
}: BeforeCreateArgs) => {
  return (
    <CreateLoginFormWizard
      close={close}
      prefab={prefab}
      prefabs={prefabs}
      save={save}
    />
  );
};

const interactions: PrefabInteraction[] = [
  {
    name: 'login',
    sourceEvent: 'onActionSuccess',
    ref: {
      sourceComponentId: '#formId',
    },
    parameters: [],
    type: InteractionType.Global,
  },
];

const attributes = {
  category: 'FORM',
  icon: 'LoginFormIcon',
  interactions,
};

const options = {
  actionId: option('ACTION_JS', { label: 'Action', value: '' }),
};

export default prefab('Login Form', attributes, beforeCreate, [
  component('Form', { options, ref: { id: '#formId' } }, []),
]);

```
<details>
  <summary>Create form example</summary>
  
  ```javascript
   import * as React from 'react';
import {
  component,
  option,
  prefab,
  model,
  filter,
  BeforeCreateArgs,
} from '@betty-blocks/component-sdk';
import { Icon } from '@betty-blocks/component-sdk';

const beforeCreate = ({
  close,
  components: { CreateFormCreateWizard },
  prefab,
  prefabs,
  save,
}: BeforeCreateArgs) => {
  return (
    <CreateFormCreateWizard
      close={close}
      prefab={prefab}
      prefabs={prefabs}
      save={save}
    />
  );
};

const attributes = {
  category: 'FORMV2',
  icon: Icon.CreateFormIcon,
};

const options = {
  actionId: option('ACTION_JS', { label: 'Action', value: '' }),
  modelId: model('Model'),
  filter: filter('Filter', { configuration: { dependsOn: 'modelId' } }),
};

export default prefab('Create Form Beta', attributes, beforeCreate, [
  component('Action Form Beta', { options }, []),
]);

  ```
</details>
