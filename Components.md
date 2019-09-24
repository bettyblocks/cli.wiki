A Component is a function returning a JavaScript object telling Betty Blocks how to render a part of your Page. A Component is always part of a Prefab.

## Type

```typescript
interface ComponentStructure {
  allowedTypes: string[];
  jsx: JSX.Element;
  name: string;
  orientation: Orientation;
  styles: B => Theme => Styles;
  type: string;
}
```

## Example

This example configures a heading Component:

```jsx
(function Component() {
  return {
    name: 'Heading',
    type: 'HEADING',
    allowedTypes: [],
    orientation: 'HORIZONTAL',
    jsx: (
      <div>
        <h1 className={classes.heading}>{options.text}</h1>
      </div>
    ),
    styles: B => theme => ({
      heading: {
        color: '#E9004C',
      },
    }),
  };
})();
```

## Keys

The following keys are required:

### name

Name of the Component, used as a reference inside the structure of a Prefab. This name is also used to [reference the Component in a Component Configuration](#name-1).

The name has type `string`.

### type

This sets the type of a Component. The type can be used in [the `allowedTypes` of other Components](#allowedtypes) to determine whether this type can be nested.

The type is a `string`.

### allowedTypes

A list of types which the Component allows as children. See also [the `type` key](#type-2)

AllowedTypes has type `string[]`.

### orientation

States whether the drop indicator in the Page Builder will be shown vertically or horizontally when the Component is dragged or moved on the canvas.

Orientation is of the following type:

```typescript
type Orientation = "HORIZONTAL" | "VERTICAL";
```

### jsx

The template of the Component. See [Introducing JSX](https://reactjs.org/docs/introducing-jsx.html) and [JSX in depth](https://reactjs.org/docs/jsx-in-depth.html) to learn more about this templating language. Inside the JSX you can make use of [Component Helpers](#component-helpers).

Jsx has type `JSX.Element`.

### styles

The styles scoped to the Component. See [CSS in JS](https://cssinjs.org/) to learn more about the framework.

Styles has type `B => Theme => Styles`.