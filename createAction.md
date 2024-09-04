To create a new action via the onDrop/addChild modal, you can add the `createAction` key to the `ACTION_JS` option.
This will create a new action with an update step and permissions inherited from the page. 
When there are multiple property options on the same component, these will be added to the action as input variables and the assigned in the update step.

```js
  component(
    'Form',
    {
      ref: { id: '#checkboxQuestionForm' },
      options: {
        ...formOptions,
        actionId: option('ACTION_JS', {
          label: 'Action',
          value: '',
          configuration: {
            createAction: {
              name: 'Name of the action',
              template: 'update',
              permissions: 'inherit',
            },
          },
        }),
      },
    }, []);
```