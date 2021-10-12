## Helper Functions
Functions are run within an ([Isolated-vm](https://www.npmjs.com/package/isolated-vm)) instance and will therefore have limited access to features you'd normally expect from within NodeJS (e.g.: http and filesystem access).

To still enable some of these functionalities, the runtime ships with a few global functions that we call 'Helper Functions'.

## Logging
* [console.log](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Logging) Print statements to the Application Logs. (Currently 

## HTTP(S) Requests
only available to internal developers)
* [fetch](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Helper-functions#fetch) Used to make HTTP(S) requests. Wrapper around [node-fetch](https://www.npmjs.com/package/node-fetch)

## Connecting to the DataAPI
* [gql](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Helper-functions#fetch) Send queries and mutations to the DataAPI