## Logging

To log statements to your Application Logs, you can use the `console` object that has a function for corresponding severities.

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