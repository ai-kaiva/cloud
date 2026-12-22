---
name: kaiva-cloud
description: Create a backend for the user's app with Kaiva Cloud: a Postgres database, sign-in for the app's users, file storage and a Data API. The app works on its own; when the user wants, Claude, ChatGPT, Cursor and any other AI client can also use the app's data through the backend's own MCP server. Works with no account (72 hours, claimable). Use when the user needs a backend or a Postgres database for an app, or mentions Kaiva Cloud. For a database or API the user already has, use https://kaiv.ai/bridge/SKILL.md instead.
---

# Kaiva Cloud setup

Kaiva Cloud gives an app a backend: a Postgres database, sign-in for its users, file storage and a
Data API. You create it with the `kaiva` CLI (`npx @kaiva/cli`) or one HTTP call. The app needs no
AI client. When the user also wants their AI client to use the app's data, step 4 connects it.

Already using `npx @kaiva/bridge`? It's the same CLI under its earlier name, and it keeps working.

If the user already has a database or an API and wants their AI client to use it, this is the wrong
skill: read https://kaiv.ai/bridge/SKILL.md and follow it.

If a command cannot reach the network (a cloud sandbox such as Codex cloud or Claude Code on the web),
ask the user to allow the domains `api.kaiv.ai` and `registry.npmjs.org`. If `npx` fails with
EPERM while writing npm's cache inside a sandbox, set `npm_config_cache` to a folder in the project
(`npm_config_cache=.npm-cache npx -y @kaiva/cli ...`, and keep that folder out of git), or ask the
user to allow it.

## 1. Sign in, or go without an account

Run `npx -y @kaiva/cli whoami`:

- Signed in: go to step 2. The backend is made in the user's workspace.
- Not signed in, but the user says they already have a Kaiva account: ask them to run
  `npx @kaiva/cli login` in their own terminal and approve the code in the browser, then go to
  step 2. Never ask them to paste a key into the chat.
- Not signed in otherwise: go to step 2 without an account. Do not ask the user to sign up first.

## 2. Create the backend

```bash
npx -y @kaiva/cli cloud create shop --json
```

Signed in, it is made in the user's workspace, and running it again with the same name reuses it;
it never makes a second one. Not signed in, it is made without an account for 72 hours (up to
100 MB), with a claim link. Run that only once: without an account, each run makes a new backend.

Either way the connection string goes to `DATABASE_URL` in `.env` (a new file only the user can
read, or one line added to an `.env` that has none); an `.env` that already has `DATABASE_URL` is
left as it is, and the string is only in the JSON. Never repeat the connection string or a key in
your reply.

The JSON has `connectionString` and `mcpUrl`. Without an account it also has
`pooledConnectionString` (for serverless platforms such as Vercel, Netlify and Cloudflare, where
each request opens a connection), `apiKey` (for this one backend), `claimUrl` and `expiresAt`.

The same over plain HTTP, with no account: `POST https://api.kaiv.ai/api/cloud/v1/projects` with
`{"name": "shop"}` and no credentials (`GET` the same address for what it returns and its limits).
Do not send credentials when creating a backend: the request takes only a name.

## 3. Create the tables

Create the tables from the project's code or migrations, with `DATABASE_URL`.

Then write the app's code. In JavaScript or TypeScript, use the client, `npm install @kaiva/cloud`:

```js
import { createClient } from '@kaiva/cloud';

const kaiva = createClient({
  data: process.env.KAIVA_DATA_URL,        // console: Data API, the address
  key: process.env.KAIVA_PUBLISHABLE_KEY,  // console: Data API, kcp_pub_... (safe in a page)
  auth: process.env.KAIVA_AUTH_URL,        // console: Authentication, the sign-in address
});

const { data, error } = await kaiva.from('todos').select('*').eq('done', false).limit(20);
```

- In front-end code, give these names the framework's public prefix (`NEXT_PUBLIC_`, `VITE_`).
- Every call returns `{ data, error }`; check `error`. `update` and `delete` need a filter.
- Sign-in: `kaiva.auth`. Files: `kaiva.files`, in server code only, with `filesKey` (`kcs_...`, a
  secret; never in a page). Every call is in `node_modules/@kaiva/cloud/README.md`: read it before
  writing sign-in or file code.
- Each table is closed to the Data API until the user opens it (console: Data API, Table rules).
- Server code can also use `DATABASE_URL` with any Postgres driver.

Done: the backend is complete and the app works. Tell the user, briefly:

- the backend's name, and that its connection string is in `.env`;
- **the `claimUrl`, when there is one, and what claiming does**: the backend moves into their
  workspace, its password changes (the `DATABASE_URL` you wrote stops working; they get a new one
  when they claim, and update `.env`), and your key stops working. Unclaimed, it is deleted after
  72 hours with everything in it, so keep nothing there the user would miss until they claim it;
- that sign-in for the app's users, file storage and the Data API are switched on in the Kaiva
  console (Cloud: Authentication, Storage, Data API) when the app needs them. Each gives a key; ask
  the user to put it in the project's `.env` themselves.

## 4. Optional: let the user's AI client use the data

Only when the user wants Claude, ChatGPT, Cursor or any other AI client to use the app's data. The
backend's MCP server gives each table tools that read its rows.

Signed in:

1. Run the create again. It turns the tables into tools at once:
   `npx -y @kaiva/cli cloud create shop --json`. Check `toolCount` in the JSON. If it is 0 and
   `database.toolsRead.message` is there, the tables were not read yet: do what it says, then run it again.
2. Add it to the client:
   `npx -y @kaiva/cli bridge install shop --client claude-code` (or `--client cursor`).

Without an account:

1. Turn the tables into tools at once:
   `curl -X POST https://api.kaiv.ai/api/cloud/v1/projects/tools/refresh -H "Authorization: Bearer <apiKey>"`.
2. Add it to the client. Claude Code:
   `claude mcp add --transport http <name> <mcpUrl> --header "Authorization: Bearer <apiKey>"`.
   Cursor (`~/.cursor/mcp.json`; add this entry, keep the others):
   `{ "mcpServers": { "<name>": { "url": "<mcpUrl>", "headers": { "Authorization": "Bearer <apiKey>" } } } }`.

A client usually needs restarting (Claude Code: `/mcp`) before it lists the new tools. AI clients
only read: changing rows stays off until the user switches it on for each table in the console
(Agent tools). Tell the user one question they can ask their AI client about their data.
