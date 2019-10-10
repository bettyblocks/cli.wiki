# Component Options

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

The type is one of Text, Number, Toggle, Color, Font, Size, Sizes, Endpoint, Model, Property, Properties, Filter, Variable or Custom. The type determines the kind of input used for the Option inside the Page Builder.

### Examples

### Setup option style helper

```javascript
const style = new B.Styling(theme);
console.log(size, style.getSpacing(size)); // M 0.5rem
console.log(color, style.getColor(color)); // Primary rgba(63, 81, 181, 1)
console.log(font, style.getFontFamily(font)); // Title3 Roboto, sans-serif
```

```javascript
(() => ({
  name: "Custom",
  icon: "CustomIcon",
  type: "CUSTOM",
  category: "CUSTOM",
  orientation: "HORIZONTAL",
  allowedTypes: [],
  jsx: (() => {
    return <section className={classes.root}>{options.content}</section>;
  })(),
  styles: B => theme => {
    const style = new B.Styling(theme);
    return {
      root: {
        color: ({ options: { color } }) => style.getColor(color)
      }
    };
  }
}))();
```

#### Text

![Text option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/text.jpg)

```javascript
{
  type: 'TEXT',
  label: 'Title',
  key: 'title',
  value: 'Type your title here...'
}
```

Type: `string`

Output: `'Type your title here...'`

#### Multiline

![Multiline option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/multiline.jpg)

```javascript
{
  type: 'TEXT',
  label: 'Content',
  key: 'content',
  value: 'Type your content here...',
  configuration: {
    as: 'MULTILINE'
  }
}
```

Type: `string`

Output: `'Type your content here...'`

#### Number

![Number option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/number.jpg)

```javascript
{
  type: 'NUMBER',
  label: 'Amount',
  key: 'amount',
  value: 27
}
```

Type: `number`

Output: `27`

#### Toggle

![Toggle option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/toggle.jpg)

```javascript
{
  type: 'TOGGLE',
  label: 'Active',
  key: 'active',
  value: true
}
```

Type: `boolean`

Output: `true`

#### Color

![Color option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/color.jpg)

```javascript
{
  type: 'COLOR',
  label: 'Color',
  key: 'color',
  value: 'Primary'
}
```

Type: `string`

Output: `Primary`

Values:

```javascript
enum Style {
  White,
  Light,
  Medium,
  Dark,
  Black,
  Primary,
  Secondary,
  Success,
  Info,
  Warning,
  Danger,
  Accent1,
  Accent2,
  Accent3
}
```

Helper:

```javascript
{
  color: ({ options: { color } }) => style.getColor(color),
}
```

#### Font

![Font option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/font.jpg)

```javascript
{
  type: 'FONT',
  label: 'Font',
  key: 'font',
  value: 'Title3'
}
```

Type: `string`

Output: `'Title3'`

Values:

```javascript
enum Font {
  Title1,
  Title2,
  Title3,
  Title4,
  Title5,
  Title6,
  Body1,
  Body2
}
```

Helpers:

```javascript
{
  fontFamily: ({ options: { font } }) => style.getFontFamily(font),
  fontSize: ({ options: { font } }) => style.getFontSize(font),
  textTransform: ({ options: { font } }) => style.getTextTransform(font),
  letterSpacing: ({ options: { font } }) => style.getLetterSpacing(font),
  [`@media ${B.mediaMinWidth(480)}`]: {
    fontSize: ({ options: { font } }) =>
      style.getFontSize(font, 'Mobile')
  },
  [`@media ${B.mediaMinWidth(768)}`]: {
    fontSize: ({ options: { font } }) =>
      style.getFontSize(font, 'Portrait')
  },
  [`@media ${B.mediaMinWidth(1024)}`]: {
    fontSize: ({ options: { font } }) =>
      style.getFontSize(font, 'Landscape')
  },
  [`@media ${B.mediaMinWidth(1200)}`]: {
    fontSize: ({ options: { font } }) =>
      style.getFontSize(font, 'Desktop')
  }
}
```

#### Size

![Size option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/size.jpg)

```javascript
{
  type: 'SIZE',
  label: 'Size',
  key: 'size',
  value: 'M'
}
```

Type: `string`

Output: `'M'`

Values:

```javascript
enum Magnitude {
  XS,
  S,
  M,
  L,
  XL
}
```

Helper:

```javascript
{
  marginTop: ({ options: { size } }) => style.getSpacing(size),
}
```

#### Sizes

![Sizes option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/sizes.jpg)

```javascript
{
  type: 'SIZES',
  label: 'Margin',
  key: 'margin',
  value: ['M', 'M', 'M', 'M']
}
```

Type: `Array<string>`

Output: `['M', 'M', 'M', 'M']`

Helper:

```javascript
const convertSizes = sizes =>
  sizes.map(size => style.getSpacing(size)).join(" ");
```

```javascript
{
  margin: ({ options: { margin } }) => convertSizes(margin),
}
```

#### Unit

![Unit option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/unit.jpg)

```javascript
{
  type: 'SIZE',
  label: 'Width',
  key: 'width',
  value: '100%',
  configuration: {
    as: 'UNIT'
  }
}
```

Type: `string`

Output: `'100%'`

Helper:

```javascript
  {
    width: ({ options: { width } }) => style.getSpacing(width),
  }
```

#### Endpoint

![Endpoint option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/endpoint.jpg)

```javascript
{
  type: 'ENDPOINT',
  label: 'Enpoint',
  key: 'endpoint',
  value: ''
}
```

Type: `string`

Output: `'381489cd23174a5d80dfc620628d68fc'`

Value: `type id = string`

#### Model

![Model option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/model.jpg)

```javascript
{
  type: 'MODEL',
  label: 'Model',
  key: 'model',
  value: ''
}
```

Type: `string`

Output: `'917e332a484249348d2dabadfc1506bf'`

Value: `type id = string`

#### Property

![Property option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/property.jpg)

```javascript
{
  type: 'PROPERTY',
  label: 'Property',
  key: 'property',
  value: '',
  configuration: {
    dependsOn: 'model'
  }
}
```

Type: `string`

Output: `'76c42fd76fa74227af392bdd6c7906e5'`

Value: `type id = string`

#### Properties

![Properties option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/properties.jpg)

```javascript
{
  type: 'PROPERTIES',
  label: 'Properties',
  key: 'properties',
  value: [],
  configuration: {
    dependsOn: 'model'
  }
}
```

Type: `Array<string>`

Output: `'76c42fd76fa74227af392bdd6c7906e5'`

Value: `type id = string`

#### Filter

![Filter option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/filter.jpg)

```javascript
{
  type: 'FILTER',
  label: 'Filter',
  key: 'filter',
  value: ['', 'eq', ''],
  configuration: {
    dependsOn: 'model'
  }
}
```

Type: `[id, string, string]`

Output: `['097941e0b9894decb9e19f0e336632b9', 'eq', 'green']`

Value: `type id = string`

#### Variable

![Variable option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/variable.jpg)

```javascript
{
  type: 'VARIABLE',
  label: 'Variable',
  key: 'variable',
  value: ['Some text...'],
  configuration: {
    dependsOn: 'model'
  }
}
```

Type: `Array<Variable|string>`

Output: `['Prefix text', { type: 'PROPERTY', id: '3b23a74b4fdf47d090ec2fb5d7128c76' }, 'Postfix text']`

Value:

```javascript
interface Variable {
  type: string;
  id: string;
}
```

#### Custom Dropdown

![Custom dropdown option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/custom-dropdown.jpg)

```javascript
{
  type: 'CUSTOM',
  label: 'Align',
  key: 'align',
  value: 'left',
  configuration: {
    as: 'DROPDOWN',
    dataType: 'string',
    allowedInput: [
      {
        name: 'Left',
        value: 'left'
      },
      {
        name: 'Center',
        value: 'center'
      },
      {
        name: 'Right',
        value: 'right'
      }
    ]
  }
}
```

Type: `string`

Output: `'left'`;

#### Custom Buttongroup

![Custom buttongroup option](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/options/custom-buttongroup.jpg)

```javascript
{
  type: 'CUSTOM',
  label: 'Currency',
  key: 'currency',
  value: '€',
  configuration: {
    as: 'BUTTONGROUP',
    dataType: 'string',
    allowedInput: [
      {
        name: 'Euro',
        value: '€'
      },
      {
        name: 'Pound',
        value: '£'
      },
      {
        name: 'Dollar',
        value: '$'
      }
    ]
  }
}
```

Type: `string`

Output: `'€'`;
