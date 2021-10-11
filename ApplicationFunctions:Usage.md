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

### Validating your function

### Publishing your functions