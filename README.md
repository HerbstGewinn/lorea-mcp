# Lorea

Remote MCP connector for [Lorea](https://www.lorea.app), an AI study platform.

Signed-in students can search, list, and read their own courses, summaries, flashcards, quizzes, and uploaded notes. The connector is read-only. It does not create videos or songs, and it cannot see anyone else's library.

- Endpoint: `https://auth.lorea.app/functions/v1/mcp`
- Transport: Streamable HTTP
- Auth: OAuth 2.0 with dynamic client registration
- Docs: https://create.lorea.app/connect/claude
- Official registry name: `app.lorea/lorea`

```json
{ "mcpServers": { "lorea": { "url": "https://auth.lorea.app/functions/v1/mcp" } } }
```

## Tools

- `search_my_material` finds items in the signed-in person's library
- `list_my_material` lists what they have, newest first
- `read_my_material` returns the text of one item

This repository is the public listing. The connector itself is hosted by Lorea.
