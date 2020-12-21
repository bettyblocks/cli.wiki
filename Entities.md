# Actions

This page will teach you how to create actions from a prefab so you can create your own prefabs that automatically creates actions, events and variables. We will go over all the things that we added to support the createForm and the updateForm prefabs from the default component set. These prefabs automatically generate inputs based on the properties that the user selectors and make the form work in runtime without needing to configure the action.

There are three parts required in your prefab to implement actions with the goal described above.

First we need to define the actions array in our prefab. There is a maximum of 5 actions that can be created in one prefab. We can add an actions array to our prefab like this:
```js
(() => ({
  name: 'CreateForm',
  icon: 'FormIcon',
  category: 'FORM',
  actions: [
    {
      name: 'Create form action',
      ref: {
        id: '#actionId',
        endpointId: '#endpointId',
      },
      useNewRuntime: false,
      events: [
        {
          kind: 'create',
          options: {
            modelId: '',
            assign: [],
          }
        },
      ],
    },
  ],
}))()
```

As you can see in the example above, we added an endpointId to the action entity. This is required to execute the action in runtime. If the endpointId is supplied an endpoint will be automatically generated and connected to the created action.

Each action can have an event array where you can define one or multiple events, it is only possible to add events to the root level of the actions. We have set a maximum of 50 events per action.

We currently support the following events:
```typescript
type EventKind =
  | "create"
  | "update"
```


## Variables

We need a customModel input variable on the endpoint to facilitate the goal we defined at the start of this page. The variable array is defined on the root level of the prefab.

```js
variables: [
  {
    name: 'form_data',
    kind: 'construct',
    modelId: '',
    ref: {
      id: '#variableId',
      endpointId: '#endpointId',
      customModelId: '#customModelId',
    },
  },
]
```

In the example above we use the construct (Custom Model) kind. This creates an input-variable on the specified endpoint so it’s important that endpointId matches with the endpointId specified in the action. You can do this with help of the ref key if you need more information about refs you can read more here.

The modelId in this example is empty because we’re setting this modelId with a beforeCreate modal, learn more about the beforeCreate [here] ← insert URL.

Because this variable is of the construct kind, we need to supply a customModelId. More detailed information about variables can be found here.

## Connecting with component options

The last part to make the defined action work is to add the FORM_DATA option to a component, in this case we’re using the Form component:
```js
structure: [
  {
    name: 'Form',
    options: [
      {
        value: {
          modelId: '',
          ref: {
            customModelId: '#customModelId',
            actionId: '#actionId',
            variableId: '#variableId',
          },
        },
        label: 'Action',
        key: 'formData',
        type: 'FORM_DATA',
        configuration: {
          apiVersion: 'v1',
        },
      }
    ]
  },
]
```

For the FORM_DATA option to work we need to connect the customModelId, actionId and variableId we created in steps 1 and 2. To do this we’re using the same refs. The modelId will be set using the beforeCreate again.

It is also possible to use the ACTION option to connect the created action, this can be useful when you don’t need new inputs to be added to the customModel.

```js
structure: [
  {
    name: 'Button',
    options: [
      {
        label: 'Action',
        key: 'actionId',
        type: 'ACTION',
        ref: {
          value: '#actionId',
        },
        configuration: {
          apiVersion: 'v1',
          condition: {
            type: 'SHOW',
            option: 'linkType',
            comparator: 'EQ',
            value: 'action',
          },
        },
      }
    ]
  }
]
```