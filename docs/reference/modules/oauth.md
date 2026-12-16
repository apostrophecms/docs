---
extends: '@apostrophecms/module'
---

# `@apostrophecms/oauth`

<AposRefExtends :module="$frontmatter.extends" />

This module is the site's OAuth 2.1 authorization server. An outside client, such as an AI client connecting to the [MCP server](/reference/modules/mcp.md), asks the user's approval here, then acts as that user with the tokens this module issues. The tool never sees the user's password.

It has no alias. Reach it as `apos.modules['@apostrophecms/oauth']`.

The module turns itself on when another module accepts its tokens, which today means when the MCP server is on. Until then, its routes answer 404. You don't need to configure it, and it has no setting to turn it on or off: to keep it off, leave the MCP server off.

While it's on, the site needs a `baseUrl` (in `app.js` or `APOS_BASE_URL`) and must not use a `prefix`. Otherwise it refuses to start and says why.

## How a user connects a client

1. The client asks to connect, and the site sends the user to an approval page. Users who aren't logged in log in first, including through single sign-on, and come back to it.
2. The page shows which client is asking and what it will be able to do. The user approves or denies it.
3. On approval, the client gets an access token and a refresh token. It renews the access token with the refresh token, without asking the user, until the connection expires.

Users see their connected clients under **Connected tools** in the user menu, and can disconnect any of them there. Disconnecting revokes the client's tokens at once. Changing a user's password, whoever changes it, ends all of their connections the same way. Disabling, archiving or deleting a user ends all of their connections too, and they stay ended if the user is enabled or restored later.

## Options

|  Property | Type | Description |
|---|---|---|
|`accessTokenLifetime` | Integer | How long an access token lasts, in seconds. Defaults to `3600` (1 hour). The client gets a new one without asking the user, so this only limits how long a leaked token stays useful. Keep it short. |
|`connectionLifetime` | Integer | How long a connection lasts from the moment the user approves it, in seconds, however often the client is used. After that the user approves the client again. Defaults to 30 days (`2592000`). |
|`clientMetadataDocuments` | Boolean | Whether clients may identify themselves with a [client ID metadata document](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/): a URL the site fetches to learn the tool's name and addresses. Defaults to `true`. Set it to `false` on hosts that allow no outbound requests. Tools then register with [Dynamic Client Registration](https://datatracker.ietf.org/doc/html/rfc7591) instead. |
|`registrationThrottle` | Object/Boolean | How many clients one IP address may register with Dynamic Client Registration in a period. Defaults to `{ allowedRegistrations: 20, perMinutes: 60 }`. `false` turns the limit off. Behind a proxy, set the [express module's](/reference/modules/express.md) `trustProxy` option, or every client shares the proxy's address and its allowance. Raise it for a site whose many users share one address, such as a large office behind one router. |
|`documentFetchThrottle` | Object/Boolean | How many client ID metadata documents one IP address may make the site fetch in a period. The authorize endpoint fetches the document of whatever client a request names, before anyone logs in, so this keeps a script from using the site to send requests to other sites. Cached documents don't count. Defaults to `{ allowedFetches: 20, perMinutes: 60 }`. The address is counted as for `registrationThrottle`. `false` turns the limit off. |
|`unapprovedClientLifetime` | Integer | How long a client registered with Dynamic Client Registration is kept while no user has approved it, in seconds. Defaults to `3600` (1 hour). A client registers just before it sends the user to log in and approve, so this only needs to cover logging in. |
|`maxUnapprovedClients` | Integer/Boolean | How many registered clients may wait for a user's approval at once. Past this number, registering is refused until some expire, `unapprovedClientLifetime` after registering. Defaults to `10000`, far above normal use. `false` turns the limit off. |

## Endpoints

Clients find these from the metadata documents, so you don't need to configure them anywhere.

| Path | Purpose |
|---|---|
| `/.well-known/oauth-authorization-server` | The server's metadata ([RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414)). |
| `/.well-known/oauth-protected-resource/<path>` | The metadata of a module that accepts the server's tokens, such as `/.well-known/oauth-protected-resource/api/v1/@apostrophecms/mcp` ([RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728)). |
| `/api/v1/@apostrophecms/oauth/authorize` | The approval page. |
| `/api/v1/@apostrophecms/oauth/token` | Issues and renews tokens. |
| `/api/v1/@apostrophecms/oauth/register` | Dynamic Client Registration. |
| `/api/v1/@apostrophecms/oauth/revoke` | Revokes a token. |

## Related documentation

- [Connecting AI clients to the MCP server](/guide/mcp-server.md)
- [`@apostrophecms/mcp`](/reference/modules/mcp.md)
