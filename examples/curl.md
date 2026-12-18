# curl

After launch, this creates a real short link. Use a public destination only. Do not add `-L` when inspecting a code.

```sh
curl --fail-with-body --max-time 15 --json '{"url":"https://example.org/event"}' https://zie.lt/api/v1/links
```

Copy the eight-character code from `shortUrl` into `CODE` before running:

```sh
curl -I "https://zie.lt/${CODE:?}"
curl --fail --no-clobber -o kurzlink.png "https://zie.lt/qr/${CODE:?}"
```
