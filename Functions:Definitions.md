## Function Definition

A Function Definition describes the input and output of your function.
It determines how the IDE renders the ActionStep that is based on the function. And it tells the IDE what values a no-coder can or must configure for the function to work properly.

Given an application `cli-wiki` and a function called `say-hello`, you can find the function definition in 
`cli-wiki/functions/say-hello/function.json`. See [new](https://github.com/bettyblocks/cli/wiki/Functions:CLI#bb-functions-new) on how to create a new function.

This Function Definition follows strict guidelines, based on the [JSON Schema](https://github.com/bettyblocks/json-schema).
The JSON Schema can be a bit intimidating at first sight, so we've added several examples below to help you get started.

***
## New
<details open>
  <summary>Example: New Function</summary>

  `cli-wiki/functions/exampleFunction/function.json`:
  ```json
  {
    "name": "exampleFunction",
    "description": "Description",
    "label": "Example Function",
    "category": "Misc",
    "icon": "LightningIcon",
    "options": [],
    "yields": "NONE"
  }
  ```

  `cli-wiki/functions/exampleFunction/index.js`:
  ```javascript
  const exampleFunction = async () => {
    // Your implementation
  }

  export default exampleFunction;
  ```
</details>

***
## Input

<details>
  <summary>Example: Text</summary>

  `cli-wiki/functions/exampleFunction/function.json`:
  ```json
  {
    "name": "exampleFunction",
    "description": "Description",
    "label": "Example Function",
    "category": "Misc",
    "icon": "LightningIcon",
    "options": [
      {
        "name": "firstName",
        "label": "Firstname",
        "meta": {
          "type": "Text"
        }
      }
    ],
    "yields": "NONE"
  }
  ```

  `cli-wiki/functions/exampleFunction/index.js`:
  ```javascript
  const exampleFunction = async ({firstName}) => {
    // firstName === "Betty"
  }
  
  export default exampleFunction;
  ```
</details>

<details>
  <summary>Example: Select</summary>

  ```json
  {
    "name": "exampleFunction",
    "description": "Description",
    "label": "Example Function",
    "category": "Misc",
    "icon": "LightningIcon",
    "options": [
      {
        "name": "language",
        "label": "Language",
        "meta": {
          "type": "Select",
          "values": [
            {"label": "Dutch", "value": "NL"},
            {"label": "English", "value": "EN"},
            {"label": "German", "value": "DE"}
          ]
        }
      }
    ],
    "yields": "NONE"
  }
  ```
</details>

<details>
  <summary>Example: Model</summary>

  TODO
</details>

<details>
  <summary>Example: Record</summary>

  TODO
</details>

<details>
  <summary>Example: PropertyMap</summary>

  TODO
</details>

***
## Output
<details>
  <summary>Example: Text</summary>

  TODO
</details>

<details>
  <summary>Example: Record</summary>

  TODO
</details>

***
## Validations
<details>
  <summary>Example: Text</summary>

  TODO
</details>

***
## Yields
<details>
  <summary>Example: None</summary>

  TODO
</details>

<details>
  <summary>Example: One</summary>

  TODO
</details>

<details>
  <summary>Example: All</summary>

  TODO
</details>