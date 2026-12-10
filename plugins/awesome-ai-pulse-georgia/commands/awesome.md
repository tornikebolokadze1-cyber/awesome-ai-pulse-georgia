---
description: Search the AI Pulse Georgia collection of curated AI repos
argument-hint: <what you need, e.g. "rag memory" or "browser automation">
---

Search the AI Pulse Georgia collection for: $ARGUMENTS

Use the `aipulsegeorgia` MCP tools and follow the `find-ai-tools` skill.

- If the request above is empty, call `list_categories` and show the categories with their repo counts, then ask what the user is looking for.
- Otherwise call `search_repos` with the request as the query (`limit` 8). If it returns nothing, retry once with simpler keywords.
- Show the results as a short table: repo name linked to GitHub, stars, and one line on why it fits.
- Answer in the language the request is written in. For Georgian, pass `lang: "ka"`.
