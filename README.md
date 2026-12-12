# Offday Places: MCP server

A public, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for [Offday](https://places.offday.io),
a free travel guide to places worth visiting: sights, museums, churches, castles, parks, beaches and viewpoints, town by
town, built from open data. It lets AI assistants such as Claude and ChatGPT look places up and cite their pages.

- **Server URL:** `https://places.offday.io/mcp` (Streamable HTTP, no sign-in)
- **Official MCP Registry:** [`io.offday/places`](https://registry.modelcontextprotocol.io/v0/servers?search=io.offday/places)
- **Server card:** <https://places.offday.io/mcp/server-card>
- **Documentation:** <https://places.offday.io/developers>

This repository holds the server's public description ([`server.json`](server.json), as published in the MCP Registry)
and this documentation. The server itself runs at places.offday.io.

## Connect

- **Claude:** Settings → Connectors → Add custom connector, then paste `https://places.offday.io/mcp`.
- **ChatGPT:** on chatgpt.com/plugins, choose Add custom MCP server, paste the URL and pick no authentication.
- **Claude Code:** `claude mcp add --transport http offday-places https://places.offday.io/mcp`
- **Other clients:** any MCP client that speaks Streamable HTTP.

## Tools

All five only read published data: nothing is ever written, and every place comes with its Offday page URL.

| Tool | What it does |
|---|---|
| `search_places` | Find places by name, in any language Wikidata knows them in, optionally in one country or town and of one kind (sights, culture, nature, beaches, food, family, transport). The best-known matches come first. |
| `get_place` | Everything Offday publishes about one place: what it is, where, its description, opening hours, website and other practical facts, up to three openly licensed photos with their credits, the areas it is in and the sources of its data. |
| `places_near` | Places within 5 km of a point, nearest or best first, optionally of one kind. |
| `top_places` | The best places in a country or town, optionally of one kind. |
| `list_areas` | Countries, and the towns and districts inside one, to browse the guide. |

Names, text and page links come in English, Spanish, French, German, Italian or Dutch (`language`: `en`, `es`, `fr`,
`de`, `it`, `nl`).

## Try asking

- "What are the must-see sights in Barcelona? Give me links."
- "Is the Alhambra in Granada open on Mondays, and how do I visit it?"
- "I'm at the Eiffel Tower: what else is worth seeing within a 15-minute walk?"
- "Find beaches near Málaga that are good for families."
- "Which countries does Offday cover, and what are the top castles in Germany?"

## Limits

- Up to 20 places (100 areas) per call, 5 km at most around a point.
- 60 calls a minute per client; Claude's and ChatGPT's own servers share a larger allowance.
- A call that takes longer than 3 seconds stops with a message asking for a narrower question.

## Using the data

Place data comes from OpenStreetMap (ODbL), Wikidata (CC0) and other open sources; every answer says so. Please link to
the place's Offday page when you use it. The server only hands out photos under open licences (public domain, CC0,
CC BY, CC BY-SA): show each with its author and licence.

## Privacy and support

The server needs no account and stores nothing about the questions it answers. Offday's web server keeps an access log
with the caller's IP address for a week: see the [privacy policy](https://places.offday.io/privacy). Use of the server
follows the [terms of use](https://places.offday.io/terms). Questions, wrong data or problems: info@places.offday.io
([contact](https://places.offday.io/contact)).
