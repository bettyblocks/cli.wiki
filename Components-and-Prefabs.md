Before you get started with the Component System make sure you are familiar with the [Core Concepts](https://github.com/bettyblocks/cli/wiki/Core-Concepts).

The Betty Blocks Component System consists of two main data structures: Prefabs and Components. Prefabs consists of one or more Components. Components can be made configurable through Component Options.

The End User only deals with Prefabs and its Options.

![The main component system concepts: components, configurations, options and prefabs.](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/concepts.png)

## Types

For those familiar with TypeScript, read more about [the types of the Component System](https://github.com/bettyblocks/cli/wiki/Types).

## Prefabs

A Prefab is something you can drag onto the canvas inside the Page Builder. Prefabs appear in the sidebar of the Page Builder. The following screenshot shows four Prefabs in the category `NAVIGATION` in the sidebar of the Page Builder.

![A category in the sidebar with several Prefabs.](https://github.com/bettyblocks/cli-wiki-images/raw/master/sidebar_category.png)

A Prefab is configured by a function returning a JavaScript object with predefined keys.

### Type

```typescript
type Prefab = () => PrefabStructure;

interface PrefabStructure {
  category: string;
  icon: string;
  name: string;
  structure: ComponentConfiguration[];
}
```

### Example

This example configures a heading Prefab containing a single `Heading` Component:

```javascript
(function Prefab() {
  return {
    name: "Hello World",
    icon: "HEADING_ICON",
    category: "CONTENT",
    structure: [
      {
        name: "Heading",
        options: [
          {
            label: "Heading text",
            key: "text",
            value: "Hello World",
            type: "TEXT"
          }
        ],
        descendants: []
      }
    ]
  };
})();
```

### Keys

The following keys are required:

#### name

The name of the Prefab in the Page Builder sidebar.

In the following screenshot the Prefab names have been marked Betty red.

![Prefab names as they appear in the Page Builder sidebar.](https://github.com/bettyblocks/cli-wiki-images/blob/master/name_highlighted.png)

The name has type `string`.

#### icon

The icon in the Page Builder sidebar next to the Prefab name.

In the following screenshot the Prefab icons have been given a Betty red background.

![Icons as they appear in the Page Builder sidebar, marked red.](https://github.com/bettyblocks/cli-wiki-images/raw/master/icon_highlighted.png)

The icon has the following type:

```typescript
type Icon =
  | "AccordionIcon"
  | "AccordionItemIcon"
  | "AlertIcon"
  | "AutoCompleteIcon"
  | "BreadcrumbIcon"
  | "BreadcrumbItemIcon"
  | "ButtonGroupIcon"
  | "ButtonIcon"
  | "CheckboxIcon"
  | "Column2Icon"
  | "Column3Icon"
  | "ColumnIcon"
  | "ContainerIcon"
  | "DataContainer"
  | "DataTable"
  | "DataTableBody"
  | "DataTableColumn"
  | "DataTableHead"
  | "DataTableRow"
  | "DatePickerIcon"
  | "DateTimePickerIcon"
  | "DefinitionListIcon"
  | "DynamicFormIcon"
  | "DynamicTableIcon"
  | "DynamicTilesIcon"
  | "EmailInputIcon"
  | "FileInputIcon"
  | "FormIcon"
  | "GridIcon"
  | "HiddenInputIcon"
  | "HorizontalRuleIcon"
  | "HtmlIcon"
  | "IbanInputIcon"
  | "IconIcon"
  | "ImageIcon"
  | "ImageInputIcon"
  | "IncludeIcon"
  | "LabelIcon"
  | "Layout1Icon"
  | "Layout2Icon"
  | "Layout363Icon"
  | "Layout444Icon"
  | "Layout48Icon"
  | "Layout66Icon"
  | "Layout3333Icon"
  | "Layout84Icon"
  | "ListItemIcon"
  | "MultiLineIcon"
  | "MultiSelectIcon"
  | "NavbarIcon"
  | "NavItemIcon"
  | "NavSidebarIcon"
  | "NumberInputIcon"
  | "OrderedListIcon"
  | "PanelIcon"
  | "ParagraphIcon"
  | "PasswordInputIcon"
  | "PhoneInputIcon"
  | "PriceInputIcon"
  | "ProgressBarIcon"
  | "RadioButtonIcon"
  | "RowIcon"
  | "RowColumnIcon"
  | "SelectIcon"
  | "SubmitButtonIcon"
  | "TabGroupIcon"
  | "Table"
  | "TextareaIcon"
  | "TextInputIcon"
  | "TimePickerIcon"
  | "TitleIcon"
  | "UnorderedListIcon"
  | "UrlInputIcon";
```

#### category

The category among which the Prefab will appear in the Page Builder sidebar.

The order of the first 6 categories cannot be changed. Custom categories are ordered alphabetically:

1. `LAYOUT`
2. `CONTENT`
3. `DATA`
4. `TABLE`
5. `NAVIGATION`
6. `FORM`
7. ... Custom categories

In the following screenshot the category has been marked Betty red.

![A category name as it appears in the Page Builder sidebar.](https://github.com/bettyblocks/cli-wiki-images/raw/master/category_highlighted.png)

The category has the following type:

```typescript
type Category =
  CustomCategory
  | DefaultCategory

type CustomCategory = string;

type DefaultCategory =
  "LAYOUT"
  | "CONTENT"
  | "DATA"
  | "TABLE"
  | "NAVIGATION"
  | "FORM";
```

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

### Keys

The following keys are required:

#### name

Name of the Component. Has to correspond to the name of [one of the Components in the Component Set](#name-2).

The name has type `string`.

#### descendants

An array of nested Component Configurations.

The descendants have type `ComponentConfiguration[]`.

#### options

An array of Component Options. These represent the Options available within the Component. Read more about Component Options in the next section.

Options have type `Option[]`.

## Component Options

Component Options appear in the Page Builder sidebar when a Component has been selected on the canvas. Component Options are defined in the `options` of a Component Configuration. The following screenshot shows four Prefabs in the category `NAVIGATION` in the sidebar of the Page Builder.

![The options of the default data table.](https://github.com/bettyblocks/cli-wiki-images/raw/master/datatable_options.png)

### Type

```typescript
type Option = CustomOption | GenericOption | TextOption;

// Prefab: Component Configuration: Component Option: Custom Option

interface CustomOption {
  configuration?: CustomOptionConfiguration;
  key: string;
  label: string;
  type: "CUSTOM";
  value: any;
}

interface TextOption {
  configuration?: TextOptionConfiguration;
  key: string;
  label: string;
  type: "TEXT";
  value: string;
}

interface GenericOption {
  key: string;
  label: string;
  type: GenericOptionType;
  value: any;
}
```

### Keys

The following keys are required:

#### value

The default value of the Option.

The value has `any` type.

#### label

The label shown in the Page Builder sidebar once the Component is selected.

In the following screenshot option labels have been marked Betty red.

![Option labels as they appear in the Page Builder sidebar, marked Betty red.](https://github.com/bettyblocks/cli-wiki-images/raw/master/option_name_highlighted.png)

The label has type `string`.

#### key

The key referring to this Option inside a Component. For example, the value of the Option with key `titleText` will be available in a Betty Component as `options.titleText`.

The key has type `string`.

#### type

The type of the Option. The type of the Option will configure what data type the Option will accept and return. Applications can show a different interface based on this type.

The type is one of `"COLOR"`, `"CUSTOM"`, `"ENDPOINT"`, `"FILTER"`, `"FONT"`, `"MODEL"`, `"NUMBER"`, `"SIZE"`, `"SIZES"`, `"TEXT"`, and `"TOGGLE"`. The type determines the kind of input used for the Option inside the Page Builder.

#### Examples

`"TEXT"`:

```javascript
{
  key: "title",
  label: "Title",
  type: "TEXT",
  value: ""
}
```

![An example of a text option.](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/text_option.png)

`"COLOR"`:

```javascript
{
  key: "button_color",
  label: "Button color",
  type: "COLOR",
  value: ""
}
```

![An example of a color option.](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/color_option.png)

![An example of an expanded color option.](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/color_option_open.png)

`"ENDPOINT"`:

```javascript
{
  key: "link_to",
  label: "Link to",
  type: "Endpoint",
  value: ""
}
```

![An example of an endpoint option.](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/endpoint_option.png)

`"FILTER"`:

```javascript
{
  key: "filter",
  label: "Filter",
  type: "FILTER",
  value: ""
}
```

![An example of a filter option.](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/filter_option.png)

`"MODEL"`:

```javascript
{
  key: "model",
  label: "Model",
  type: "MODEL",
  value: ""
}
```

![An example of a model option.](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/model_option.png)

`"SIZE"`:

```javascript
{
  key: "thickness",
  label: "Thickness",
  type: "SIZE",
  value: "S"
}
```

![An example of a size option.](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/size_option.png)

## Component

A Component is a function returning a JavaScript object telling Betty Blocks how to render a part of your Page. A Component is always part of a Prefab.

### Type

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

### Example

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

### Keys

The following keys are required:

#### name

Name of the Component, used as a reference inside the structure of a Prefab. This name is also used to [reference the Component in a Component Configuration](#name-1).

The name has type `string`.

#### type

This sets the type of a Component. The type can be used in [the `allowedTypes` of other Components](#allowedtypes) to determine whether this type can be nested.

The type is a `string`.

#### allowedTypes

A list of types which the Component allows as children. See also [the `type` key](#type-2)

AllowedTypes has type `string[]`.

#### orientation

States whether the drop indicator in the Page Builder will be shown vertically or horizontally when the Component is dragged or moved on the canvas.

Orientation is of the following type:

```typescript
type Orientation = "HORIZONTAL" | "VERTICAL";
```

#### jsx

The template of the Component. See [Introducing JSX](https://reactjs.org/docs/introducing-jsx.html) and [JSX in depth](https://reactjs.org/docs/jsx-in-depth.html) to learn more about this templating language. Inside the JSX you can make use of Component Helpers.

Jsx has type `JSX.Element`.

#### styles

The styles scoped to the Component. See [CSS in JS](https://cssinjs.org/) to learn more about the framework.

Styles has type `B => Theme => Styles`.