# zie.lt for agents

REST, Agent Skills and remote MCP integrations for the German URL shortener from Internet ohne Grenzen, operated by shcv.it OÜ.

**Integration preview — public deployment pending verification.** These examples target `https://zie.lt`, not a sandbox. Once available, submitting a destination creates a persistent mapping. Never send confidential links. No account or API key is required. Anyone with the short link can retrieve its destination.

## Install the skill

Review [SKILL.md](skills/zie-lt/SKILL.md), then copy `skills/zie-lt/` to your client's skills directory, preserving the folder name. For example, from this checkout, if the destination does not already exist:

```sh
mkdir -p ~/.agents/skills
test ! -e ~/.agents/skills/zie-lt && cp -R skills/zie-lt ~/.agents/skills/
```

Restart or refresh your client. Ask it to shorten a public URL. The skill works through REST alone. Clients supporting the skills CLI can also use `npx skills add SHCV-it/zie.lt-agents --skill zie-lt` after reviewing the source and CLI.

## Choose an interface

- [OpenAPI 3.1](openapi.json) and examples: [curl](examples/curl.md), [Python](examples/python.md), [JavaScript](examples/javascript.md).
- [Streamable HTTP MCP](mcp/README.md) and [example configuration](mcp/client-config.json).
- [German developer guide](https://zie.lt/entwickler) and [privacy information](https://zie.lt/datenschutz).

Creation is limited to connecting IPs in Germany, Austria, Switzerland, Liechtenstein, Luxembourg and Malaysia. The region of a cloud runtime may differ from yours. IP geolocation by [DB-IP](https://db-ip.com/) (Country Lite, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). No geographic restriction on opening existing links or reporting abuse. Quotas apply across interfaces. Do not retry a write after an uncertain outcome.

MIT covers the integration files only. No service source, dataset or credentials are included. Contact: team@shcv.it.
