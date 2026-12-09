---
extends: '@apostrophecms/module'
---

# `@apostrophecms/mcp`

<AposRefExtends :module="$frontmatter.extends" />

This module is the site's [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server. It lets an outside AI client, such as Claude Code or another MCP client, work on the site's content with the same content tools as ApostropheCMS's built-in AI assistant. Each call runs as the user who connected the tool, with that user's permissions.

The server is off by default. To turn it on, set the module's top-level `enabled` property to `true`, beside `options` rather than inside it:

```javascript
modules: {
  '@apostrophecms/mcp': {
    enabled: true
  }
}
```

Without it, the module isn't loaded, adds no routes and no tools, and doesn't turn on OAuth. When it's on, it serves one route, `/api/v1/@apostrophecms/mcp`, for both current MCP clients and those on 2025 versions of the protocol. Users sign in through [`@apostrophecms/oauth`](/reference/modules/oauth.md), which this module turns on.

The module is registered in core. There's nothing to install.

For setting up and connecting clients, see [Connecting AI clients to the MCP server](/guide/mcp-server.md).

## Options

|  Property | Type | Description |
|---|---|---|
|`title` | String | The server's name in MCP clients. Defaults to the site's `shortName`. |
|`publish` | Boolean | Whether AI clients may publish drafts with `publish_document`, as far as the connected user may publish. Defaults to `true`. `false` removes the tool from the MCP server only: the built-in assistant keeps it. Types that publish on save still go live when written. |
|`maxImageSize` | Integer | The largest image `save_image_to_media` accepts, in bytes. Defaults to the [attachment module's](/reference/modules/attachment.md) `maxSize` when that is a number of bytes, otherwise 10,000,000 (10 MB). Your reverse proxy may refuse large images before this limit; see [Large images](#large-images). |
|`seenLimit` | Integer | How many documents each connection remembers for the check that refuses a write to a document saved since the client read it: the most recently read or written. A write to a document the connection no longer remembers isn't checked. Defaults to `100`. |
|`changeLogExpireAfter` | Number | How long change log entries from MCP writes are kept, in seconds. Defaults to 60 days (`5184000`). `0` keeps them for good. |
|`allowedOrigins` | Array | The hostnames an `Origin` header sent by a web page may name. A request from any other origin is refused with a 403. Requests with no `Origin`, which includes every client that isn't running in a browser, are always accepted. Defaults to the hostname of the site's `baseUrl`, or `localhost` when it has none. |

### Large images

Images reach `save_image_to_media` as base64 inside a JSON request, which is a third larger than the file. The [express module's](/reference/modules/express.md) JSON body limit is 16 MB by default, so a `maxImageSize` over about 12 MB also needs `bodyParser.json.limit` raised:

<AposCodeBlock>

```javascript
export default {
  options: {
    bodyParser: {
      json: {
        limit: '32mb'
      }
    }
  }
};
```
  <template v-slot:caption>
    modules/@apostrophecms/express/index.js
  </template>
</AposCodeBlock>

ApostropheCMS normally runs behind a reverse proxy such as NGINX, which has its own limit on request size. Raise it as you would for editors uploading large files, and allow for base64: NGINX's default `client_max_body_size` is 1 MB, which refuses images over about 750 KB. See [Configuring the reverse proxy](/guide/hosting-astro.md#configuring-the-reverse-proxy).

## Environment variables

### `APOS_MCP_DEV_TOKEN`

For development only. Set it to `<token>:<username>`, with a token of at least 16 characters. Requests to the server that send `Authorization: Bearer <token>` then act as that user, without OAuth. The site logs a warning at startup while it's set.

It's ignored when `NODE_ENV` is `production`.

## Module tasks

### `expire-changes`

Full command: `node app @apostrophecms/mcp:expire-changes`

Deletes the change log entries from MCP writes that are older than `changeLogExpireAfter`. The server already does this regularly while the site runs; the task does it on demand. It also works on a site where the server is now off, for the entries it left.

## Related documentation

- [Connecting AI clients to the MCP server](/guide/mcp-server.md)
- [`@apostrophecms/oauth`](/reference/modules/oauth.md): signing in, and how long connections last
- [`@apostrophecms/ai`](/reference/modules/ai.md): the AI engine. The MCP server never uses its providers: the AI client brings its own model.
