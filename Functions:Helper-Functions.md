## Helper Functions
Functions are run within an ([Isolated-vm](https://www.npmjs.com/package/isolated-vm)) instance and will therefore have limited access to features you'd normally expect from within NodeJS (e.g.: http and filesystem access).

To still enable some of these functionalities, the runtime ships with a few global functions that we call 'Helper Functions'.

## Connecting to the DataAPI
* [gql](https://github.com/bettyblocks/cli/wiki/Functions:DataAPI) Send queries and mutations to the DataAPI

## Generate Docx files
* [generateDocx](https://github.com/bettyblocks/cli/wiki/Functions:generateDocx) Generate Docx files based on a template

## HTTP(S) Requests
* [fetch](https://github.com/bettyblocks/cli/wiki/Functions:HTTP) Used to make HTTP(S) requests. Wrapper around [node-fetch](https://www.npmjs.com/package/node-fetch)

## Logging
* [console.log](https://github.com/bettyblocks/cli/wiki/Functions:Logging) Print statements to the Application Logs. (Currently only available to internal developers)

## Running actions
* [runAction](https://github.com/bettyblocks/cli/wiki/Functions:runAction) Running (sub) actions

## Sending emails
* [smtp](https://github.com/bettyblocks/cli/wiki/Functions:SMTP) Sending emails

## SQL
* [SQL](https://github.com/bettyblocks/cli/wiki/Functions:SQL) Send raw SQL queries to external databases

## Storing files
* [storeFile](https://github.com/bettyblocks/cli/wiki/Functions:storeFile) Store files in the asset store

## Parse data
* [parseData](https://github.com/bettyblocks/cli/wiki/Functions:parseData) Parse different data formats
