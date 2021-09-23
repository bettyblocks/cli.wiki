# Using style names & overwrites
Currently you're able to style your components using the style tab within Betty Blocks. But sometimes you want a prefab to have certain styling the moment it is dropped on the page without the no-coder having to change this themselves. In this case you could use style names & overwrites.

## Types of styling
There are 2 ways styles can be defined within a prefab, you can either refer to a style name that exists within your betty application, or use style overwrites.

### Referring to an existing style with style name
When a prefab is dropped that contains a style name, the IDE will check to see if a style with this name exists in the application. If that is the case, this style will be selected by default, and applied directly to the dropped component.
```javascript
style: {
  name: 'outline'
}
```

### Styling with style overwrites
Style overwrites give you more flexibility, you can specify exact overwrites that this style should have.
```javascript
style: {
  overwrite: {
    textDecoration: 'underline'
  }
}
```
This change will have the underline option set by default.

## Combining style names & overwrites
You are also able to use names and overwrites together. This way you can use an existing style like `outlined`, and have overwritten styles above it.
```javascript
style: {
  name: 'outline',
  overwrite: {
    textDecoration: 'underline'
  }
}
```
## Limitations
Currently the style editor is limited to the Button component

## Supported components
### Button - Overwrite Options

#### backgroundColor
Accepts an object with two required properties:
- *type: 'STATIC' | 'THEME_COLOR'*
- *value: string*
```javascript
overwrite: {
  backgroundColor: {
   type: 'STATIC',
   value: 'red
  }
}
```
If 'THEME_COLOR' is provided as type, the 'value' has to point to an existing key on the theme colors.

#### borderColor
Accepts an object with two required properties:
- *type: 'STATIC' | 'THEME_COLOR'*
- *value: string*
```javascript
overwrite: {
  borderColor: {
   type: 'STATIC',
   value: 'red
  }
}
```
If 'THEME_COLOR' is provided as type, the 'value' has to point to an existing key on the theme colors.

#### borderRadius
Accepts an array with maximum one required element which can be any 'rem' value:
- *string[]*
```javascript
overwrite: {
  borderRadius: ['0.125rem']
}
```

#### borderStyle
Accepts a string:
- *string*
```javascript
overwrite: {
  borderStyle: 'solid'
}
```