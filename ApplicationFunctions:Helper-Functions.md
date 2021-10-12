## Helper Functions
Functions are run within a sandboxed NodeJS-like environment (Runtime) and will therefore have limited access to features you'd normally expect from within NodeJS (e.g.: http and filesystem access). 

To still enable some of these functionalities, the Runtime ships with a few global functions that we call 'Helper Functions'.

* [console.log](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Helper-functions#console.log) Print statements to the application logs. (Currently only available to internal developers)
* [fetch](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Helper-functions#fetch) Used to make HTTP(S) requests. Wrapper around [node-fetch](https://www.npmjs.com/package/node-fetch)
* [gql](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Helper-functions#fetch) Send queries and mutations to the DataAPI

***
### console.log

***
### fetch

***
### gql