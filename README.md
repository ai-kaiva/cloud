# Kaiva Cloud

Kaiva Cloud gives your app a managed Postgres database with its own file storage, a Data API and sign-in for your
app's users. Every database also has its own MCP server, so Claude, ChatGPT, Cursor and any other AI client can use
its tables. Your AI agent can create one with one command, with no account.

```bash
npx @kaiva/cli cloud create my-app
```

To give your coding agent (Claude Code, Codex, Cursor and others) the setup steps, install the skill:

```bash
npx skills add ai-kaiva/cloud
```

| Each database comes with | What it is |
|---|---|
| Postgres | A managed Postgres database. Your app connects with its connection string. |
| File storage | Its own storage for your app's files, reached through links that expire. |
| Data API | An HTTPS address for its tables, called with a publishable key. |
| Sign-in | A code by email, Google or GitHub for the people who use your app. |
| MCP server | Its tables as tools for Claude, ChatGPT, Cursor and any other AI client. |

Databases and their files are stored in the EU. Website docs: [kaiv.ai/cloud/docs](https://kaiv.ai/cloud/docs).

## Contents

- [Create a database](#create-a-database)
- [Connect your app](#connect-your-app)
- [Create your tables](#create-your-tables)
- [Manage databases from the command line](#manage-databases-from-the-command-line)
- [Data API: read and write your tables over HTTPS](#data-api-read-and-write-your-tables-over-https)
- [Sign-in for your app's users](#sign-in-for-your-apps-users)
- [File storage](#file-storage)
- [An MCP server for every database](#an-mcp-server-for-every-database)
- [Restore, deletion protection and recovery](#restore-deletion-protection-and-recovery)
- [FAQ](#faq)

## Create a database

### With the CLI

```bash
npx @kaiva/cli cloud create my-app --json
```

It waits until the database and its MCP server are ready (up to 3 minutes; `--no-wait` returns at once). The
connection string goes to `DATABASE_URL` in `.env`: a new file only you can read, or one line added to an `.env`
that has none. An `.env` that already has `DATABASE_URL` is left as it is, and the string is printed once instead.
`--env <path>` uses another file; `--no-env` prints the string once and writes nothing.

The JSON has `connectionString` and `mcpUrl`. Without an account it also has `pooledConnectionString`, `apiKey`
(for this one database), `claimUrl` and `expiresAt`.

**Signed in** (`npx @kaiva/cli login`), the database is made in your workspace, and running the same command again
with the same name reuses it; it never makes a second one.

**Not signed in**, it is made without an account for 72 hours (up to 100 MB), with a claim link. Run it only once:
without an account, each run makes a new database.

### Over HTTP, with no account

```bash
curl -X POST https://api.kaiv.ai/api/cloud/v1/projects \
  -H "Content-Type: application/json" \
  -d '{"name": "my-app"}'
```

The request takes only a name; send no credentials. `GET https://api.kaiv.ai/api/cloud/v1/projects` describes what it
returns and its limits.

### In the console

Sign in at [app.kaiv.ai](https://app.kaiv.ai), open Databases and choose New database. Give it a name of up to 60
characters and choose Create. Owners, admins and editors of a workspace can create databases.

### Claim a database made without an account

Open the `claimUrl`. Claiming moves the database into your workspace and changes its password: the `DATABASE_URL`
written before stops working, you get a new one when you claim, and you update `.env`. The `apiKey` stops working too.
Unclaimed, the database is deleted after 72 hours with everything in it.

## Connect your app

Put the connection string in your project's `.env` as `DATABASE_URL`, and keep `.env` out of your repository.

```bash
DATABASE_URL="postgresql://..."
```

```js
import pg from 'pg';

const db = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
});

const { rows } = await db.query('SELECT now()');
```

| Connection string | For |
|---|---|
| Direct | Servers, migrations and psql |
| Pooled | Serverless platforms such as Vercel, Netlify and Cloudflare, where each request opens a connection |

Both are shown once: when the database is made and when its password is rotated. The database's Overview tab in the
console shows how to connect from Python, psql and Prisma too.

**Lost the connection string?** Rotate the password. The new string is shown once, and apps using the old one stop
connecting until they get the new one:

```bash
npx @kaiva/cli cloud rotate my-app
```

## Create your tables

Create tables from your app, with your ORM's migrations, or with `CREATE TABLE`. Owners and admins can also run SQL on
the database's SQL tab in the console.

```sql
create table todos (
  id bigint generated always as identity primary key,
  task text not null,
  done boolean not null default false
);
```

The SQL tab runs with the database owner's rights, as one transaction: if a statement fails, its changes are not
saved. The Tables tab shows each table's rows and columns, read-only, as AI clients see them.

## Manage databases from the command line

```bash
npx @kaiva/cli cloud create <name>     # a new database and its MCP server
npx @kaiva/cli cloud list              # your databases: state, tools and MCP address, and deleted ones you can recover
npx @kaiva/cli cloud rotate <name>     # a new connection string, printed once; no file is changed
npx @kaiva/cli cloud delete <name>     # delete a database and its MCP server; recoverable for 7 days
npx @kaiva/cli cloud recover <name>    # bring a deleted database back within 7 days
```

`delete` asks you to type the database's name (unless `--yes`), then for a code: the 6-digit code from your
authenticator app, or one emailed to you. In a script, pass it with `--code <code>`. `--json` prints one JSON result
for `create`, `list`, `rotate`, `delete` and `recover`. Install it once with `npm install -g @kaiva/cli` to type
`kaiva` instead of `npx @kaiva/cli`.

## Data API: read and write your tables over HTTPS

Your app reads and writes its tables over HTTPS, straight from the browser or from a server, with a publishable key.
Each table has its own address, with filters, order and pages in the query string.

### Turn it on

Open Data API in the console, choose a database and turn it on. It gets an address for your app and a publishable
key. The key is shown once, so copy it into your app then. Every table stays closed until you give it a rule
(see [Table rules](#table-rules)).

### The address and the key

Add a table's name to the address and send the publishable key as the `apikey` header:

```bash
curl "https://api.kaiv.ai/api/cloud/v1/data/YOUR_DATABASE/todos?limit=5" \
  -H "apikey: YOUR_PUBLISHABLE_KEY"
```

The key is safe in your app's code and in a web page: it does only what your table rules give "Anyone with the key".

### The JavaScript client

In JavaScript or TypeScript, use [@kaiva/cloud](https://www.npmjs.com/package/@kaiva/cloud), in the browser or on a
server (Node 20 or later):

```bash
npm install @kaiva/cloud
```

```js
import { createClient } from '@kaiva/cloud';

const kaiva = createClient({
  data: 'https://api.kaiv.ai/api/cloud/v1/data/YOUR_DATABASE',
  key: 'YOUR_PUBLISHABLE_KEY',
});
```

Every call returns `{ data, error }`. When something is refused, `error` has a code and a message that says what to do;
nothing is thrown.

### Read rows

```js
const { data, error, more } = await kaiva
  .from('todos')
  .select('id,task')
  .eq('done', false)
  .order('id', { ascending: false })
  .limit(20);
```

The same request in any other language:

```bash
curl "https://api.kaiv.ai/api/cloud/v1/data/YOUR_DATABASE/todos?select=id,task&done=eq.false&order=id.desc&limit=20" \
  -H "apikey: YOUR_PUBLISHABLE_KEY"
```

The address returns `{ rows, more }`, where `more` says whether there are rows past this page. `select` chooses the
columns, `order` sorts (`order=created_at.desc`; add `nullsfirst` or `nullslast`; separate several with commas), and
`limit` (up to 1,000 rows) and `offset` page through the rows.

### Filters

In JavaScript each operator is a call with the column and the value, such as `.gte('created_at', '2026-01-01')` or
`.in('id', [1, 2, 3])`; for `like` and `ilike`, `%` stands for any text.

When you call the address yourself, every other query parameter names a column. Its value is an operator, a dot and a
value. When there are several filters, all of them must hold.

| Operator | Means | Example |
|---|---|---|
| `eq` | equals | `status=eq.open` |
| `neq` | does not equal | `status=neq.closed` |
| `gt`, `gte`, `lt`, `lte` | greater or less than | `created_at=gte.2026-01-01` |
| `like`, `ilike` | matches a pattern, `*` for any text (`ilike` ignores case) | `name=ilike.*smith*` |
| `is` | is null, true, false or unknown | `deleted_at=is.null` |
| `in` | is one of a list | `id=in.(1,2,3)` |

### Add, change and delete rows

| Method | What it does |
|---|---|
| `POST` | Adds one row, or a list of up to 100, sent as JSON |
| `PATCH` | Changes the rows that match its filters; needs at least one filter |
| `DELETE` | Deletes the rows that match its filters; needs at least one filter |

```js
const { data, error, count } = await kaiva
  .from('todos')
  .insert({ task: 'Write the docs' });

await kaiva.from('todos').update({ done: true }).eq('id', 42);
await kaiva.from('todos').delete().eq('id', 42);
```

The address returns `{ count, rows }`. A change that would reach more than 1,000 rows is refused, and nothing is changed.
Errors return `{ error, message }`.

### Table rules

Each table has one rule, with a choice for each of reading, inserting, updating and deleting rows. A table with no
rule answers as if it did not exist.

| Choice | Who it lets in |
|---|---|
| Nobody | No one. Every table starts here. |
| Anyone with the key | Any page or script that has the publishable key |
| Signed-in users | Requests that carry a valid access token from sign-in |
| Each user's own rows | Signed-in users, limited to rows whose owner column holds their id |

### Signed-in users

In JavaScript, give `createClient` the [sign-in](#sign-in-for-your-apps-users) address too:

```js
const kaiva = createClient({
  data: 'https://api.kaiv.ai/api/cloud/v1/data/YOUR_DATABASE',
  key: 'YOUR_PUBLISHABLE_KEY',
  auth: 'YOUR_SIGN_IN_ADDRESS',
});

// Once someone signs in, every request carries their token.
await kaiva.from('todos').update({ done: true }).eq('id', 42);
```

In any other language, send the user's access token as `Authorization: Bearer`, next to the publishable key.

For "Each user's own rows", choose the table's owner column: a text or uuid column that holds the user's id.

### Allowed websites

List the websites whose pages may use the key in a browser, such as `https://app.example.com`, up to 20, or `*` for
any website. Servers and scripts can use the key from anywhere. New columns reach the Data API within a minute; new
tables appear on the Table rules tab, closed, ready for a rule.

## Sign-in for your app's users

Let people sign in to the app you build with a six-digit code by email, their Google account or their GitHub
account. The sign-in screen is your app's own; these are the calls behind it. Each database has its own users.

### Set it up

1. Open Authentication in the console and choose a database.
2. On Settings, give your app a name of up to 40 characters. It appears in every sign-in email.
3. Add your site's address, and the return addresses people come back to after Google or GitHub: matched exactly,
   https or `http://localhost` while you build, up to 10.
4. Turn on the ways to sign in your app offers, then turn sign-in on.

| Way | How |
|---|---|
| Email code | A six-digit code by email. It works once and expires in 10 minutes. |
| Google | Through your own Google OAuth client. Only a verified email address is accepted. |
| GitHub | Through your own GitHub OAuth app. Only a verified email address is accepted. |

For Google and GitHub, the Settings tab shows the callback address to paste into your OAuth client. Every call goes
to the database's sign-in address, shown on the Use from your app tab.

### Sign in with an email code

In JavaScript, with `npm install @kaiva/cloud`:

```js
import { createClient } from '@kaiva/cloud';

const kaiva = createClient({
  auth: 'YOUR_SIGN_IN_ADDRESS',
});

// 1. On your sign-in page. Every code first needs a quick check:
//    send the person to checkUrl.
const { error } = await kaiva.auth.signInWithEmail({
  email,
  redirectTo: 'YOUR_RETURN_ADDRESS',
});
if (error?.checkUrl) location.assign(error.checkUrl);

// 2. On the page they come back to: this sends the six-digit code.
const { data: sent } = await kaiva.auth.handleRedirect();

// 3. Sign them in with the code. It expires in 10 minutes.
const { data: signedIn } = await kaiva.auth.verifyEmail({
  email: sent.email,
  code,
});
```

To make the calls yourself, in any language. Every code needs a quick check first:

1. `POST /email/start` with `{ email }`. Without a check, it answers `428` with `human_check_required` and a
   `checkUrl`.
2. Add `return_to` to `checkUrl` (your site's address or one of your return addresses) and open it in the person's
   browser. They come back with `?kaiva_check=`.
3. `POST /email/start` again with the same `email` and `human_check` set to the `kaiva_check` value. The code goes out
   by email and the call answers `{ sent: true, expiresIn: 600 }`.
4. `POST /email/verify` with `{ email, code }`. It answers with the access token, the refresh token and the user. A
   wrong code answers `401` with `invalid_code`.

### Sign in with Google or GitHub

```js
// 1. On your "Sign in with Google" button ('github' for GitHub).
await kaiva.auth.signInWithOAuth({
  provider: 'google',
  redirectTo: 'YOUR_RETURN_ADDRESS',
});

// 2. On the page they come back to: this signs them in.
const { data, error } = await kaiva.auth.handleRedirect();
```

### Keep people signed in

The access token lasts 1 hour. The refresh token lasts 30 days and is replaced each time it is used: keep the new
one, since the old one stops working.

The JavaScript client does this for you:

```js
// Who is signed in. The access token is renewed for you.
const { data: me } = await kaiva.auth.getUser();

// Sign out on this device, or on every device with
// { scope: 'global' }.
await kaiva.auth.signOut();
```

### Every sign-in call

For any other language. Each call goes to the database's sign-in address:

| Call | What it does |
|---|---|
| `POST /email/start { email, human_check }` | Sends a six-digit code, once the person has passed the check |
| `POST /email/verify { email, code }` | Signs them in with the code |
| `GET /oauth/google/start, /oauth/github/start` | Off to sign in: redirect_to, code_challenge and code_challenge_method=S256 in the query string |
| `POST /token { grant_type: authorization_code, code, code_verifier }` | Exchanges the code Google or GitHub sign-in came back with |
| `POST /token { grant_type: refresh_token, refresh_token }` | A new access token and refresh token |
| `GET /user` | Who is signed in, from the access token |
| `POST /signout { refresh_token }` | Signs out on this device |

Send the access token to the Data API as `Authorization: Bearer`, next to the publishable key. The Users tab lists the
people who have signed in; owners and admins can turn users off or delete them.

## File storage

Each database has its own file storage for images, uploads and exports. Your app's server asks the Storage API for a
link, and the file goes straight to or from storage with it.

### The storage key

On the database's Files tab in the console, choose Create storage key. Keep it on your app's server, for example as
`KAIVA_STORAGE_KEY`, and never in a browser. It is shown once; a new key replaces it at once.

### Upload a file

On your server, with `npm install @kaiva/cloud`:

```js
import fs from 'node:fs/promises';
import { createClient } from '@kaiva/cloud';

const kaiva = createClient({
  filesKey: process.env.KAIVA_STORAGE_KEY,
});

const photo = await fs.readFile('avatar.jpg');
const { error } = await kaiva.files.upload('photos/ada/avatar.jpg', photo);
```

In any other language, ask for an upload link with the file's path and its exact size in bytes, then send the file to the link with `PUT`.
The link works for 15 minutes and takes exactly that many bytes.

```bash
# 1. Ask for an upload link for the file's exact size
curl -X POST https://api.kaiv.ai/api/cloud/v1/storage/upload \
  -H "Authorization: Bearer $KAIVA_STORAGE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path":"photos/ada/avatar.jpg","size":'"$(wc -c < avatar.jpg)"'}'

# 2. Upload the file to the url it returned
curl -X PUT -H "Content-Type: application/octet-stream" --upload-file avatar.jpg "<url>"
```

### Download a file

```js
const { data, error } = await kaiva.files.downloadUrl('photos/ada/avatar.jpg');
// data.url works for 15 minutes
```

The link works for 15 minutes, and the file is served as a download.

### Every Storage API call

Each call goes to `https://api.kaiv.ai/api/cloud/v1/storage` with the storage key as `Authorization: Bearer`, and
reaches only its own database's files.

| Call | What it does |
|---|---|
| `POST /upload { path, size }` | A link to upload exactly that many bytes to the path |
| `POST /download { path }` | A link to download the file |
| `GET /files?prefix=` | The files under a path, up to 200, each with its path, size and last change |
| `DELETE /files?path=` | Removes one file |

A path such as `photos/ada/avatar.jpg` can't start with `/`, contain a `.` or `..` part, or contain control
characters. Keep each file's path in a table next to the person it belongs to, not the link: links expire, and your
server can ask for a new one whenever the file is wanted. For uploads from your website, the visitor's browser sends
the file to your server, which uploads it with the link; the storage key stays on the server.

## An MCP server for every database

Every database has its own MCP server, so Claude, ChatGPT, Cursor and any other AI client can use its tables. Each
table gets tools that read its rows:

| Tool | What it does |
|---|---|
| `get_<table>` | Looks rows up with filters |
| `summarize_<table>` | Counts and summarises matching rows |

The MCP server reads with its own read-only login, made for it in your database. Your app's connection string is
never used.

### Turn new tables into tools

Tables your app adds become tools within about 15 minutes while the database is in use. To turn them into tools at
once, run the create again (signed in; it reuses the database and reports `toolCount`):

```bash
npx @kaiva/cli cloud create my-app --json
```

Without an account, with the `apiKey` from the create:

```bash
curl -X POST https://api.kaiv.ai/api/cloud/v1/projects/tools/refresh \
  -H "Authorization: Bearer <apiKey>"
```

In the console: Check for tables on the database's Agent tools tab.

### Add it to an AI client

Signed in, one command writes the client's configuration:

```bash
npx @kaiva/cli bridge install my-app --client claude-code   # or --client cursor
```

Without an account, with the `mcpUrl` and `apiKey` from the create. Claude Code:

```bash
claude mcp add --transport http my-app <mcpUrl> --header "Authorization: Bearer <apiKey>"
```

Cursor (`~/.cursor/mcp.json`; add this entry, keep the others):

```json
{ "mcpServers": { "my-app": { "url": "<mcpUrl>", "headers": { "Authorization": "Bearer <apiKey>" } } } }
```

The MCP server is a Kaiva Bridge server: in the console, the database's Agent tools tab has Open in Bridge, where the
server's Connect tab shows its address and the setup for each AI client. Setup for each client:
[Claude](https://kaiv.ai/bridge/docs/claude), [ChatGPT](https://kaiv.ai/bridge/docs/chatgpt),
[Cursor](https://kaiv.ai/bridge/docs/cursor), [Claude Code](https://kaiv.ai/bridge/docs/claude-code),
[VS Code](https://kaiv.ai/bridge/docs/vscode), [Codex](https://kaiv.ai/bridge/docs/codex). A client usually needs
restarting before it lists new tools.

AI clients only read. Changing rows stays off for every table until an owner or admin switches it on for that table
in the console (Agent tools), and each change can then be undone for 24 hours.

## Restore, deletion protection and recovery

In the console, on the database's Settings tab:

- **Restore to an earlier time:** puts the whole database back as it was at a moment you choose, up to a few seconds
  ago. Everything written after that moment is undone. The state just before the restore is kept as a backup.
- **Deletion protection:** on for every new database. While it is on, the database can't be deleted or restored.
- **Delete and recover:** with deletion protection off, deleting removes the database, its files, its MCP server, its
  Data API and its app users. For 7 days you can recover it (Recently deleted on the Databases page, or
  `npx @kaiva/cli cloud recover <name>`). After a recovery, rotate its password to get a connection string.

## FAQ

**What is Kaiva Cloud?**
A managed Postgres database for your app, with a Data API, sign-in for your app's users, file storage and an MCP
server for every database.

**Do I need an account?**
No. `npx @kaiva/cli cloud create my-app` without signing in makes a database for 72 hours, with a claim link to keep
it. Signing up is free.

**How do I keep a database made without an account?**
Open its `claimUrl`. It moves into your workspace with a new password; update `DATABASE_URL` in `.env`.

**Where is my data stored?**
In the EU, the database and its files.

**Which AI clients can use my tables?**
Claude, ChatGPT, Cursor, VS Code, Claude Code, Codex and any other AI client that speaks MCP over Streamable HTTP.

**Can AI clients change my data?**
Not unless you switch it on for a table. They read through a read-only login; changing rows is switched on per table
by an owner or admin, and each change can be undone for 24 hours.

**I already have a database or an API.**
Use [Kaiva Bridge](https://github.com/ai-kaiva/bridge) to give AI clients access to it.

**What does it cost?**
There is a Free plan. Plans and limits: [kaiv.ai/pricing](https://kaiv.ai/pricing).

---

MIT © SLATEAI LIMITED t/a Kaiva · [kaiv.ai/cloud](https://kaiv.ai/cloud)
