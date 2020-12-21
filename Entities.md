# Actions
This page will teach you how to create the action entity using using the prefab. We will use `createForm` and a ` updateForm` as examples.

## Required fields
The action entity comprises of the following fields:

| Fields      			        | Required?  | Type                |
| :-----        			|    :------ |              :----- |
| name      				| true       |   string            |
| use\_new_runtime   	                | Text       |   boolean           |
| id   					| Text       |   uuid              |
| endpoint_id   			| Text       |   uuid              |
| events   			        | Text       |   array             |

We currently support the following events:
```typescript
type EventKind =
  | "create"
  | "update"
```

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

## Variables

You can define a variable entity at the root level of your prefab. This variable entity can be used to create variables that you can connect to an action. 

### Required fields
The variable entity comprises of the following fields:

| Fields      			        | Required?  | Type                |
| :-----        			|    :------ |              :----- |
| name      				| true       |   string            |
| kind   	                        | true       |   string            |
| id   					| no         |   uuid              |
| endpoint_id   			| no         |   uuid              |

We currently support the following variable kinds:
```typescript
type VariableKind =
  | "construct" // Custom model
  | "object"
```


The variable entity can look like the example below. 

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

You can define multiple variables in your prefab up to a max of 20. Each variable object has multiple keys. At the moment we support `construct` and `object` as variable kind. The `construct` variable will create the actual variable and the `custom model` itself thats why you need to provide a `customModelId`.
