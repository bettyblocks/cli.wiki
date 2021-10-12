## Helper Functions
Functions are run within an ([Isolated-vm](https://www.npmjs.com/package/isolated-vm)) instance and will therefore have limited access to features you'd normally expect from within NodeJS (e.g.: http and filesystem access).

To still enable some of these functionalities, the runtime ships with a few global functions that we call 'Helper Functions'.

* [console.log](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Logging) Print statements to the Application Logs. (Currently only available to internal developers)
* [fetch](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Helper-functions#fetch) Used to make HTTP(S) requests. Wrapper around [node-fetch](https://www.npmjs.com/package/node-fetch)
* [gql](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Helper-functions#fetch) Send queries and mutations to the DataAPI

***
### fetch
A wrapper around [node-fetch](https://www.npmjs.com/package/node-fetch).

Example:
```
const sendRequest = async () => {
  const response = await fetch('https://example.com');
  const text = await response.text();
  return {as: text}
}

export default sendRequest;
```