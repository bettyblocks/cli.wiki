## Function Definition

A Function Definition describes the input and output of your function.
It determines how the IDE renders the ActionStep that is based on the function. And it tells the IDE what values a no-coder can or must configure for the function to work properly.

Given an application `cli-wiki` and a function called `say-hello`, you can find the function definition in 
`cli-wiki/functions/say-hello/function.json`. See [new](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:CLI#bb-functions-new) on how to create a new function.

This Function Definition follows strict guidelines, based on the [JSON Schema](https://github.com/bettyblocks/json-schema).
The JSON Schema can be a bit intimidating at first sight, so we've added several examples below to help you get started.

***
## New
<details open>
  <summary>Example: New Function</summary>

  ```json
  {
    "name": "new-function",
    "description": "Description",
    "label": "New Function",
    "category": "Misc",
    "icon": "LightningIcon",
    "options": [],
    "yields": "NONE"
  }
  ```
</details>

***
## Input

<details>
  <summary>Example: Text, Number, Boolean, MultilineText, Select</summary>

  ```json
  {
    "name": "basic",
    "description": "Description",
    "label": "Basic",
    "category": "Misc",
    "icon": "LightningIcon",
    "options": [
      {
        "name": "firstName",
        "label": "Firstname",
        "meta": {
          "type": "Text"
        }
      },
      {
        "name": "age",
        "label": "Age",
        "meta": {
          "type": "Number"
        }
      },
      {
        "name": "active",
        "label": "Active",
        "meta": {
          "type": "Boolean"
        }
      },
      {
        "name": "bio",
        "label": "Bio",
        "meta": {
          "type": "MultilineText"
        }
      },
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
  <summary>Example: Record</summary>

  TODO
</details>

<details>
  <summary>Example: Collection</summary>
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