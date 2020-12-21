# Actions
This page will teach you how to create the action entity using using the prefab. We will use `createForm` and a ` updateForm` as examples.

## Required fields
The action entity comprises of the following fields:

| Fields      			| Required? 	| Type                |
| :-----        			|    :------ |              :----- |
| name      				| true       |   string            |
| use\_new_runtime   	| Text       |   boolean           |
| id   					| Text       |   uuid              |
| endpoint_id   			| Text       |   uuid              |
| events   			   | Text       |   array             |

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
  {
    kind: 'object',
    name: 'form_object',
    ref: {
      id: '#objectVariableId',
      endpointId: '#endpointId',
    },
    options: {
      modelId: '',
    },
  },
]
```

In the example above we listed the supported variable kinds. This creates an input-variable on the specified endpoint so it’s important that endpointId matches with the endpointId specified in the action. You can do this with help of the ref key if you need more information about refs you can read more here.

The `modelId` for the `construct` and `object` in this example is empty because we’re setting this `modelId` with a `beforeCreate` modal, learn more about the beforeCreate [here] ← insert URL.

If the variable kind is of type `construct` we need to supply a `customModelId` because the `construct` variable also created the custom model for you. 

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

To make the FORM_DATA component option work we need to connect the customModelId, actionId and variableId we created in steps 1 and 2. To do this we’re using the same refs. The modelId will be set by using the beforeCreate.

## Variables

You can define a variable entity at the root level of your prefab. This variable entity can be used to create variables that you can connect to an action. The variable entity looks like this: 

```js
(() => ({
  name: 'CreateForm',
  icon: 'FormIcon',
  category: 'FORM',
  variables: [
    {
      name: 'form_data',
      kind: 'construct',
      ref: {
        id: '#variableId',
        endpointId: '#endpointId',
      },
      options: {
        modelId: '',
        ref: {
          customModelId: '#customModelId',
        },
      },
    },
   {
     kind: 'object',
     name: 'form_object',
     ref: {
       id: '#objectVariableId',
       endpointId: '#endpointId',
     },
     options: {
       modelId: '',
     },
   },
  ],
}))();
```

You can define multiple variables in your prefab up to a max of 20. Each variable object has multiple keys. The name key is optional, if you don’t provide a name it will get a default. At the moment we support `construct` and `object` as variable kind. The `construct` variable will create the actual variable and the custom model itself. The `modelId` has to be set and is required.

In the example above you see three different keys inside the `ref` object. The `customModelId` is necessary to link the created custom model to the variable. The `id` is optional and can be set if you need it in another option. This variable is linked to an action as you can see in the example below. There we need the `endpointId`.

```js
actions: [
  {
    name: 'Update form action',
    ref: {
      id: '#actionId',
      endpointId: '#endpointId',
    },
    useNewRuntime: false,
    events: [
      {
        kind: 'update',
      },
    ],
  },
],
```

As you can see the endpointId inside the ref is matching the endpointId inside the variable ref. This means that the variable will be added as input variable to this endpoint. You can use the custom model variable inside your action that is connected to this endpoint. Want to know more about refs click here: URL
