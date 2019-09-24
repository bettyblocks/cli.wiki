Component Options appear in the Page Builder sidebar when a Component has been selected on the canvas. Component Options are defined in the `options` of a Component Configuration. The following screenshot shows four Prefabs in the category `NAVIGATION` in the sidebar of the Page Builder.

![The options of the default data table.](https://github.com/bettyblocks/cli-wiki-images/raw/master/datatable_options.png)

## Type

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

## Keys

The following keys are required:

### value

The default value of the Option.

The value has `any` type.

### label

The label shown in the Page Builder sidebar once the Component is selected.

In the following screenshot option labels have been marked Betty red.

![Option labels as they appear in the Page Builder sidebar, marked Betty red.](https://github.com/bettyblocks/cli-wiki-images/raw/master/option_name_highlighted.png)

The label has type `string`.

### key

The key referring to this Option inside a Component. For example, the value of the Option with key `titleText` will be available in a Betty Component as `options.titleText`.

The key has type `string`.

### type

The type of the Option. The type of the Option will configure what data type the Option will accept and return. Applications can show a different interface based on this type.

The type is one of `"COLOR"`, `"CUSTOM"`, `"ENDPOINT"`, `"FILTER"`, `"FONT"`, `"MODEL"`, `"NUMBER"`, `"SIZE"`, `"SIZES"`, `"TEXT"`, and `"TOGGLE"`. The type determines the kind of input used for the Option inside the Page Builder.

### Examples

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