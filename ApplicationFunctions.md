## Introduction

ApplicationFunctions are functions that can then be published to the Actions IDE so that they can be used as Steps in Actions. 
We currently only support functions written in Javascript.

Functions can be initialised, validated and published using the `bb functions` namespace of the CLI.

Each Application Function consists of two parts. 
1) The [implementation](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:FunctionDefinitions) of the function itself, written in Javascript
2) The [function definition](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:FunctionDefinitions), describing the workings in a JSON format following a predefined [JSON Schema](https://github.com/bettyblocks/json-schema)

This wiki contains information on how to create new functions, validate and then publish them.

## Additional links
* [JSON Schema](https://github.com/bettyblocks/json-schema) This is the schema that functions should adhere to
* [NativeFunctions](https://github.com/bettyblocks/native-functions) 
  All of the functions that come prepackaged with each Application. Use these as examples to build your own functions.