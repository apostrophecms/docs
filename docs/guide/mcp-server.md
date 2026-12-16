---
title: "Connecting AI clients to the MCP server"
description: "Turn on ApostropheCMS's MCP server so editors can read and edit site content from Claude, ChatGPT, IDE agents and other MCP clients, with their own permissions."
---

# Connecting AI clients to the MCP server

ApostropheCMS includes a [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server. With it, an AI client your team already uses, such as Claude Code or another MCP client, can find, read, create and edit your site's content.

The AI client brings its own model. The MCP server never calls an AI service and never uses the site's own AI providers. It gives the client a set of tools for working with content, and runs each tool call as the user who connected the client, or with the role of the [API key](#connecting-with-an-api-key) the client sent.

::: info
**An AI client can only do what the connected user can do.** Every tool call runs with that user's permissions. A contributor's AI client can't publish, an editor's can't touch types the editor can't edit, and no AI client can read or change users and permission groups.
:::

## Turning it on

The server is off by default. Turn it on in `app.js` with the module's top-level `enabled` property, beside `options` rather than inside it, and make sure the site has a `baseUrl`:

<AposCodeBlock>

```javascript
import apostrophe from 'apostrophe';

apostrophe({
  root: import.meta,
  shortName: 'example-site',
  baseUrl: 'https://www.example.com',
  modules: {
    '@apostrophecms/mcp': {
      // At the top level, not in `options`
      enabled: true
    }
  }
});
```
  <template v-slot:caption>
    app.js
  </template>
</AposCodeBlock>

Without `enabled: true`, the MCP module isn't loaded at all. If you put `enabled` inside `options` by mistake, the server stays off, and the site logs a warning that shows where it goes.

Turning the server on also turns on [`@apostrophecms/oauth`](/reference/modules/oauth.md), the site's OAuth 2.1 server, which handles signing in. You don't need to configure it.

The MCP server needs two things from your site's configuration:

- **A `baseUrl`.** Signing in relies on one stable address for your site. Set it in `app.js`, as in the example above, or with the `APOS_BASE_URL` environment variable. If you use [multisite](https://apostrophecms.com/extensions/multisite-apostrophe-assembly), each site gets its `baseUrl` automatically, so you don't need to set it. On a project with an Astro frontend, use the address people visit, which is Astro's.
- **No site-wide `prefix`.** AI clients look for sign-in details at the root of your domain, so a site served under a path prefix in `app.js`, such as `https://www.example.com/site`, isn't supported yet. Locale prefixes, such as `/fr`, are fine.

If either one is missing, the site stops at startup with a message explaining what to change.

The server's address is the site's address followed by `/api/v1/@apostrophecms/mcp`:

```
https://www.example.com/api/v1/@apostrophecms/mcp
```

::: warning
**Always give AI clients this full address,** not just the site's address. In our testing, claude.ai given only `https://www.example.com` never connected: it kept requesting the home page.
:::

### Checking that it's on

Request the server's address without a token, and the authorization server's metadata:

```bash
curl -i https://www.example.com/api/v1/@apostrophecms/mcp
curl -i https://www.example.com/.well-known/oauth-authorization-server
```

| Request | While the server is on | While it's off |
|---|---|---|
| The server's address, without a token | `401`, with a `WWW-Authenticate` header that tells the client where to sign in | `404` |
| `/.well-known/oauth-authorization-server` | `200`, with `Content-Type: application/json` | `404` |

Check the content type as well as the status. A `200` with `text/html` means something other than ApostropheCMS answered, such as a frontend or proxy that didn't pass the request on.

### Changing the defaults

Both modules work without further configuration. To change a default, set options on them. Whether AI clients may publish is set on the [harness](/reference/modules/harness.md#options), which both the MCP server and the built-in assistant work through. For example, to stop AI clients from publishing, and to make users approve their AI clients again every week:

<AposCodeBlock>

```javascript
modules: {
  '@apostrophecms/mcp': {
    enabled: true
  },
  '@apostrophecms/harness': {
    options: {
      publishMcp: false
    }
  },
  '@apostrophecms/oauth': {
    options: {
      // In seconds
      connectionLifetime: 7 * 24 * 60 * 60
    }
  }
}
```
  <template v-slot:caption>
    app.js
  </template>
</AposCodeBlock>

For every option and its default, see the [`@apostrophecms/mcp`](/reference/modules/mcp.md#options) and [`@apostrophecms/oauth`](/reference/modules/oauth.md#options) module references.

## Connecting an AI client

Each user connects their own AI client. The first time, the client sends them to the site:

1. If they aren't logged in, the site asks them to log in first, with their password or your site's single sign-on.
2. An approval page shows which client is asking and what it will be able to do.
3. They approve it, and the site sends them back to the client.

With a client that runs on the user's computer, such as Claude Code or Codex, the browser doesn't return to the site. It ends on a short page from the client saying the window can be closed. Signing in is done at that point, and the user goes back to the client.

The AI client never sees the user's password. It gets tokens that only work with the MCP server, and it renews them by itself. 30 days after the user approved it, however often it was used since, they approve it again. You can change that with the [`connectionLifetime`](/reference/modules/oauth.md#options) option of `@apostrophecms/oauth`.

Users see their AI clients under **Connected tools** in the user menu, and can disconnect any of them there.

Signing out of the server in an AI client, or removing the server from it, doesn't always end the connection on the site. Codex, for example, only deletes its own copy of the tokens, and the connection stays active until it expires. To end a connection, disconnect it under **Connected tools**.

Changing a user's password disconnects all of their AI clients, whoever changes it: the user, an admin, an email reset or the `change-password` task. Each client asks the user to log in and approve it again. Disabling, archiving or deleting a user ends all of their connections too, and they stay ended if the user is enabled or restored later.

These clients have been tested with the server. Any client that supports remote MCP servers over Streamable HTTP with OAuth should work.

### Claude Code

Add the server, then sign in from a Claude Code session:

```bash
claude mcp add --transport http example-site https://www.example.com/api/v1/@apostrophecms/mcp
```

In Claude Code, run `/mcp`, choose the server, and choose **Authenticate**. Your browser opens the approval page.

### Codex

Add the server:

```bash
codex mcp add example-site --url https://www.example.com/api/v1/@apostrophecms/mcp
```

Codex sees that the server uses OAuth and opens the approval page right away. To sign in again later, run `codex mcp login example-site`. In a Codex session, `/mcp` shows whether the server is connected and how many tools it has. The Codex IDE extension uses the same configuration, so the server works there too.

### opencode

Add the server, then sign in:

```bash
opencode mcp add example-site --url https://www.example.com/api/v1/@apostrophecms/mcp
opencode mcp auth example-site
```

`opencode mcp auth` opens the approval page. opencode runs a background service that keeps the configuration it started with, so if the server doesn't show up after you add it, run `opencode reload`. In an opencode session, `/mcps` shows whether the server is connected. It doesn't list the tools: to see them, ask the model, or use [MCP Inspector](#mcp-inspector).

### GitHub Copilot in VS Code

Add the server to `~/.copilot/mcp-config.json`:

<AposCodeBlock>

```json
{
  "mcpServers": {
    "example-site": {
      "type": "http",
      "url": "https://www.example.com/api/v1/@apostrophecms/mcp",
      "tools": ["*"]
    }
  }
}
```
  <template v-slot:caption>
    ~/.copilot/mcp-config.json
  </template>
</AposCodeBlock>

Copilot only starts MCP servers once a chat is running. Open the Chat view in agent mode and send a message first. Then open the Command Palette, run **MCP: List Servers**, choose the server, and choose **Authenticate**. If you sign in before sending a message, VS Code reports that authentication failed and leaves the server stopped, even though the site approved it. In a chat, `/mcp list` shows whether the server is connected.

Disconnecting Copilot under **Connected tools** ends the connection, but VS Code keeps its old sign-in and keeps trying it, and the server stays at **Starting**. To connect again:

1. Stop the server from **MCP: List Servers**.
2. Remove the site's sign-in: under the **Accounts** icon, sign out of the site's entry, or run **Authentication: Remove Dynamic Authentication Providers**.
3. Start the server from **MCP: List Servers**, then run **MCP: List Servers** again and choose **Authenticate**.

### Cursor

Cursor's documentation has moved to the Grok Build name, but the app and its configuration still use the Cursor name.

To add the server, choose **Open Customize** at the top of the window, then **MCPs**, then **New MCP server** at the bottom of the page. Cursor saves the server in `~/.cursor/mcp.json`. You can also write that file yourself, or `.cursor/mcp.json` in a project:

<AposCodeBlock>

```json
{
  "mcpServers": {
    "example-site": {
      "url": "https://www.example.com/api/v1/@apostrophecms/mcp"
    }
  }
}
```
  <template v-slot:caption>
    ~/.cursor/mcp.json
  </template>
</AposCodeBlock>

The server then appears under **MCPs**. Choose **Authorize**, to the right of its name, and your browser opens the approval page. Once it's connected, the same page lists the server's tools.

### MCP Inspector

[MCP Inspector](https://github.com/modelcontextprotocol/inspector) is useful for checking the server by hand: it lists the tools and lets you call them one at a time.

```bash
npx @modelcontextprotocol/inspector
```

Set the transport to **Streamable HTTP**, enter the server's full address, and choose **Connect**. The Inspector walks you through signing in.

### Cloud clients

Some AI clients, such as claude.ai, run on their provider's servers instead of your computer. They connect to your site from there, so the site must be reachable on the public internet over HTTPS. To try one against a site on your own computer, see [Testing a cloud client](#testing-a-cloud-client).

To connect claude.ai:

1. Open **Settings** → **Connectors** and choose **Add custom connector**.
2. Give it a name, and paste the server's full address.
3. Choose **Connect**. claude.ai opens your site's approval page.

### Sites behind Cloudflare

claude.ai works with a site served through Cloudflare, as long as Cloudflare lets Anthropic's personal AI agent through. claude.ai's requests to the MCP server come from that agent, with the user agent `Claude-User`. In the Cloudflare dashboard, open the security settings for bot traffic, then **AI Crawler and Agent access policies**, and check that:

- **Agents** is set to **Allow**.
- Under **Personal Agents**, **Claude Duet, Anthropic** is set to **Allow**.

A new Cloudflare site allows both. If either is set to block, the user can still sign in, but claude.ai then reports that the site refused its request, and every tool call fails. The block covers the whole site: on Cloudflare's free plan, no rule can let the agent through to the MCP server alone.

Cloudflare's other bot protections on the free plan, Bot Fight Mode, Precursor and the **Training** policy, don't block claude.ai. Clients that run on your computer, such as Claude Code, aren't affected by any of these settings.

## Connecting with an API key

An API key lets an AI agent connect when no one is there to sign in. Examples are a scheduled content pipeline, or an agent in your own backend that drafts content for editors to review. The agent sends the key instead of going through OAuth. There's nothing to approve, and the connection doesn't end after 30 days.

People connecting their own AI clients should keep using OAuth. Their changes then carry their own names and permissions, and they can disconnect a client themselves. Programs that don't use AI should use the [REST API](/reference/api/authentication.md) instead.

### Setting keys

Set keys in the `apiKeys` option of `@apostrophecms/mcp`. Each property of the option is a key, and its value is an object with a `username` and a `role`. Read the keys from environment variables rather than committing them:

<AposCodeBlock>

```javascript
export default {
  options: {
    apiKeys: {
      [process.env.MCP_PIPELINE_KEY]: {
        username: 'product-pipeline',
        role: 'editor'
      },
      [process.env.MCP_SUPPORT_KEY]: {
        username: 'support-drafts',
        role: 'contributor'
      }
    }
  }
};
```
  <template v-slot:caption>
    modules/@apostrophecms/mcp/index.js
  </template>
</AposCodeBlock>

- **Each key must be at least 32 characters.** To make one, run `openssl rand -base64 48`.
- **`username` names the key. It isn't a user of the site.** No user is loaded, and none needs to exist. The name appears wherever a user's name would: in the server's logs, the change log and the document's history.
- **`role` alone decides what the key can do.** It's `admin`, `editor` or `contributor`. If you leave it out, it's `admin`.
- **Give each program its own key.** You can then replace or remove one key without touching the others, and the change log shows which program made each change. Each key needs its own `username`.

The site refuses to start if a key is shorter than 32 characters, has no `username`, has an unknown role, or has the same `username` as another key. This also catches an environment variable that isn't set, because the key is then too short. The error names the key by its `username`, never by the key itself.

In a multisite project, each site has its own `@apostrophecms/mcp` options, so each site has its own keys. A key for one site doesn't work on another.

### What a key can do

| Role | Read drafts | Create and edit | Publish |
| --- | --- | --- | --- |
| `admin` | Yes | Yes | Yes |
| `editor` | Yes | Yes | Yes |
| `contributor` | Yes | Yes, as drafts | No |

The rules for OAuth connections apply to keys too:

- No key can read or change users or permission groups.
- The [`publishMcp`](/reference/modules/harness.md#options) option still decides whether `publish_document` is offered.
- A write is refused if the document was saved since the key's agent read it. Each key keeps its own record of what it read.

With [Advanced Permission](https://apostrophecms.com/extensions/advanced-permission), a key gets its role's rights on every content type and in every locale. You can't limit it to particular types or locales, as you can limit a group.

::: warning
**A leaked key gives its full role, and it never expires.** Choose `contributor` or `editor` unless the agent needs `admin`. Keep keys out of your repository, including any MCP configuration file you commit.
:::

### Sending the key

The agent sends the key in an `Authorization: Bearer <key>` header, to the same address OAuth clients use. Any MCP client or agent framework that lets you set a custom header for a remote server can use a key. If the client still tries to sign in, turn off OAuth for that server in the client's settings.

### Replacing a key

1. Add the new key beside the old one, with a different `username`, and restart the site.
2. Switch the agent to the new key.
3. Remove the old key, and restart the site again.

To revoke a key, remove it and restart the site. There's no admin UI for keys.

## What a connected client can do

The server offers up to 21 tools. The three localization tools, `get_localization`, `localize_document` and `record_localization`, are only offered on a site with more than one locale. Most of the tools are the same tools ApostropheCMS's built-in AI assistant uses, so a change made over MCP is checked and recorded exactly like one made by the assistant.

| Tool | What it does |
| --- | --- |
| `search_content` | Finds documents by keyword, by type, or both, in one locale, including images in the media library. Says whether each has unpublished changes. |
| `get_document` | Reads one document: an outline of its fields and areas, the values of chosen fields, or its version history. |
| `get_page_tree` | Lists the page tree from the home page or from a given page. |
| `find_references` | Lists the documents that point at a document, for example where an image is used. |
| `get_changes` | What changed in a document since it was last published, since a version, or in one request, with who changed it and whether AI did. |
| `get_image` | An image's title, alt text, dimensions, and a link to each size of the file. |
| `list_types` | Lists the page, piece and widget types, and how each type goes live. |
| `get_schema` | Returns the fields of document and widget types, with their constraints. |
| `get_guidance` | Returns the guidance you wrote for types (see [Guiding the AI client](#guiding-the-ai-client)). |
| `create_page` | Creates a page at a chosen place in the page tree. |
| `create_piece` | Creates a piece. |
| `update_document` | Changes fields of one or more documents, including a single widget or array item. Also changes Global Styles. |
| `publish_document` | Publishes drafts, only when the user asks. Off when the [`publishMcp`](/reference/modules/harness.md#options) option is `false`. |
| `add_widgets` | Adds widgets to an area. |
| `move_widgets` | Moves widgets within a document. |
| `copy_widgets` | Copies widgets into an area of the same document or another. |
| `remove_widgets` | Removes widgets from a document. |
| `save_image_to_media` | Adds an image to the media library from the file's data, with its title and alt text. |
| `get_localization` | Compares a document's copy in one locale with another: missing, untranslated, up to date or behind. |
| `localize_document` | Creates a document's copy in other locales, ready to translate. Never replaces an existing copy. |
| `record_localization` | Records that a translated copy is up to date with its source. |

To see the exact tools your site offers, with their inputs, ask a connected client. Every user gets the same list. In Claude Code, run `/mcp`, choose the server, and choose **View tools**. In Codex, run `/mcp verbose`. In [MCP Inspector](#mcp-inspector), open the **Tools** tab and choose **List Tools**.

To list them without connecting a client, run:

```bash
node app @apostrophecms/harness:list-tools --door=mcp
```

This task shows the tools AI clients get, with the size of each definition. It lists the same tools as the server, so it leaves out `publish_document` when the `publishMcp` option is `false`.

### Drafts and publishing

- **Writes go to the draft.** An editor reviews them in the CMS before they go live.
- **AI clients are told to publish only when the user asks,** with `publish_document`, and only for types the user may publish. The server doesn't ask the user to confirm: whether the client asks first is up to the client. To stop AI clients from publishing, set the [`publishMcp`](/reference/modules/harness.md#options) option of `@apostrophecms/harness` to `false`. That removes `publish_document`, so only editors can publish drafts AI clients write. It doesn't keep every write in the draft: types that are live as soon as they're written, below, still are. The built-in assistant can still publish, unless `publishAssistant` is also `false`.
- **Some types are live as soon as they're written:** images, Global Styles, and any type that publishes on save or has no drafts.
- **No tool archives or deletes a document.**

Every write result tells the AI client whether the change is live or waiting in the draft.

### Protecting other people's work

- **A document open in the editor can't be written.** That includes a document the same user has open in edit mode or an editing dialog: they need to exit edit mode first.
- **A document saved since the client read it is refused.** The AI client is told who saved it, and when that was another user, it's told to ask before overwriting.

### What the site doesn't check

::: warning
**The site doesn't confirm large changes over MCP.** The built-in assistant asks before a change that touches many documents, but over MCP only the AI client's own approval prompt applies. A user who chose "always allow" for the server's tools isn't asked at all.
:::

Every change is in the change log, marked as made by AI, under the user's name, or the key's `username`. `get_changes` reads it back. Entries from MCP writes are kept for 60 days. You can change that with the [`changeLogExpireAfter`](/reference/modules/mcp.md#options) option of `@apostrophecms/mcp`.

### What isn't available over MCP

Some of the built-in assistant's tools aren't offered, because they need the editor's open browser session or the site's own AI:

- browser actions such as opening a page or an editing dialog;
- asking the user a question, or confirming before a large change;
- image generation and image descriptions, and anything else that calls the site's AI providers;
- undoing an AI request.

The AI client can often get the same result itself. For example, it can generate an image with its own model and save it with `save_image_to_media`, or translate with its own model and write the translation with `update_document`.

An AI client that can also control a browser is told to use the site there only to look and preview, and to make every change with the server's tools.

### Images

`get_image` returns links to the image files, not the images themselves.

`save_image_to_media` takes the file's data, not a URL, up to 10 MB by default. You can change that with the [`maxImageSize`](/reference/modules/mcp.md#options) option of `@apostrophecms/mcp`.

How fast that goes depends on the client. Codex and opencode can run code that reads the file and passes its data to the tool. In GitHub Copilot, the model has to write out the data itself, so even a small photo can take ten minutes or more. For those clients, it's quicker to upload images in the media library and have the AI client use them from there.

## Guiding the AI client

When a client connects, the server sends it instructions: how to work with its tools, then any guidance your site provides. The MCP server and the built-in assistant share that guidance, so you write it once:

- **The `guidance` option of `@apostrophecms/harness`:** text about the whole site, sent on every request.
- **A type's `aiWhen` option:** one line on when to use the type. A type is a module that defines one kind of content, such as the `article` piece type or the `default-page` page type. The instructions list each type with guidance, next to its name.
- **A type's `aiHow` option:** longer rules for working with the type. To save tokens, these rules aren't sent to the AI client until it asks for them with `get_guidance`.
- **A field's `aiHow` option:** how to fill that field. The AI client reads it with the type's fields.

[Guiding the assistant](/guide/ai-assistant.md#guiding-the-assistant) covers each one, with examples and advice on writing guidance that works.

`aiHow` goes to MCP clients and the built-in assistant alike, so most rules for a type belong there. You only need `aiHowMcp` for the occasional rule that makes sense for an outside client alone, such as how to save an image it generated itself. MCP clients read it after `aiHow`, and the assistant never sees it:

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    label: 'Article',
    aiWhen: 'News and blog posts. Not for evergreen pages.',
    aiHow: 'Keep the summary under 160 characters. Always set a main image.',
    aiHowMcp: 'If you generate a main image, save it with save_image_to_media first.'
  }
};
```
  <template v-slot:caption>
    modules/article/index.js
  </template>
</AposCodeBlock>

With those options, the article's line in the instructions reads `article: News and blog posts. Not for evergreen pages. (aiHow)`.

To see the instructions exactly as AI clients receive them, run:

```bash
node app @apostrophecms/harness:print-instructions --door=mcp
```

### Clients that don't pass the instructions on

Not every AI client gives the server's instructions to its model in full. Codex passes only the first line. GitHub Copilot doesn't pass them at all. In those clients, the model doesn't see the `guidance` option's text, and it isn't told which types have rules to read with `get_guidance`.

Users of those clients can tell the model to read the rules in their own instructions file, such as `AGENTS.md` or `.github/copilot-instructions.md`:

```markdown
Before you create or change content on the ApostropheCMS site, call its get_guidance tool for the types you will work with, and follow the rules it returns.
```

That brings in each type's `aiHow` and `aiHowMcp` rules. The `guidance` option's text only reaches the model through the instructions, so rules that must hold for every client are safer in the `aiHow` of the types they apply to.

### Instructions in the AI client

People can also give their own AI client instructions, for example with Claude Code's `CLAUDE.md` file and skills, or an `AGENTS.md` file. Those stay on each person's computer. The site never sees them, and other people's clients don't get them. They also can't widen what a client may do: the site checks the user's permissions on every call.

Put rules that every client must follow in the site's guidance. Leave personal preferences, such as how someone likes to review changes, to their own client files.

## Testing locally

Claude Code, Codex, opencode, GitHub Copilot in VS Code, Cursor and MCP Inspector run on your computer, so they can connect to a site on `localhost` directly. Set `baseUrl` to the address you use, for example `http://localhost:3000`.

### Testing a cloud client

A [cloud client](#cloud-clients) such as claude.ai needs a public HTTPS address. Run a tunnel such as [ngrok](https://ngrok.com) and set `baseUrl` to the tunnel's address:

```bash
ngrok http 3000
APOS_BASE_URL=https://<your-tunnel>.ngrok-free.app npm run dev
```

If the login or approval page is blank or unstyled through the tunnel, Vite's development server is refusing the tunnel's hostname. Add it to `server.allowedHosts` in the [project's Vite configuration](/guide/vite.md#method-2-project-configuration-file). A leading dot allows every subdomain, so the setting still works when the tunnel's address changes:

```javascript
// apos.vite.config.js
import { defineConfig } from '@apostrophecms/vite/vite';

export default defineConfig({
  server: {
    allowedHosts: [ '.ngrok-free.app', 'localhost' ]
  }
});
```

::: warning
A Cloudflare quick tunnel, which [Sharing a local site](/guide/sharing-local-sites.md) uses, doesn't work for this. Cloudflare blocks claude.ai's requests to `trycloudflare.com` addresses, so claude.ai can sign in through it, but every tool call fails. A Cloudflare Tunnel on a domain of your own works, as long as Cloudflare lets claude.ai through: see [Sites behind Cloudflare](#sites-behind-cloudflare).
:::

## Troubleshooting

**The site stops at startup, saying OAuth needs the site's `baseUrl`.** Set `baseUrl` in `app.js`, or the `APOS_BASE_URL` environment variable, to your site's address.

**The site stops at startup, saying OAuth doesn't support a prefix.** The MCP server can't run on a site served under a `prefix` yet. Leave it turned off on that site for now.

**The client gets a 401.** It has no token, or its token is no longer valid: it expired, the user disconnected the client under **Connected tools**, the user's password changed, the connection passed its `connectionLifetime`, or the user was disabled, archived or deleted. The response's `WWW-Authenticate` header points the client back to signing in, but the user has to start that and approve the client again. They log in first only if they're no longer logged in to the site. claude.ai and ChatGPT show a button in the chat that opens the approval page. In Claude Code, run `/mcp`, choose the server, then **Authenticate**. Codex reports that the server needs authentication but doesn't sign in by itself: run `codex mcp login <server-name>`. In opencode, the model may only report that the connection closed, while `/mcps` shows **sign-in required**: run `opencode mcp auth <server-name>`. In GitHub Copilot, the model reports that the connection needs signing in again, and the server stays at **Starting**: see [GitHub Copilot in VS Code](#github-copilot-in-vs-code) to connect again.

**A client that sends an API key gets a 401.** The site doesn't have that key. Check that the agent sends the same key as the site's environment variable, and that the site was restarted after the key was added. A key removed from `apiKeys` stops working at the next restart.

**The client gets a 403.** The request came from a web page on another site: it carried an `Origin` header naming a host the site doesn't allow. By default, only the host in `baseUrl` is allowed. The site logs an `mcp-origin-refused` warning naming the refused origin. If that page is a client you trust, add its hostname to the [`allowedOrigins`](/reference/modules/mcp.md#options) option of `@apostrophecms/mcp`. Cloud clients such as claude.ai and ChatGPT call the server from their own servers, and local clients such as Claude Code don't run in a page, so neither sends an `Origin` and neither is refused this way.

**A cloud client such as claude.ai keeps loading and never connects.** It probably has only the site's address. Remove the connection and add it again with the full `/api/v1/@apostrophecms/mcp` address.

**claude.ai signs in, then reports that the site refused its request, or every tool call fails.** Something in front of the site is blocking claude.ai. A connection that worked before may report instead that its token expired. Through a Cloudflare quick tunnel, Cloudflare blocks every tool call: use ngrok, or a tunnel on your own domain, instead. On a site behind Cloudflare, check the settings in [Sites behind Cloudflare](#sites-behind-cloudflare). Otherwise, check that the site is reachable from the public internet over HTTPS, and that no firewall in front of it blocks the user agent `Claude-User`.

**A write is refused because the document is being edited.** Someone, possibly the same user, has the document open in edit mode or an editing dialog. Close it, or exit edit mode, then ask the client to try again.

**A write is refused because the document changed.** Someone saved it after the client read it. The client should read it again, and ask before overwriting another user's change.

**`publish_document` isn't listed.** The [`publishMcp`](/reference/modules/harness.md#options) option of `@apostrophecms/harness` is `false`.

**Saving an image takes a very long time, or fails partway.** `save_image_to_media` takes the file as base64 text. A client that writes that text out itself, rather than with a tool, is slow and error-prone for anything but a tiny image. A client that can run code, such as Claude Code, should encode the file with a tool, for example a line of Python; ask it to if it doesn't. A client that can't run code, such as a claude.ai chat in incognito mode, can still use the other tools, but can't practically upload images.

**An image upload is refused as too large.** Raise the [`maxImageSize`](/reference/modules/mcp.md#options) option of `@apostrophecms/mcp`. Above about 12 MB, also raise `bodyParser.json.limit` in the [express module](/reference/modules/express.md#options), as shown in [Large images](/reference/modules/mcp.md#large-images): images arrive as base64, a third larger than the file. If the refusal is a `413` from your reverse proxy rather than from the site, raise the proxy's limit, such as NGINX's `client_max_body_size`.

**A tool call fails with "Internal error".** The site logs the cause as `mcp-tool-error`, with the tool's name and the stack trace.

## Related documentation

- [`@apostrophecms/mcp`](/reference/modules/mcp.md): the server's options and tasks
- [`@apostrophecms/oauth`](/reference/modules/oauth.md): sign-in options
- [`@apostrophecms/ai`](/reference/modules/ai.md): the AI engine behind the site's own AI features
- [Permissions and workflow](/guide/permissions-and-workflow.md)
