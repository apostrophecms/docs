---
extends: '@apostrophecms/module'
---

# `@apostrophecms/harness`

<AposRefExtends :module="$frontmatter.extends" />

This module decides what AI can see and do in the site's content, what it must follow, and what gets recorded. The [built-in AI assistant](/reference/modules/assistant.md) and the [MCP server](/reference/modules/mcp.md) both work through it, so a change made by either one is checked and recorded the same way.

It provides:

- **The content tools:** searching, reading, creating and editing documents, registered on the [AI engine](/reference/modules/ai.md#tools) with the `content` tag.
- **The write path** every one of those tools uses: drafts, permissions, locks, and the check that refuses to overwrite a change the AI hasn't seen.
- **The change log,** which records every change made through the assistant or the MCP server, and which a revert takes back.
- **The instructions** sent to the model, including the guidance your site provides.

The module is registered in core and always on. It does nothing on its own: its tools run only when the assistant or the MCP server calls a model, or your own code does. Its alias is `apos.aposHarness`.

## Options

|  Property | Type | Description |
|---|---|---|
|`guidance` | String | Text about the whole site, sent to the model with every request, by the assistant and the MCP server alike. Plain text, not an i18n key. Defaults to none. |
|`publishAssistant` | Boolean | Whether the assistant may publish drafts with `publish_document`, as far as the editor may publish. Defaults to `true`. `false` removes the tool from the assistant only. It doesn't keep writes in the draft: types that publish on save or have no drafts still go live when written. |
|`publishMcp` | Boolean | The same for [MCP clients](/reference/modules/mcp.md). Defaults to `true`. `false` removes `publish_document` from the MCP server only. |

<AposCodeBlock>

```javascript
export default {
  options: {
    guidance: 'This is the site of a children\'s library. Write for parents, in plain language. Every event needs an age range.'
  }
};
```
  <template v-slot:caption>
    modules/@apostrophecms/harness/index.js
  </template>
</AposCodeBlock>

## Guidance on types and fields

These options go on other modules. The harness reads them and sends them to the model. Each one is plain text, sent as written. A value that isn't a string stops the site at startup.

### Type options

Page, piece and widget types take these options:

|  Property | Description |
|---|---|
|`aiWhen` | One line on when to use the type. Listed in the instructions with every request. |
|`aiHow` | Longer rules for working with the type. The instructions mark the type `(aiHow)`, and the model reads the rules with the `get_guidance` tool when it needs them. |
|`aiHowAssistant` | Rules for the assistant only, read after `aiHow`. |
|`aiHowMcp` | Rules for MCP clients only, read after `aiHow`. |

A widget type can have the same name as a page or piece type: an `article` piece type and its `article` widget, for example. Each one's options are read separately, and the instructions name the widget's line `article (widget)`, with `(page)` or `(piece)` on the other.

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    label: 'Article',
    aiWhen: 'News and blog posts. Not for evergreen pages.',
    aiHow: 'Keep the summary under 160 characters. Always set a main image.'
  }
};
```
  <template v-slot:caption>
    modules/article/index.js
  </template>
</AposCodeBlock>

### Field options

|  Property | Description |
|---|---|
|`aiHow` | How to fill the field. The model reads it with the type's fields, in place of the field's `help` or `htmlHelp`, which are written for editors. A field without an `aiHow` shows the model its `help` instead. |

### Field type options

A field type added with [`addFieldType()`](/guide/custom-schema-field-types.md) can have an `aiHow` of its own: how to fill every field of that type. The model reads it once, with the schema of any type that has such a field. A field's own `aiHow` adds to it.

## Doors and tags

The assistant and the MCP server are the harness's two doors. Each one selects tools from the AI engine by their tags: a tool that has any of the door's tags is offered, unless it also has a tag the door refuses. The `assistant` door selects `content` and `assistant` and refuses `mcp`. The `mcp` door selects `content` and `mcp` and refuses `assistant` and `browser`.

Two more rules apply after the tags. The `mcp` door never offers an agent tool (`kind: 'agent'`), one that runs the site's own AI: an MCP client brings its own model. And a door whose publish option, [`publishAssistant` or `publishMcp`](#options), is `false` doesn't offer `publish_document`.

| A tool tagged… | The assistant | MCP clients |
| --- | --- | --- |
| `content` | ✓ | ✓ |
| `assistant`, with or without `content` | ✓ | |
| `mcp`, with or without `content` | | ✓ |
| `browser`, with `content` or `assistant` | ✓ | |
| none of `content`, `assistant` or `mcp` | | |

The tags only decide which tools a model is offered. No content tool allows or refuses a call by the door's name.

## Content tools

| Tool | What it does |
| --- | --- |
| `search_content` | Finds documents by keyword, by type, or both, in one locale, including images in the media library. |
| `get_document` | Reads one document: an outline of its fields and areas, the values of chosen fields, or its version history. |
| `get_page_tree` | Lists the page tree from the home page or from a given page. |
| `find_references` | Lists the documents that point at a document, for example where an image is used. |
| `get_changes` | What changed in a document since it was last published, since a version, or in one request, with who changed it and whether AI did. |
| `list_types` | Lists the page, piece and widget types, and how each type goes live. |
| `get_schema` | Returns the fields of document and widget types, with their constraints and `aiHow`. |
| `get_guidance` | Returns the `aiHow` of types the instructions mark. |
| `create_page` | Creates a page at a chosen place in the page tree. |
| `create_piece` | Creates a piece. |
| `update_document` | Changes fields of one or more documents, including a single widget or array item. |
| `publish_document` | Publishes drafts. The model is told to use it only when the user asks. |
| `add_widgets` | Adds widgets to an area. |
| `move_widgets` | Moves widgets within a document. |
| `copy_widgets` | Copies widgets into an area of the same document or another. |
| `remove_widgets` | Removes widgets from a document. |

On a site with more than one locale, `@apostrophecms/ai-localize` adds three more with the `content` tag: `get_localization`, `localize_document` and `record_localization`.

Each door adds tools of its own. See the [assistant guide](/guide/ai-assistant.md#what-the-assistant-can-do) and the [MCP server guide](/guide/mcp-server.md#what-a-connected-client-can-do).

To replace a content tool, register one with the same name on the AI engine. To remove one, use [`apos.ai.removeTool()`](/reference/modules/ai.md#removetool-name).

## How writes are checked

Every content tool that writes goes through [`writeDocuments()`](#async-writedocuments-req-targets). For each document, it:

- **writes to the draft,** except in types that publish on save or have no drafts, where the write is live;
- **checks the user's permissions,** with [`apos.ai.can()`](/reference/modules/ai.md#can-req-action-docortype-mode), which also refuses users and permission groups whatever the user's role;
- **takes the document's lock,** so a document someone is editing is refused;
- **applies the type's own patch,** refusing a change that would be silently dropped;
- **marks the change as made by AI;**
- **refuses a document saved since the model last read or wrote it,** and says who saved it.

The last check, and the change log, apply only when the write runs for a door: the assistant, the MCP server, or code that sets a door context. A write from your own `apos.ai.generate()` call, without a door, gets every other check but isn't recorded in the change log.

## The change log

Every save made through a door is recorded in the `aposAiChanges` collection: one entry per document a request changed, with what changed, who asked, and whether AI made the change. A publish is recorded as an entry of its own.

The `get_changes` tool reads the change log, and a revert takes changes back from it. A revert:

- puts back each change that nobody has edited since, and reports the ones it keeps;
- removes documents the request created, unless they've been published, edited, given child pages or used elsewhere since;
- never takes a publish back: what was published stays live.

How long entries are kept depends on the door:

- **The assistant's** are kept as long as their chat. Deleting a chat deletes them. See [`chatExpireAfter`](/reference/modules/assistant.md#options).
- **The MCP server's** expire after [`changeLogExpireAfter`](/reference/modules/mcp.md#options), 60 days by default.

## Featured methods

These methods are on `apos.aposHarness`.

### `async writeDocuments(req, targets)`

Writes changes to documents with every check the content tools use. Use it in a [custom tool](/guide/ai-assistant.md#adding-a-tool) that changes content, so the change is checked, recorded and revertable like the standard tools' changes.

```javascript
const { written, refused } = await self.apos.aposHarness.writeDocuments(req, [
  {
    _id: args._id,
    patch: { title: args.title }
  }
]);
```

Each target is `{ _id, patch }`:

- `_id` names the document in any mode, or by its `aposDocId` in the locale of `req`.
- `patch` is a patch as the [REST API's `PATCH` route](/reference/api/pieces.md#patch-api-v1-piece-name-id) takes it. It can also be an async `(doc, manager, req)` function that builds the patch from the current draft, and can throw `invalid` to refuse the document. It may return an array of patches, applied in order.

Targets that name the same document are written together, in one save. Each document is written separately, so a refused document doesn't stop the others.

It returns:

- `written`: one `{ _id, title, type, locale, published, notice, doc }` per document saved. `notice` says whether the change is live or waiting in the draft. `doc` is the saved draft.
- `refused`: one `{ _id, title, reason, message }` per document refused. `reason` is `notfound`, `forbidden`, `locked`, `invalid` or `changed`. `message` explains it for the model. A `locked` refusal also has `lockedBy`, and a `changed` one `savedBy`: the other user's name, or `null` when it's the same user.

### `async publishDocuments(req, ids)`

Publishes documents, in the order given, with the permission checks for editing and publishing. A page is refused until its parents are published. The publication isn't marked as made by AI: it puts the draft live as it is, at the user's request.

It returns `{ published, refused }`. Each published document has a `status`: `published`, `unchanged` when the live version already matched the draft, or `alwaysLive` for a type that publishes on save. Refusals are as for `writeDocuments()`.

### `getDoor(req)`

Returns the door context of a request, or `null` outside a door. Its `door` property is `'assistant'` or `'mcp'`. A tool handler can use it to behave differently for each door:

```javascript
async handler(req, args) {
  const door = self.apos.aposHarness.getDoor(req)?.door;
  // …
}
```

### `getDoorTools(door)`

Returns the tool definitions a door offers the model, sorted by name: `'assistant'` or `'mcp'`. This is the door's whole list, after its tags, the kinds it refuses and its publish option: the assistant and the MCP server offer these tools and no others. Call it once the site has started.

### `getInstructions(req, [sections])`

Returns the instructions sent to the model, in their fixed order: the base instructions, then what the site provides (see `getSiteInstructions()`), then `sections`, an array of strings. The doors use it for their own instructions.

### `getSiteInstructions(req)`

Returns what the site tells the model, or `null` when it tells it nothing: the `guidance` option, then each type's `aiWhen`, with types that have an `aiHow` marked. Use it in your own `apos.ai.generate()` calls when the model needs to know the site:

```javascript
const result = await self.apos.ai.generate(req, {
  system: [
    'You suggest titles for new articles.',
    self.apos.aposHarness.getSiteInstructions(req)
  ].filter(Boolean).join('\n\n'),
  messages: [ { role: 'user', content: req.body.text } ]
});
```

### `getTypeGuidance(type, [door], [kind])`

Returns a type's `aiHow`, followed by the door's own rules (`aiHowAssistant` or `aiHowMcp`), or `null` when there are none. Without a door, returns `aiHow` alone.

`kind` is `'page'`, `'piece'` or `'widget'`. It matters only when a widget type has the same name as a page or piece type. Without it, the page or piece type's guidance is returned.

## Module tasks

### `list-tools`

Full command: `node app @apostrophecms/harness:list-tools [--door=assistant|mcp]`

Lists the tools a door offers the model, with the size of each definition. Without `--door`, lists every door's. The list is the one the door's clients get, so `publish_document` is left out when the door's [publish option](#options) is `false`.

### `print-instructions`

Full command: `node app @apostrophecms/harness:print-instructions [--door=assistant|mcp]`

Prints the instructions a door sends the model, with their size: the base instructions, your `guidance`, and each type's `aiWhen`. Without `--door`, prints every door's. Each door adds its own sections after these, which this task doesn't print.

## Related documentation

- [Setting up and extending the AI assistant](/guide/ai-assistant.md)
- [Connecting AI clients to the MCP server](/guide/mcp-server.md)
- [`@apostrophecms/assistant`](/reference/modules/assistant.md)
- [`@apostrophecms/mcp`](/reference/modules/mcp.md)
- [`@apostrophecms/ai`](/reference/modules/ai.md): the AI engine, and registering tools
