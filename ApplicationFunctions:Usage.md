## Usage

### Initialising a new project
New projects can be initialised with:
`bb functions init <your-app-identifier> --app`

Given an application `myapp.bettyblocks.com`, the identifier will by `myapp`.

Example:
```
$ bb functions init myapp --app

Initialized app functions project in /Users/bettyblocks/application-functions/myapp.
You can use "bb functions" to publish it:

    cd myapp
    bb functions publish
```

Each new project comes with one example function that can be found in `functions/say-hello/`.

### Creating a new function
You can create a new function from the root of your project with:
`bb functions new <function name>`

Example:
```
$ bb functions new say-goodbye
functions/say-goodbye created
```

This will create two new files
* `myapp/functions/say-goodbye/function.json`
* `myapp/functions/say-goodbye/index.js`

The `function.json` describes the function following the [JSON Schema](https://github.com/bettyblocks/json-schema).
While the `index.js` implements the actual function [Examples](https://github.com/bettyblocks/native-functions/tree/master/functions)

### Validating your function.json
You can validate the function.json of your function with:
`bb functions validate <function name>`

Example:
```
$ bb functions validate say-goodbye
✔ Validate: sayGoodbye
```

It is also possible to validate all the functions in your project by omitting the function name.
Example:
```
bb functions validate
✔ Validate: sayGoodbye
✔ Validate: sayHello
```

### Publishing your functions