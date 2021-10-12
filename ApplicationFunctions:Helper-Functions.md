## Helper Functions
Functions are run within an ([Isolated-vm](https://www.npmjs.com/package/isolated-vm)) instance and will therefore have limited access to features you'd normally expect from within NodeJS (e.g.: http and filesystem access).

To still enable some of these functionalities, the runtime ships with a few global functions that we call 'Helper Functions'.

* [console.log](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Helper-functions#console.log) Print statements to the Application Logs. (Currently only available to internal developers)
* [fetch](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Helper-functions#fetch) Used to make HTTP(S) requests. Wrapper around [node-fetch](https://www.npmjs.com/package/node-fetch)
* [gql](https://github.com/bettyblocks/cli/wiki/ApplicationFunctions:Helper-functions#fetch) Send queries and mutations to the DataAPI

***
### console.log
Similar to how [loglevel](https://www.npmjs.com/package/loglevel) works. 
We support the following functions, which all accept a string as the message.:
* console.log
* console.debug
* console.info
* console.warn
* console.error

Where `log` is an alias for `debug`. The severity used to log will reflect the severity show in the Application Logs

Example:
```
const sayHello = async () => {
  console.log('Hello World!')
}

export default sayHello;
```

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

***
### gql