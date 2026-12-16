---
extends: '@apostrophecms/module'
---

# `@apostrophecms/ai-localize`

**Alias:** `apos.aiLocalize`

<AposRefExtends :module="$frontmatter.extends" />

This module powers Smart Localization: the **New and modified content only** choice of the Localize dialog. Instead of copying a document over its copies in other locales, an AI agent brings each copy up to date with what changed in the source since its last localization, and translates what it brings over. Edits made directly in the other locale are kept.

Smart Localization ships in core and needs no extension. It runs through the [`@apostrophecms/ai`](/reference/modules/ai.md) engine, so it uses whichever provider and model your project configures there. The module is registered in core's `defaults.js`: there is nothing to install and nothing to add to `app.js`.

## Related documentation

- [`@apostrophecms/ai`](/reference/modules/ai.md) — the engine, and where providers, models and effort levels are configured
- [Dynamic content localization](/guide/localization/dynamic.md) — the Localize dialog from the editor's side
- [`@apostrophecms/i18n`](/reference/modules/i18n.md) — configuring locales

## Setting it up

Configure at least one provider for `@apostrophecms/ai` and set its key in the environment. That is all Smart Localization needs: when `apos.ai.active` is `true`, the Localize dialog offers it.

```bash
export APOS_ANTHROPIC_KEY=...
```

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
    '@apostrophecms/i18n': {
      options: {
        locales: {
          en: { label: 'English' },
          fr: {
            label: 'French',
            prefix: '/fr'
          }
        }
      }
    }
  }
});
```
  <template v-slot:caption>
    app.js
  </template>
</AposCodeBlock>

Any adapter works: Anthropic, OpenAI, Google Gemini, or a service reached through the OpenAI-compatible adapter. See [`providers`](/reference/modules/ai.md#providers) for each one's entry and environment variable.

## Choosing a model

A Smart Localization pass runs on one [effort level](/reference/modules/ai.md#effort) of the AI engine. By default, that is the engine's `effort.default` level, which is `medium` unless you change it. The same pass works out what changed and writes the translation, so the level should name a model that translates well.

Each effort level names a provider and model in the AI engine's routing table. To give Smart Localization a model of its own, without changing the model any other AI feature uses, take two steps.

First, add a level to the engine's routing table. The name is yours to choose; this example calls it `localize`:

<AposCodeBlock>

```javascript
export default {
  options: {
    providers: {
      anthropic: {},
      openai: {}
    },
    effort: {
      levels: {
        // 👇 A new level. Nothing uses it until a module asks for it
        localize: {
          provider: 'openai',
          model: 'gpt-6.1-sol'
        }
      }
    }
  }
};
```
  <template v-slot:caption>
    modules/@apostrophecms/ai/index.js
  </template>
</AposCodeBlock>

Then set this module's [`effort`](#effort) option to that level's name, so Smart Localization runs on it:

<AposCodeBlock>

```javascript
export default {
  options: {
    // 👇 The level added above
    effort: 'localize'
  }
};
```
  <template v-slot:caption>
    modules/@apostrophecms/ai-localize/index.js
  </template>
</AposCodeBlock>

The level can name a provider other than the default, as long as that provider is configured.

### Translating with a dedicated service

When the [Advanced Automatic Translation](https://apostrophecms.com/extensions/automatic-translation) extension is installed, Smart Localization hands the wording to its translation service, such as DeepL or Google Translate. The agent still decides what changed and where each translation goes, on the level this module's `effort` option names. The service only translates.

Use the extension when your project needs a dedicated translation service. Translating with an AI model doesn't need it.

## How a run works

Each document goes into each chosen locale as its own pass. Before any model is asked, the server works out what the pass needs:

- **The document has no copy in the target locale.** Core copies it, and the agent translates all of it.
- **A copy exists and the source hasn't changed since the last localization.** The copy is up to date. No model is called.
- **A copy exists and the source has changed.** The agent reads both copies and the source's changes, then updates the copy: it translates what is new or modified in the source and keeps what was edited in the target locale.
- **The editor chose All content.** The copy is replaced whole, then translated.

If the editor leaves **Translate content** unchecked for a locale, the pass brings changes over in the source language, for an editor to translate later.

The agent reads and writes only the pair of copies it was given. It acts as the editor who started the run, so it can't change anything the editor couldn't. Fields with a `viewPermission` the editor lacks are hidden from it, as are the [doc types AI may never touch](/reference/modules/ai.md#denied-doc-types). The URL, slug and position in the page tree are never changed.

Results land as drafts in each target locale. Editors review them with See Changes before publishing.

### What "since the last localization" means

Each completed localization leaves a record in the `aposAiLocalizations` collection holding the source and target as they were at that moment. The next run compares from the newest record for that pair of locales.

A document localized before these records existed has no record. Smart Localization then takes the document's version history as of its last localization as the starting point. That comparison may list changes the target already has, and the agent checks for them before writing. A document with neither a record nor matching version history is treated as having no baseline.

A pass counts as a localization only when the agent declares it finished. Source edits made while a pass runs stay pending for the next run.

## Errors and outcomes

| Situation | What happens |
|---|---|
| No AI provider is configured | The Localize dialog doesn't offer **New and modified content only**. A direct call to the [`run` route](#rest-api-routes) fails with `invalid` and the message `AI is not configured`. Configure a provider for `@apostrophecms/ai`. |
| A provider is configured incorrectly | The site stops at startup with a message naming the problem. See [What fails the boot](/reference/modules/ai.md#what-fails-the-boot). |
| The target copy is open in another editor | That pass fails and names who has the copy open. The rest of the run continues. Run it again once the copy is free. |
| The target is a page whose parent has no copy in that locale | That pass fails. Localize the parent page first. |
| The agent runs out of turns before it finishes | The pass ends as incomplete. Writes it made stay in the draft, no localization record is written, and the next run picks up the remaining changes. Raise [`maxSteps`](#maxsteps) if long documents hit this often. |
| An editor stops the run | The pass in progress winds down, and passes not yet started are skipped. |

Failed passes are logged with the `pair-failed` event type, except copies open in another editor, which aren't errors.

## Options

| Property | Type | Default | Description |
|---|---|---|---|
| [`effort`](#effort) | string | `null` | The `@apostrophecms/ai` effort level passes run on. |
| [`maxSteps`](#maxsteps) | integer | `40` | Model turns one pass may take. |
| `partMaxChars` | integer | `8000` | Characters each part of a long text field aims to stay under. Long fields are read and written in parts of this size. |
| `textPageChars` | integer | `60000` | Characters in one page of a document's text, as the agent reads it. Can only lower the built-in limit of 60000. |
| `outlinePageChars` | integer | `20000` | Characters in one page of a document's outline, as the agent reads it. Can only lower the built-in limit of 20000. |
| `cancelPollInterval` | integer | `1500` | Milliseconds between checks for a stop request. |
| `recordsCollection` | string | `'aposAiLocalizations'` | The MongoDB collection that holds localization records. |

The size options exist mainly for testing long documents with short ones. The defaults suit production.

### `effort`

The [effort level](/reference/modules/ai.md#effort) every Smart Localization pass resolves to a provider and model. When `null`, passes use the engine's `effort.default` level. The level must exist in the engine's routing table.

### `maxSteps`

The number of model turns one pass may take. A long document gets two more turns for each extra part of its text, on top of this number. A pass that reaches the limit ends as incomplete.

## Featured methods

### `translator()`

Returns the tool Smart Localization hands wording to, or `null` when the agent translates on its own. A module offers a translation service by registering an `apos.ai` tool tagged `ai-localize-translate`; the first one registered is used. Advanced Automatic Translation registers one.

The tool receives `{ from, to, texts }`, where `from` and `to` are locale names and `texts` is an array of `{ text, html }` objects, `html` being `true` for rich text markup. It returns `{ translations }`, an array of strings in the same order. See [`addTool()`](/reference/modules/ai.md#addtool-definition) for registering tools.

## REST API routes

### `POST /api/v1/@apostrophecms/ai-localize/run`

Starts a run as a background job and returns at once. The Localize dialog calls this route; projects rarely need to.

| Body property | Type | Description |
|---|---|---|
| `mainId` | string | The `_id` of the document the dialog was opened for. |
| `docIds` | array | The `_id`s of every document to localize, related documents included. Related documents are localized first. |
| `toLocales` | array | The target locale names. |
| `overwriteMain` | boolean | `true` replaces the main document's existing copies whole, as **All content** does. |
| `overwriteRelated` | boolean | The same, for related documents that already exist in a target locale. |
| `translateLocales` | array | The target locales whose content is translated. Other locales get changes in the source language. |

The response is `{ jobId, pairs }`. The browser follows progress through `ai-localize` bus events carrying the `jobId`, and stops a run with the job module's cancel route.

The user must be logged in and able to edit every document in `docIds`.

## AI assistant and MCP server

The [AI assistant](/guide/ai-assistant.md) and the MCP server don't run Smart Localization passes. Their own model localizes with the harness's document tools, and this module gives it three more, registered only when the project has more than one locale:

| Tool | What it does |
|---|---|
| `get_localization` | Compares a document's copies in two locales: what changed in the source since the last localization, and what was changed in the target alone. |
| `localize_document` | Makes a document's first copy in another locale. Never replaces an existing copy. |
| `record_localization` | Records that a copy is up to date, so the next comparison starts from here. |

Localization records written this way are deleted if the request that made them is reverted.
