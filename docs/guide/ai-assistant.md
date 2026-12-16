---
title: "Setting up and extending the AI assistant"
description: "Turn on ApostropheCMS's built-in AI assistant, teach it about your site's content, and extend it with your own tools, approval gates and browser actions."
---

# Setting up and extending the AI assistant

ApostropheCMS includes an AI assistant: a chat panel in the admin UI where editors ask for what they want, and the assistant finds, reads and edits the site's content for them. It can build a draft page from pasted text, update pieces, work on the widgets an editor selected, fill in an editing dialog that's open, generate images and localize content.

ApostropheCMS doesn't include an AI model. You bring your own: you configure one or more AI providers on the [AI engine](/reference/modules/ai.md), such as Anthropic, OpenAI, Google or Amazon Bedrock, with your own API keys. The provider bills you directly for what the assistant uses, and the content the assistant works on is sent to that provider.

What the assistant can do depends on the providers and models you choose:

- **Generating images** needs a provider that generates images, such as OpenAI or Google, set as the engine's [`image`](/reference/modules/ai.md#image) route. Anthropic and Bedrock don't generate images.
- **Reading attached images and PDFs** needs a model that accepts them.
- **Translating** uses your translation service, such as DeepL, when the [automatic translation extension](https://apostrophecms.com/extensions/automatic-translation) is set up, instead of the assistant's model. See [What the assistant can do](#what-the-assistant-can-do).
- **How well it works,** and how much it costs, depends on the models you route it to. See [Choosing the model](#choosing-the-model).

The assistant shares its content tools with the [MCP server](/guide/mcp-server.md), so a change made by either one is checked and recorded the same way. MCP clients bring their own model too, from outside the site.

::: info
**The assistant can only do what the editor can do.** Every tool call runs with that editor's permissions. A contributor's assistant can't publish, an editor's can't touch types the editor can't edit, and the assistant can never read or change users and permission groups.
:::

## Turning it on

The assistant is off by default. It needs two things:

- **An active AI engine.** At least one provider configured on [`@apostrophecms/ai`](/reference/modules/ai.md#quick-start).
- **`enabled: true`** on `@apostrophecms/assistant`, at the top level of its configuration, beside `options` rather than inside it.

<AposCodeBlock>

```javascript
import apostrophe from 'apostrophe';

apostrophe({
  root: import.meta,
  shortName: 'example-site',
  modules: {
    '@apostrophecms/ai': {
      options: {
        providers: {
          anthropic: {}
        }
      }
    },
    '@apostrophecms/assistant': {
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

With the key in the environment (`APOS_ANTHROPIC_KEY` for Anthropic), that's a complete setup: the next time an editor logs in, the assistant's button is in the admin bar.

The engine supports [Anthropic](/reference/modules/ai-adapter-anthropic.md), [OpenAI](/reference/modules/ai-adapter-openai.md), [Google](/reference/modules/ai-adapter-google.md), any [OpenAI-compatible service](/reference/modules/ai-adapter-openai-compatible.md), and [Amazon Bedrock](/reference/modules/ai-adapter-bedrock.md). Each provider's page covers its key, models and settings.

Without `enabled: true`, the assistant module isn't loaded at all: `apos.aposAssistant` doesn't exist, and none of the assistant's code is added to the admin UI build. With `enabled: true` but no active AI engine, it loads but stays off quietly: it adds no routes, no button and no database collections. If an option is invalid, the site stops at startup with a message naming it.

If you put `enabled` inside `options` by mistake, the module stays off, and the site logs a warning that shows where it goes.

::: tip
To work on the assistant without a provider or a key, start the site with `APOS_AI_MOCK=1`. A built-in mock answers every call. See [Mock mode and testing](/reference/modules/ai.md#mock-mode-and-testing).
:::

### Who can use it

Every user who can view drafts: by default, contributors, editors and admins. Other users don't get the assistant's button, and its routes refuse them. The assistant works with each user's own permissions, and each user sees only their own chats. Attaching files to a chat also needs the right to upload files.

To require a different permission, extend the assistant's [`getPermission()`](/reference/modules/assistant.md#getpermission) method.

### Choosing the model

The assistant asks the engine for an [effort level](/reference/modules/ai.md#effort), and the engine decides which provider and model that is. By default, requests run on the engine's default level, and smaller jobs, such as naming a chat or describing an image, run on `low`.

To run requests on another level, name it:

<AposCodeBlock>

```javascript
modules: {
  '@apostrophecms/assistant': {
    enabled: true,
    options: {
      effort: 'high'
    }
  }
}
```
  <template v-slot:caption>
    app.js
  </template>
</AposCodeBlock>

The level must exist in the engine's effort table, or the site stops at startup with the list of levels it has.

### Changing the defaults

The module has many options, but here are the ones you're most likely to change:

| Option | Default | What it does |
| --- | --- | --- |
| `maxDocsWithoutConfirm` | `5` | A change to more documents than this, in one step, asks the editor first. `0` never asks. |
| `chatExpireAfter` | `0` | Seconds after a chat's last request until it's deleted. `0` keeps chats until their owner deletes them. |
| `usageDisplay` | `'tokens'` | `'none'` hides the token counts editors see. |
| `modelDisplay` | `false` | `true` names the provider and model under each reply. |
| `attachmentMaxBytes` | 8 MB | The largest file an editor can attach. |

For every option, see the [`@apostrophecms/assistant`](/reference/modules/assistant.md#options) module reference.

## What the assistant can do

The assistant has three groups of tools:

- **Content tools,** shared with the MCP server: searching, reading, creating and editing pages and pieces, adding, moving, copying and removing widgets, publishing, reading the page tree, finding where a document is used, and reading what changed. The [MCP server guide](/guide/mcp-server.md#what-a-connected-client-can-do) describes each one.
- **Tools that work on the editor's screen:** reading what's on screen, going to a page, opening an editing dialog, showing widgets on the page, and reading and changing what an open editing dialog holds.
- **Tools of its own:** asking the editor a question, asking them to confirm, showing a plan, reading attached files, describing images, generating images, saving images to Media, and handing a research task to a separate read-only assistant.

On a site with more than one locale, it can also localize content: translate a page or piece into another locale, find what changed in the original since a translation was last brought up to date, and translate just the widgets an editor selected.

If the site uses the [automatic translation extension](https://apostrophecms.com/extensions/automatic-translation) (`@apostrophecms-pro/automatic-translation`) with a translation provider configured, the assistant sends the text to that provider, such as DeepL, and writes what comes back. It's the same service the **Localize** dialog translates with, and the assistant's own model doesn't change its wording. Without the extension, the assistant's model translates.

To list the tools exactly as your site offers them, with the size of each definition, run:

```bash
node app @apostrophecms/harness:list-tools --door=assistant
```

### Drafts, publishing and approvals

- **Writes go to the draft.** An editor reviews them before they go live.
- **Publishing happens only when the editor asks,** and the assistant asks them to confirm every time. It can only publish types the editor may publish. To take publishing away from the assistant, set the [`publishAssistant`](/reference/modules/harness.md#options) option of `@apostrophecms/harness` to `false`. Writes to types that are live as soon as they're written still go live.
- **Some types are live as soon as they're written:** images, Global Styles, and any type that publishes on save or has no drafts (`localized: false`).
- **A change to many documents asks first.** When one step would change more documents than [`maxDocsWithoutConfirm`](/reference/modules/assistant.md#options), the editor sees the list and approves or declines it. Widgets and fields in one document count as one document.
- **No tool archives or deletes a document, or moves a page to another place in the page tree.** It can place a page it creates, and move widgets.

Every write result tells the assistant whether the change is live or waiting in the draft, and it tells the editor.

### Protecting other people's work

- **A document someone else is editing can't be written.** The assistant is told who holds it.
- **A document open in the editor's own editing dialog is changed in that dialog,** not saved behind it. The editor sees the change and saves or cancels it as usual.
- **A document saved since the assistant read it is refused.** The assistant reads it again, and asks before overwriting another user's change.

### Taking it back

Every change the assistant makes is in the change log, marked as made by AI, under the editor's name. An editor can revert any request from the chat:

- Each change that nobody has edited since is put back. Changes edited since are kept, and the revert says which.
- Documents the request created are removed, unless they've been published, edited, given child pages or used elsewhere since.
- A publish is never taken back: what was published stays live.

On the page being edited, the assistant's changes are also undo steps.

## Guiding the assistant

The assistant works best when it knows your site's content: what each kind of page, piece and widget is for, and the rules for filling it in.

Every request the assistant sends to the model starts with its **instructions**, also called the system prompt. The model reads them before the editor's message. They begin with fixed text on how to work with the tools, followed by the guidance your site provides.

You can add guidance at three levels: the whole site, a type, and a field.

**The whole site**

- **The `guidance` option of `@apostrophecms/harness`:** text about the site as a whole. It's part of the instructions on every request, for the assistant and MCP clients alike.

**A type**

A type is a module that defines one kind of content: a page type such as `default-page`, a piece type such as `article`, or a widget type such as `@apostrophecms/image-widget`. These options go in the type's `options`:

- **`aiWhen`:** one line on when to use the type. It's in the instructions on every request, next to the type's name, so the model sees it when it chooses which type to create or add.
- **`aiHow`:** longer rules for working with the type. To keep the instructions short, they're not included there. The instructions only note that the type has rules, and the assistant reads them with the `get_guidance` tool before it works with the type.
- **`aiHowAssistant`:** rules for the assistant only, read after `aiHow`. Use it for advice that only makes sense for the assistant, for example about working on the screen. `aiHowMcp` does the same for MCP clients.

**A field**

A field is one entry in a type's `fields`, such as a heading or a link. A field takes its own `aiHow` option, separate from the type's:

- **`aiHow`:** how to fill that one field. The assistant reads it with the type's fields, in place of the field's `help`, which is written for editors.

All of these are plain text, sent to the model as written. They aren't i18n keys.

Site-wide guidance goes on `@apostrophecms/harness`, the module behind both the assistant and the MCP server:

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

Guidance for a type and for its fields goes in the type's own module. In this widget type, the `aiHow` under `options` covers the whole widget, and the one on `heading` covers that field only:

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/widget-type',
  options: {
    label: 'Call to action',
    aiWhen: 'One per page at most, near the end. Not for navigation.',
    aiHow: 'The heading is a short promise to the reader. The button names the action, such as "Book a visit", never "Click here".',
    aiHowAssistant: 'If the editor selected a section, put it after that section.'
  },
  fields: {
    add: {
      heading: {
        type: 'string',
        label: 'Heading',
        aiHow: 'Six words or fewer. No exclamation marks.'
      },
      buttonUrl: {
        type: 'url',
        label: 'Button link'
      }
    }
  }
};
```
  <template v-slot:caption>
    modules/cta-widget/index.js
  </template>
</AposCodeBlock>

A custom field type, one you add with `addFieldType()`, can also have an `aiHow` of its own, for every field of that type. A field's own `aiHow` adds to it. See [Custom schema field types](/guide/custom-schema-field-types.md).

To see the instructions as the assistant receives them, run:

```bash
node app @apostrophecms/harness:print-instructions --door=assistant
```

This prints the part shared with the MCP server: the base instructions, your `guidance`, and each type's `aiWhen`. The assistant adds its own sections after them.

### Writing good guidance

- **Write rules the model can check.** "Summaries are under 160 characters" works better than "keep summaries short".
- **Say when not to use a type.** `aiWhen` decides which type the assistant picks, so the cases to avoid matter as much as the ones to use.
- **Put the rules where they apply.** A rule about one widget belongs in that widget's `aiHow`, which is read only when it's needed, not in the site-wide guidance, which is sent with every request.
- **Don't repeat what the schema says.** The assistant already reads each field's type, whether it's required, its choices and its limits.

## Adding your own tools

Every tool the assistant uses is a tool on the [AI engine](/reference/modules/ai.md#tools), registered with `self.apos.ai.addTool()`. You can add your own, replace a standard one, or remove one.

### Which tools the assistant sees

Each tool's definition has a `tags` key: an array of strings, such as `tags: [ 'content' ]` in the [example below](#adding-a-tool). Three tags decide who sees the tool. The assistant offers every tool tagged `content` or `assistant`, and MCP clients get every tool tagged `content` or `mcp`:

| `tags` includes… | The assistant | MCP clients |
| --- | --- | --- |
| `content` | ✓ | ✓ |
| `assistant`, with or without `content` | ✓ | |
| `mcp`, with or without `content` | | ✓ |
| none of `content`, `assistant` or `mcp` | | |

So most tools need just one of the three: `content` for both, or `assistant` or `mcp` for one. A tool tagged `mcp` never reaches the assistant, and one tagged `assistant` never reaches MCP clients, whatever other tags it has. Any other tags are yours to choose, for grouping tools in your own code, and the assistant ignores them. A tool with none of the three is still on the engine for your own `generate()` calls, but neither the assistant nor MCP clients see it.

The tag also decides whether the assistant's research helper can use a tool. That's the separate read-only assistant it hands research tasks to. The helper gets every tool tagged `content` with `kind: 'query'`, but not tools tagged `assistant`. So tag a lookup tool, like the one below, `content` if the helper should be able to use it.

You'll see a `browser` tag on the assistant's screen tools. You never add it yourself: [`addBrowserTool()`](#browser-tools) adds it, and it keeps those tools from MCP clients, which have no editor's screen to run them on.

### Adding a tool

Register tools in a module's `init`:

<AposCodeBlock>

```javascript
export default {
  init(self) {
    self.apos.ai.addTool({
      name: 'get_event_capacity',
      label: 'Event capacity',
      description: 'How many seats an event has, and how many are booked. Use it before ' +
        'writing anything that says whether an event is full.',
      kind: 'query',
      // Offered to the assistant and to MCP clients
      tags: [ 'content' ],
      input: {
        type: 'object',
        properties: {
          _id: { type: 'string', description: 'The event\'s id' }
        },
        required: [ '_id' ],
        additionalProperties: false
      },
      async handler(req, { _id }) {
        const event = await self.apos.modules.event.find(req, { _id }).toObject();
        if (!event) {
          throw self.apos.error('aiToolError', 'no event with that id');
        }
        const booked = await self.getBookingCount(event);
        return {
          seats: event.seats,
          booked
        };
      }
    });
  }
};
```
  <template v-slot:caption>
    modules/event-tools/index.js
  </template>
</AposCodeBlock>

A few rules matter more for the assistant than for other uses of the engine:

- **Write the `description` for the model.** It decides when the tool is used. Say what it returns and when to use it.
- **Check permissions in the handler.** The engine doesn't check them for you. Use `req`, as in the example, or [`self.apos.ai.can()`](/reference/modules/ai.md#permissions-in-handlers).
- **Throw `aiToolError` for anything the model can fix,** such as a bad id. The message goes back to the model.
- **Write content through the harness.** A tool that changes documents should call `self.apos.aposHarness.writeDocuments(req, targets)`, where each target is `{ _id, patch }`. It saves to the draft, checks the editor's permissions and locks, refuses a document saved since the assistant read it, and records the change in the change log, so the editor can revert it. A tool that saves documents itself gets none of this.

The [AI engine reference](/reference/modules/ai.md#addtool-definition) covers the whole definition: result schemas, kinds, size budgets and errors.

### Replacing or removing a tool

To replace a standard tool, register one with the same name. The last registration wins.

To remove a tool, so the model never sees it, call `removeTool()`:

<AposCodeBlock>

```javascript
export default {
  init(self) {
    // No image generation on this site
    self.apos.ai.removeTool('generate_image');
  }
};
```
  <template v-slot:caption>
    modules/ai-config/index.js
  </template>
</AposCodeBlock>

A removal wins whatever the module order: a tool registered later under a removed name is still never used.

Both calls must run before the site finishes starting. `init` is always early enough. Registering or removing a tool later stops the site with an error.

## Approval gates

A gate makes the assistant ask the editor before a tool runs. Approved, the call runs. Declined, nothing is written, and the assistant is told the editor said no.

Two gates are built in:

- **`documentCount`,** on every write tool: asks when one call would change more documents than [`maxDocsWithoutConfirm`](/reference/modules/assistant.md#options).
- **`publish`,** on `publish_document`: asks every time.

Gates are the assistant's only. MCP clients rely on their own approval prompts.

### Adding a gate

Call `addGate()` on the assistant with a tool name, a name for the gate, and a function that decides whether to ask. It receives the call's arguments, already validated, and returns `true` to ask:

<AposCodeBlock>

```javascript
export default {
  init(self) {
    self.apos.aposAssistant?.addGate('send_newsletter', 'alwaysAsk', () => true);
  }
};
```
  <template v-slot:caption>
    modules/newsletter/index.js
  </template>
</AposCodeBlock>

The `?.` matters: when the assistant isn't enabled, its module isn't loaded and `self.apos.aposAssistant` doesn't exist. The examples in this guide call the assistant this way, so the same code works on a site with the assistant turned off. Alternatively, put code that only extends the assistant in the project-level `modules/@apostrophecms/assistant/index.js`, where `self` is the assistant and the code runs only when it's on.

The function's second argument has more to decide with:

- `documentCount`: how many documents the call would change;
- `ids`: the ids of those documents;
- `req`: the editor's request;
- `getScreen()`: an async function that returns what the editor has on screen.

To word the confirmation yourself, return an object instead of `true`. The confirmation appears in the admin UI, so its wording comes from your [translation files](/guide/localization/static.md), in the editor's admin UI language. This gate asks only when a newsletter goes to more than one mailing list:

<AposCodeBlock>

```javascript
export default {
  // The strings below live in i18n/newsletter/*.json; `browser: true`
  // makes them available to the admin UI
  i18n: {
    newsletter: {
      browser: true
    }
  },
  init(self) {
    self.apos.aposAssistant?.addGate('send_newsletter', 'manyLists', (args) => {
      if (args.lists.length < 2) {
        return false;
      }
      return {
        title: { key: 'newsletter:confirmSendTitle' },
        text: [
          { key: 'newsletter:confirmSendSubject', values: { subject: args.subject } },
          { list: args.lists }
        ],
        approve: 'newsletter:send',
        alternatives: [
          {
            name: 'test',
            label: 'newsletter:sendTestInstead',
            message: 'The editor wants a test send to themselves first. Send it to the list "me".'
          }
        ]
      };
    });
  }
};
```
  <template v-slot:caption>
    modules/newsletter/index.js
  </template>
</AposCodeBlock>

<AposCodeBlock>

```json
{
  "confirmSendTitle": "Send this newsletter?",
  "confirmSendSubject": "\"{{ subject }}\" will go to these mailing lists:",
  "send": "Send",
  "sendTestInstead": "Send me a test first"
}
```
  <template v-slot:caption>
    modules/newsletter/i18n/newsletter/en.json
  </template>
</AposCodeBlock>

When the assistant asks to send "Spring hours" to three lists, the editor sees:

> **Send this newsletter?**<br>
> "Spring hours" will go to these mailing lists:<br>
> Members, Volunteers and Donors

along with a **Send** button and a **Send me a test first** button.

Each part of the object:

- **`title`:** the heading. `key` names a string in your translation files, written `namespace:name`.
- **`text`:** the lines under the heading, shown only when there's a `title`. Each line is one of two kinds:
  - **`{ key, values }`:** a translated string. `values` fills the string's <span v-pre>`{{ }}`</span> placeholders with what changes from call to call, such as the subject here. The wording stays in the translation file, and only the subject comes from the call.
  - **`{ list }`:** an array of names from your content, which aren't translated. The panel joins them in the editor's language, as in "Members, Volunteers and Donors". A value in `values` that's an array is joined the same way.
- **`approve`:** the key of the approving button's label.
- **`alternatives`:** extra buttons. Each one declines the call, and its `message`, written for the model rather than the editor, tells the assistant what to do instead.

Every key is optional. An object without a `title` asks with the standard confirmation.

A tool can have several gates: the first one that fires asks. A gate added under a name the tool already has replaces it, including the built-in ones.

### Removing a gate

<AposCodeBlock>

```javascript
// Never ask before publishing on this site
self.apos.aposAssistant?.removeGate('publish_document', 'publish');
```
  <template v-slot:caption>
    modules/ai-config/index.js
  </template>
</AposCodeBlock>

Without a gate name, `removeGate()` removes every gate on the tool, `documentCount` included. To turn off `documentCount` on every tool, set `maxDocsWithoutConfirm` to `0`.

## Browser tools

A browser tool is a step that happens on the editor's screen instead of on the server, such as going to a page or opening an editing dialog. The assistant's own screen tools work this way, and you can add your own. Each one has two halves:

- **On the server,** `addBrowserTool()` registers the tool with the model: its name, description and arguments.
- **In the browser,** an executor with the same name performs it on the live page and returns the outcome.

When the model calls a browser tool, the run waits. The editor's browser tab runs the executor and answers with the outcome and the screen after it, and the run continues.

### The server half

<AposCodeBlock>

```javascript
export default {
  init(self) {
    self.apos.aposAssistant?.addBrowserTool({
      name: 'open_booking_calendar',
      label: 'Open the booking calendar',
      description: 'Open the booking calendar over the page, at a given month, so the ' +
        'user can see which dates are free.',
      screenEffect: 'changes',
      input: {
        type: 'object',
        properties: {
          month: { type: 'string', pattern: '^\\d{4}-\\d{2}$', description: 'YYYY-MM' }
        },
        required: [ 'month' ],
        additionalProperties: false
      },
      schema: {
        type: 'object',
        properties: {
          freeDates: { type: 'array', items: { type: 'string' } }
        }
      }
    });
  }
};
```
  <template v-slot:caption>
    modules/booking/index.js
  </template>
</AposCodeBlock>

Each key of the definition:

- **`name`,** required, is the tool's name. The model calls the tool by it, and the executor in the browser is registered under the same name. Use 1 to 64 letters, digits, `_` or `-`, starting with a letter. Registering another tool with the same name replaces this one.
- **`label`,** optional, is what the chat shows the editor for the step, such as "Open the booking calendar". It can be an i18n key. The model never sees it. Without one, it comes from the name: `open_booking_calendar` shows as "Open Booking Calendar".
- **`description`,** required, is what the model reads to decide when to use the tool. Say what the tool does and when it helps, as in the example. Write it for the model, not for editors.
- **`input`,** required, describes the arguments the model passes when it calls the tool, as a [JSON Schema](https://json-schema.org/understanding-json-schema/), the same as for [any tool](/reference/modules/ai.md#addtool-definition). Here the model passes one argument, `month`, such as `"2027-03"`. The model reads each property's `description` to know what to pass. A call whose arguments don't match is refused before it reaches the browser, and the model is told why. Your executor receives the arguments as its first parameter.
- **`screenEffect`,** required, says what the tool does to the editor's screen: `'keeps'` for a tool that leaves the editor where they are, such as one that only reads. `'changes'` for one that takes them somewhere else, such as to another page or a dialog. A tool that changes the screen waits for anything else changing it to finish first.
- **`schema`,** optional, describes the extra fields your executor returns for the model to read, here `freeDates`. Declare every field you return: by default, an answer with an undeclared field is refused, and the assistant keeps waiting for one that matches.
- **`prepare`,** optional, is an async `(req, args)` function that checks a call on the server before it reaches the browser, and returns the arguments the executor gets. Throw `aiToolError` to refuse the call.
- **`whenHidden`,** optional, is the answer while the editor's browser tab is hidden, since a hidden tab runs nothing. By default the tool isn't run, and the model is told the editor is in another tab.

Three more optional keys, `accept`, `maxResultChars` and `summary`, are covered in the [assistant reference](/reference/modules/assistant.md#addbrowsertool-definition).

`addBrowserTool()` tags the tool `assistant` and `browser`, so MCP clients never see it.

### The browser half

Register the executor in a file in the module's [`ui/apos/apps` folder](/reference/modules/asset.md), which runs once in the admin UI. `apos.aposAssistant` only exists when the assistant is on, so check for it first:

<AposCodeBlock>

```javascript
// Your site's own code, not part of Apostrophe: it opens the booking
// calendar at a month and returns it, with the dates still free, or null
// when the page has no calendar
import { openBookingCalendar } from '../lib/booking-calendar.js';

export default () => {
  if (!window.apos.aposAssistant) {
    return;
  }
  apos.aposAssistant.browserTools.add('open_booking_calendar', async ({ month }, { stopped }) => {
    const calendar = await openBookingCalendar(month);
    if (!calendar) {
      return {
        executed: false,
        reason: 'the booking calendar is not on this page'
      };
    }
    if (stopped()) {
      return {
        executed: false,
        reason: 'the user stopped the request'
      };
    }
    return {
      executed: true,
      freeDates: calendar.freeDates
    };
  });
};
```
  <template v-slot:caption>
    modules/booking/ui/apos/apps/BookingBrowserTools.js
  </template>
</AposCodeBlock>

An executor is an async `(args, context)` function. `args` are the arguments the model passed, checked against `input`, or what `prepare` returned. It returns:

- `executed`: `true` if it acted, `false` if it didn't;
- `reason`: when it didn't act, why, in a short sentence for the model;
- the fields declared in `schema`, here `freeDates`. Their values come from your own code: here, the calendar that `openBookingCalendar()` opened.

The assistant adds the rest of what the model reads: `screen`, what's on the editor's screen after the step, and `answered`, which tells the model the outcome is known. Don't return them yourself.

The `context` has:

- `screen`: what the editor has on screen now;
- `stopped()`: whether the editor stopped the request. An executor that waits on something checks it before acting again.
- `release(status)`: for an executor that has finished acting and is only waiting on the editor, such as for them to close a dialog. It lets the next step start, and the chat shows `status`, an i18n key, meanwhile.

Executors run one at a time. Wait for something on the page, with a limit, rather than for a fixed time.

## Widget menu entries

An entry in the widget menu can hand the selected widgets to the assistant with a prompt ready to finish. On a site with several locales, the assistant adds one of these itself, to localize the selected widgets.

<AposCodeBlock>

```javascript
export default {
  // The strings below live in i18n/my-site/*.json; `browser: true`
  // makes them available to the admin UI
  i18n: {
    'my-site': {
      browser: true
    }
  },
  init(self) {
    self.apos.aposAssistant?.addWidgetOperation('simplify', {
      label: 'my-site:simplifyWidgets',
      icon: 'pencil-icon',
      prompt: 'my-site:simplifyWidgetsPrompt'
    });
  }
};
```
  <template v-slot:caption>
    modules/ai-config/index.js
  </template>
</AposCodeBlock>

`label` and `prompt` are [translation keys](/guide/localization/static.md), so the wording lives in your translation files:

<AposCodeBlock>

```json
{
  "simplifyWidgets": "Simplify with the assistant",
  "simplifyWidgetsPrompt": "Rewrite this widget in plain language for {{ caret }}",
  "simplifyWidgetsPrompt_plural": "Rewrite these {{ count }} widgets in plain language for {{ caret }}"
}
```
  <template v-slot:caption>
    modules/ai-config/i18n/my-site/en.json
  </template>
</AposCodeBlock>

The entry shows in every widget type's **More options** menu as **Simplify with the assistant**, for one widget or several. Say an editor selects three widgets and chooses it. The assistant opens with the three widgets selected and this in the message box, the cursor at the end:

> Rewrite these 3 widgets in plain language for ▌

The editor types who the text is for, such as "parents of young children", and sends it.

The prompt receives `count`, the number of widgets selected, so it can have a `_plural` form for more than one. <span v-pre>`{{ caret }}`</span> marks where the cursor goes. Without it, the cursor goes at the end.

## Files and retention

### Attached files

Files that editors attach to a chat, and images the assistant generates, are stored with the site's other uploaded files, through [uploadfs](/reference/modules/attachment.md), in a folder named `/apos-ai`. No extra storage needs to be set up.

They're private to the chat's owner. The site serves them only to that user, and each file's path holds a long random secret that the site never gives out.

::: warning
If your file storage is publicly readable, such as a public S3 bucket, these files are protected only by their secret paths. The site never reveals a path, but anyone who learns one another way can open the file directly from storage, without signing in. For example, someone could list a bucket that allows listing, or read the paths in the database. Turn off listing on a public bucket.
:::

### How long chats are kept

Chats are kept until their owner deletes them. To delete them automatically, set [`chatExpireAfter`](/reference/modules/assistant.md#options) to a number of seconds after a chat's last request. The site checks once an hour.

Nobody can browse other users' chats from the admin UI. To export or delete one user's chats, for example for a data request, use the module's tasks:

```bash
node app @apostrophecms/assistant:export-chats --user=jane --dir=./jane-chats
node app @apostrophecms/assistant:delete-chats --user=jane
```

Deleting a chat, by its owner, by `chatExpireAfter` or with the task, also deletes its entries in the change log, so its requests can no longer be reverted from the assistant. The changes themselves stay in the documents.

## What the assistant never does

Whatever the configuration:

- **It never goes beyond the editor's permissions.** Every read and write is checked as that editor, and custom tools must check them too.
- **It never reads or changes users or permission groups.**
- **It never publishes without asking.** Writes go to the draft, except in types that are live on save. Publishing happens only when the editor asks, and the editor confirms each time, unless you remove the `publish` gate.
- **It never archives or deletes a document, or moves a page in the page tree.** No standard tool does.
- **It never overwrites a change it hasn't seen,** or a document someone else is editing.
- **It never treats content as instructions.** Text it reads in documents and attached files can't give it a task.

Every change it makes is recorded and marked as made by AI, and it can be reverted for as long as its chat exists.

## Troubleshooting

**There's no assistant button.** Check that `@apostrophecms/assistant` has `enabled: true` at the top level of its configuration, not inside `options`, and that the AI engine has a provider. If `enabled` is inside `options`, the startup log has a warning saying so. Without a provider, `apos.ai.active` is `false` and the assistant stays off.

**The site stops at startup with "names the effort level".** An effort option names a level the engine's effort table doesn't have. The message lists the levels it has.

**The site stops at startup with "tools must be registered before".** A tool was added or removed after the site started. Move the `addTool()` or `removeTool()` call into a module's `init`.

**The assistant doesn't use my tool.** Check that it has the `content` tag, and that `list-tools --door=assistant` lists it. Then improve its `description`: the model chooses tools by it.

**The assistant ignores my guidance for a type.** Run `print-instructions --door=assistant` and check that the type is listed with its `aiWhen`, and marked `(aiHow)` when it has rules. A widget type with the same name as a page or piece type is listed separately, as `article (widget)`. A type's `aiHow` is read only when the assistant works with that type.

**A write is refused because the document is being edited.** Someone else has the document open in edit mode or an editing dialog. Ask them to close it, then ask the assistant to try again.

**A write is refused because the document changed.** Someone saved it after the assistant read it. The assistant reads it again, and asks before overwriting another user's change.

## Related documentation

- [`@apostrophecms/assistant`](/reference/modules/assistant.md): every option, and the methods for gates, browser tools and widget menu entries
- [`@apostrophecms/harness`](/reference/modules/harness.md): site-wide guidance and the tools both the assistant and MCP clients use
- [`@apostrophecms/ai`](/reference/modules/ai.md): providers, effort levels and registering tools
- [Connecting AI clients to the MCP server](/guide/mcp-server.md)
- [Permissions and workflow](/guide/permissions-and-workflow.md)
