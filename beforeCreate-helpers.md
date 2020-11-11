beforeCreate helpers provide convenient functions and Components that make it easier to configure your Prefabs with the beforeCreate pop-up. The following props are available inside the beforeCreate component:

## Contents

* [prefab](#prefab)
* [save](#save)
* [close](#close)
* [components](#components)
  * [Box](#box)
  * [Button](#button)
  * [ButtonGroup](#buttongroup)
  * [ButtonGroupButton](#buttongroupbutton)
  * [CheckBox](#checkbox)
  * [Content](#content)
  * [DeleteButton](#deletebutton)
  * [DestructiveButton](#destructivebutton)
  * [Dropdown](#dropdown)
  * [Field](#field)
  * [Footer](#footer)
  * [Header](#header)
  * [Heading](#heading)
  * [ModelSelector](#modelselector)
  * [PropertiesSelector](#propertiesselector)
  * [Text](#text)
  * [TextInput](#textinput)
  * [Toggle](#toggle)

## prefab

An object which contains the original prefab.

## save

A function which accepts a (mutated) prefab as an argument. When called the `beforeCreate` pop-up will close and the prefab will be added to the canvas.

## close

A function which closes the pop-up and prevents the prefab from being dropped on the canvas when called.

## components

A collection of components we chose to expose. The components help to keep to the Betty Blocks style guide and give read access to meta data. Here is a list in alphabetical order containing every component we expose, their API and an example on how to use them:

### Box

### Button

### ButtonGroup

### ButtonGroupButton

### CheckBox

### Content

### DeleteButton

### DestructiveButton

### Dropdown

### Field

### Footer

### Header

### Heading

### ModelSelector

Use it to select a model from the current application.

| Props    | type      | default         | description
| :--- | :--- | :--- | :---
| disabled | `boolean` | `false` | Disable all interactions with component.
| fill | `boolean` | `false` | Fill the component width to its parent.
| onChange | `(modelId: string) => void` | | Function which executes when a model is selected in the model selector.
| size | `"small" | "medium" | "large"` | `"large"` | Size of the model selector.
| value | `string` | | A model id used to show the selected model in the model selector.

Example usage:

```jsx
({ components : { ModelSelector } }) => {
  const [modelId, setModelId] = React.useState('');

  return (
    <ModelSelector
      onChange={value => {
        setModelId(value);
      }}
      value={modelId}
    />
  );
}

```

Screenshot:

![ModelSelector helper](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/before-create-helper-modelselector.png)

### PropertiesSelector

### Text

### TextInput

### Toggle
