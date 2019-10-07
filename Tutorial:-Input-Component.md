In this tutorial we will create an input Component that can be used in the Betty Blocks Page Builder. This tutorial assumes that you've gone ahead and [set up your own Component Set](https://github.com/bettyblocks/cli/wiki/Usage).

## Steps

To create our Component, we'll follow these steps:

1. Prepare the Prefab.
2. Prepare the Component.
3. Write the JSX.
4. Add Component Options.
5. Style the Component.

## 1. Prepare the Prefab

If you are unsure what a Prefab is, [find out here](https://github.com/bettyblocks/cli/wiki/Prefabs).

Inside `./src/prefabs`, add a file called `input.js` containing the following:

```jsx
(() => ({
  name: "Input",
}))();
```

This Prefab only contains a name, `Input`, which corresponds to the filename `input.js`. We'll add a couple more fields so that it can be used in the Page Builder.

First off, let's choose the icon to represent this Prefab in the Page Builder sidebar. A list of available icons can be found [here](https://github.com/bettyblocks/cli/wiki/Prefabs#icon). Let's go with `"TextInputIcon"` for now:


```jsx
(() => ({
  name: "Input",
  icon: "TextInputIcon"
}))();
```
