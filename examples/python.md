# Python 3

After launch, this creates a persistent link. Use a public destination only.

```python
import http.client, json, re

conn = http.client.HTTPSConnection('zie.lt', timeout=15)
conn.request('POST', '/api/v1/links', json.dumps({'url': 'https://example.org/event'}),
             {'Content-Type': 'application/json'})
response = conn.getresponse()
if response.status != 201:
    raise RuntimeError(response.status)
link = json.load(response)['shortUrl']
if not re.fullmatch(r'https://zie\.lt/[0-9][a-z0-9]{7}', link):
    raise ValueError('Unexpected response')
print(link)
```
