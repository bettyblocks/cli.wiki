## HTTP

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