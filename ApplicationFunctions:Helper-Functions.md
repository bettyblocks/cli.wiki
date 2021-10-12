## Helper Functions
Functions are run within a sandboxed NodeJS-like environment (Runtime) and will therefore have limited access to features you'd normally expect from within NodeJS (e.g.: http and filesystem access). 

To still enable some of these functionalities, the Runtime ships with a few global functions that we call 'Helper Functions'.

* [https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Helper-functions#console.log](console.log) Log statements when your function is run. Currently only available to internal developers
* [https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Helper-functions#fetch](fetch) A function used to make HTTP(S) requests. Wrapper around [node-fetch](https://www.npmjs.com/package/node-fetch)
* gql

***
### console.log

***
### fetch

***
### gql