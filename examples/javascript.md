# JavaScript (Node.js 22+, ES module)

After launch, this creates a persistent link. Use a public destination only.

```js
const response = await fetch('https://zie.lt/api/v1/links', {
  method: 'POST', redirect: 'error', signal: AbortSignal.timeout(15000),
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({url: 'https://example.org/event'})
});
if (response.status !== 201) throw new Error(`HTTP ${response.status}`);
const {shortUrl} = await response.json();
if (!/^https:\/\/zie\.lt\/[0-9][a-z0-9]{7}$/.test(shortUrl)) throw new Error('Unexpected response');
console.log(shortUrl);
```
