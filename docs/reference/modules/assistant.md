---
extends: '@apostrophecms/module'
---

# `@apostrophecms/assistant`

<AposRefExtends :module="$frontmatter.extends" />

This module is ApostropheCMS's built-in AI assistant: a chat panel in the admin UI where editors ask, and the assistant reads and edits the site's content for them. Every change is checked against the editor's permissions, saved as a draft except in types that are live on save, marked as made by AI, and can be reverted.

The assistant is off by default. To turn it on, set the module's top-level `enabled` property to `true`, beside `options` rather than inside it:

```javascript
modules: {
  '@apostrophecms/assistant': {
    enabled: true
  }
}
```

Without it, the module isn't loaded: `apos.aposAssistant` doesn't exist, and its admin UI code isn't built. It also runs only when the [AI engine](/reference/modules/ai.md) is active, with at least one provider configured. Until then it adds no routes, no admin bar button, no browser data and no database collections.

The module is registered in core. There's nothing to install. Its alias is `apos.aposAssistant`.

For setting it up, guiding it and extending it, see [Setting up and extending the AI assistant](/guide/ai-assistant.md).

## Options

Every option is checked at startup. An invalid value stops the site with a message naming the option.

|  Property | Type | Description |
|---|---|---|
|`effort` | String | The [effort level](/reference/modules/ai.md#effort) requests run on. Defaults to the engine's default level. |
|`titleEffort` | String | The effort level used to name a chat after its first request. `'none'` names chats without a model call. Defaults to `'low'`. |
|`delegationEffort` | String | The effort level of a research task handed to a separate read-only assistant, and of image descriptions, when the model names no level. Defaults to `'low'`. |
|`summaryEffort` | String | The effort level used to summarize the older part of a long chat. Defaults to the chat's own level. |
|`maxSteps` | Integer | The most model steps one request may take. Defaults to `30`. |
|`delegationMaxSteps` | Integer | The most model steps one research task may take. Defaults to `15`. |
|`maxDocsWithoutConfirm` | Integer | A change to more documents than this, in one step, asks the editor first. Widgets and fields in one document count as one document. `0` never asks. Defaults to `5`. See [`addGate()`](#addgate-toolname-name-predicate). |
|`contextLimit` | Integer | The most tokens a chat gives the model, or the model's own context window when that's smaller. Defaults to `250000`. |
|`contextThreshold` | Integer | The percentage of `contextLimit` past which a long chat is shortened: older reads are cleared, then older requests are summarized. From `10` to `90`. `contextLimit` times this percentage must be at least 20,000 tokens. Defaults to `75`. |
|`attachmentMaxBytes` | Integer | The largest image, PDF, SVG or HTML file an editor can attach, in bytes. Defaults to 8 MB (`8388608`). |
|`attachmentMaxTextBytes` | Integer | The largest CSS, JSON, design tokens or Markdown file an editor can attach, in bytes. Defaults to 2 MB (`2097152`). |
|`attachmentMaxCount` | Integer | The most files one message can carry. Defaults to `4`. |
|`genImageCount` | Integer | How many images each round of image generation offers the editor to pick from. Defaults to `4`. |
|`chatExpireAfter` | Integer | Seconds after a chat's last request until it's deleted, with its files and its change log entries. `0` keeps chats until their owner deletes them. Defaults to `0`. |
|`usageDisplay` | String | The token counts editors see: `'tokens'` or `'none'`. Defaults to `'tokens'`. |
|`modelDisplay` | Boolean | `true` names the provider and model under each reply. Defaults to `false`. |
|`stepDisplay` | String | What an editor sees when they open a step of a request: `'summary'`, what it worked on; `'data'`, the tool's arguments and result, for developers; or `'all'`, both. Defaults to `'summary'`. |
|`screenWait` | Integer | Milliseconds a step that changes the editor's screen waits for another change to the screen to finish, before it's refused. Defaults to `15000`. |

Every effort option must name a level in the engine's effort table. The site stops at startup with the list of levels if one doesn't. In [mock mode](/reference/modules/ai.md#mock-mode-and-testing) with no provider configured, the levels aren't checked.

### Attached files

Editors can attach these files to a message, if they have the right to upload files:

- **Images:** PNG, JPEG, GIF and WebP. AVIF and HEIC images are converted to PNG.
- **Documents:** PDF, SVG and HTML.
- **Text:** CSS, JSON or `.tokens` design tokens, and Markdown.

Images and PDFs are offered only when the provider of the request's effort level accepts them.

## Featured methods

These methods are on `apos.aposAssistant`. Call the ones that add or remove something in a module's `init`. With the assistant turned off, `apos.aposAssistant` doesn't exist, so call them as `self.apos.aposAssistant?.addGate(...)`, or from the project-level `modules/@apostrophecms/assistant/index.js`, where they're methods of `self`.

### `getPermission()`

Returns the permission a user needs to use the assistant, as `{ action, type }`, where `type` is optional. The assistant's button in the admin bar, its browser data and its routes all check it, in draft mode. Defaults to `{ action: 'view-draft' }`: contributors, editors and admins.

To require another permission, extend it at project level:

<AposCodeBlock>

```javascript
export default {
  extendMethods(self) {
    return {
      getPermission(_super) {
        // Only users who can publish pages
        return {
          action: 'publish',
          type: '@apostrophecms/page'
        };
      }
    };
  }
};
```
  <template v-slot:caption>
    modules/@apostrophecms/assistant/index.js
  </template>
</AposCodeBlock>

The assistant still works with each user's own permissions. This only decides who can open it.

### `addGate(toolName, name, predicate)`

Makes the assistant ask the editor before calls of the tool `toolName`. `predicate` decides whether a call asks:

```javascript
self.apos.aposAssistant?.addGate('send_newsletter', 'largeAudience', async (args, context) => {
  return args.audience === 'everyone';
});
```

`args` are the call's arguments, already validated. `context` has:

| Property | Description |
|---|---|
| `req` | The editor's request. |
| `documentCount` | How many documents the call would change, at least `1`. |
| `ids` | The ids of the documents the call names. |
| `getScreen()` | An async function returning what the editor has on screen, or `null`. |

The predicate returns `false` to let the call run, or `true` to ask with the standard confirmation. To word the confirmation yourself, it returns an object, every key optional:

| Property | Description |
|---|---|
| `title` | The heading, as `{ key, values }`: an i18n key and its interpolation values. |
| `text` | One line, or an array of lines, shown only with a `title`. Each is `{ key, values }`, or `{ list: [ ... ] }`: untranslated names, joined as a list in the admin UI's language. A value in `values` that's an array is joined the same way. |
| `approve` | The i18n key of the button that approves. |
| `alternatives` | Extra buttons, each `{ name, label, message }`. `label` is an i18n key. Choosing one declines the call, and the assistant reads `message` as what to do instead. |

A tool can have several gates. The first one that fires asks, the tool's own gates before the built-in `documentCount`. A gate added under a name the tool already has replaces it, including the built-in ones.

Two gates are built in:

- **`documentCount`,** on every write tool (an `action` tagged `content`): fires when the call would change more documents than `maxDocsWithoutConfirm`.
- **`publish`,** on `publish_document`: fires every time.

Gates apply to the assistant only. MCP clients rely on their own approval prompts.

### `removeGate(toolName, [name])`

Removes the gate `name` from a tool, including a built-in one:

```javascript
self.apos.aposAssistant?.removeGate('publish_document', 'publish');
```

Without a `name`, removes every gate on the tool, `documentCount` included. Gates added later still apply.

### `addBrowserTool(definition)`

Registers a tool that runs on the editor's screen, in the browser tab that sent the request. The run waits while the browser runs it, then continues with the outcome and the screen after it. The browser half is an executor registered under the same name with [`apos.aposAssistant.browserTools.add()`](#apos-aposassistant-browsertools-add-name-executor).

The tool is registered on the [AI engine](/reference/modules/ai.md#tools) with the tags `assistant` and `browser`, so MCP clients never see it. Registering one under an existing name replaces it.

| Property | Required | Description |
|---|---|---|
| `name` | ✓ | The tool's name, shared with its browser executor. |
| `description` | ✓ | What the model reads to decide when to use it. |
| `screenEffect` | ✓ | `'keeps'` for a tool that leaves the editor where they are, such as one that only reads, or writes into an editing dialog already open. `'changes'` for one that takes them somewhere else. A tool that changes the screen waits up to `screenWait` for any other change to the screen to finish. |
| `input` | ✓ | The JSON Schema of the model's arguments. |
| `label` | | What the chat shows for the step. May be an i18n key. |
| `schema` | | The JSON Schema of the executor's own result fields: an object with `properties`. By default, an answer with a field it doesn't declare is refused. Every result also has `executed` and `reason`, which the executor returns, and `answered` and `screen`, which the assistant adds. |
| `prepare` | | An async `(req, args)` function that checks a call on the server before it reaches the browser, and returns the arguments the executor receives. Throw `aiToolError` to refuse the call with a message the model reads. Defaults to the model's arguments as they are. |
| `whenHidden` | | The result while the editor's browser tab is hidden, since a hidden tab runs nothing. Must include `executed`. Defaults to `{ executed: false, reason: 'the user is in another browser tab' }`. |
| `accept` | | A `(req, ask, answer)` function that turns the browser's answer into the result the model reads. Defaults to the answer as it is. |
| `maxResultChars` | | The result's size budget, as for [any tool](/reference/modules/ai.md#the-definition). |
| `summary` | | What the chat shows a call did, as for the content tools. |

### `addWidgetOperation(name, operation)`

Adds an entry to every widget type's **More options** menu, for one widget or several. Choosing it opens the assistant with a prompt in the message box and the widgets selected, for the editor to finish and send.

```javascript
self.apos.aposAssistant?.addWidgetOperation('simplify', {
  label: 'my-site:simplifyWidgets',
  icon: 'pencil-icon',
  prompt: 'my-site:simplifyWidgetsPrompt'
});
```

| Property | Required | Description |
|---|---|---|
| `label` | ✓ | The menu entry's i18n key. |
| `prompt` | ✓ | The prompt's i18n key, translated into the admin UI's language. It receives `count`, the number of widgets, so it can have plural forms. The cursor goes where the translation has <span v-pre>`{{ caret }}`</span>, or at the end. |
| `icon` | | The name of a registered icon. |

On a site with more than one locale, the assistant adds one entry itself, `assistantLocalize`, to localize the selected widgets.

## Browser API

### `apos.aposAssistant.browserTools.add(name, executor)`

Registers the browser half of a tool added with [`addBrowserTool()`](#addbrowsertool-definition). Call it in a file in a module's `ui/apos/apps` folder. `apos.aposAssistant` exists only when the assistant is on, so check for it first:

```javascript
export default () => {
  if (!window.apos.aposAssistant) {
    return;
  }
  apos.aposAssistant.browserTools.add('open_booking_calendar', async (args, context) => {
    // …act on the page…
    return { executed: true };
  });
};
```

The executor is an async `(args, context)` function. `args` are the arguments as `prepare` returned them on the server. `context` has:

| Property | Description |
|---|---|
| `screen` | What the editor has on screen now. |
| `request` | The request being answered. |
| `ask` | The stored ask for this call. |
| `stopped()` | Whether the editor stopped the request since the executor started. Check it before acting again after a wait. |
| `release(status)` | Lets the next step start, for an executor that has finished acting and is only waiting on the editor, such as for them to close a dialog. The chat shows `status`, an i18n key, meanwhile. |

It returns `executed`, a `reason` when it didn't act, and the tool's own fields. Returning `null` leaves the call to the next page that loads, for an executor that navigates away.

Executors run one at a time. Registering one under an existing name, including the assistant's own, replaces it.

## Module tasks

Each task needs the assistant to be on.

### `tool-usage`

Full command: `node app @apostrophecms/assistant:tool-usage`

Counts, across stored requests, how many requests used each tool and how many times it was called. A tool no longer registered is marked "retired". Useful for deciding which tools to keep, and whether the model finds yours.

### `expire-chats`

Full command: `node app @apostrophecms/assistant:expire-chats`

Deletes the chats past `chatExpireAfter`, finishes deletes that were interrupted, and removes files left behind. The site already does this once an hour while it runs. The task does it on demand.

### `export-chats`

Full command: `node app @apostrophecms/assistant:export-chats --user=<username or id> --dir=<directory>`

Exports one user's chats, with their files, into an empty or new directory. Useful for a data request: nobody can browse other users' chats from the admin UI.

### `delete-chats`

Full command: `node app @apostrophecms/assistant:delete-chats --user=<username or id>`

Deletes one user's chats, with their requests, files and change log entries. A chat that's busy with a request or a revert is skipped and counted. Run the task again once it ends.

## Database collections

When the assistant is on, it creates these collections:

| Collection | Holds |
|---|---|
| `aposChats` | Each editor's chats. |
| `aposChatRequests` | The requests in each chat, with their steps. |
| `aposChatReverts` | The reverts of requests. |
| `aposChatAttachments` | The records of attached and generated files. The files are in uploadfs, under `/apos-ai`. |

The change log, `aposAiChanges`, belongs to [`@apostrophecms/harness`](/reference/modules/harness.md), and is shared with the MCP server.

## Related documentation

- [Setting up and extending the AI assistant](/guide/ai-assistant.md)
- [`@apostrophecms/harness`](/reference/modules/harness.md): site-wide guidance, and the content tools both the assistant and MCP clients use
- [`@apostrophecms/ai`](/reference/modules/ai.md): providers, effort levels and registering tools
- [`@apostrophecms/mcp`](/reference/modules/mcp.md): the MCP server
