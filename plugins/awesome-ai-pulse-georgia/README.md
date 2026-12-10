# Awesome AI Pulse Georgia — Claude Code plugin

AI Pulse Georgia-ს კურირებული AI რეპოების კოლექცია პირდაპირ Claude Code-ის შიგნით. ჰკითხე Claude-ს, რომელი ინსტრუმენტი გამოიყენო კონკრეტული ამოცანისთვის, და ის რჩევას კოლექციიდან შეარჩევს — GitHub-ის ბმულით, ვარსკვლავებით და ქართული აღწერით.

## ინსტალაცია

Claude Code-ში ჩაწერე ეს ორი ბრძანება:

```
/plugin marketplace add tornikebolokadze1-cyber/awesome-ai-pulse-georgia
/plugin install awesome-ai-pulse-georgia@ai-pulse-georgia
```

საჭიროა Node.js 20 ან უფრო ახალი, რადგან პლაგინი MCP server-ს `npx`-ით უშვებს.

## რა შედის

- **MCP server** `aipulsegeorgia` — თავისით ერთვება, კონფიგურაციის ფაილის ხელით რედაქტირება აღარ გჭირდება.
- **Skill** `find-ai-tools` — Claude-ი თვითონ მიმართავს კოლექციას, როცა ინსტრუმენტის რჩევას სთხოვ.
- **ბრძანება** `/awesome` — პირდაპირი ძებნა, მაგალითად `/awesome rag memory`.

კოლექციის მონაცემები მოდის npm-ზე გამოქვეყნებული [`@aipulsegeorgia/mcp-server`](https://www.npmjs.com/package/@aipulsegeorgia/mcp-server) პაკეტიდან, ამიტომ პლაგინი იმ ვერსიას აჩვენებს, რომელიც ბოლოს გამოქვეყნდა.

## English

The AI Pulse Georgia collection of curated AI repos, inside Claude Code. Install it with the two commands above (Node.js 20+ required), then ask Claude which tool to use for a task, or run `/awesome <query>`. The plugin bundles the `aipulsegeorgia` MCP server, a `find-ai-tools` skill and the `/awesome` command. Data comes from the latest published version of the `@aipulsegeorgia/mcp-server` npm package.
