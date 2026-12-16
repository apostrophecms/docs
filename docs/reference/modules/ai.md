---
extends: '@apostrophecms/module'
---

# `@apostrophecms/ai`

**Alias:** `apos.ai`

<AposRefExtends :module="$frontmatter.extends" />

`apos.ai` is a provider-agnostic AI engine that ships in ApostropheCMS core. Feature code — core modules, Pro extensions, project code and third-party modules — is written once against one normalized surface. Which AI service actually answers is a configuration decision, not a code decision.

```javascript
const result = await self.apos.ai.generate(req, 'Summarize this page in one sentence.');
console.log(result.text);
```

That call works against Anthropic, OpenAI, Google Gemini, Amazon Bedrock, or any OpenAI-compatible service, unchanged.

## Three words to keep straight

| Term | Meaning |
|---|---|
| **Engine** | The one `@apostrophecms/ai` module. Owns the API surface, routing, the tool loop, retries, validation, jobs and mock mode. |
| **Adapter** | A thin translator for one service dialect. Turns the normalized request into that service's HTTP body, and its response back into the normalized shape. Nothing else. |
| **Provider** | A configured entry in your project naming an adapter plus its key, base URL and model metadata. The thing a call routes to. |

One engine ← many adapters ← many providers. A provider named `openai` and a provider named `groq` can both use adapters that ship in core; the difference is configuration.

::: info
AI is opt-in. Out of the box the engine ships no provider and no key, and `apos.ai.active` is `false`. Nothing calls out to anything until you configure a provider.
:::

## Related documentation

- [`@apostrophecms/ai-adapter-anthropic`](/reference/modules/ai-adapter-anthropic.md)
- [`@apostrophecms/ai-adapter-openai`](/reference/modules/ai-adapter-openai.md)
- [`@apostrophecms/ai-adapter-openai-compatible`](/reference/modules/ai-adapter-openai-compatible.md)
- [`@apostrophecms/ai-adapter-google`](/reference/modules/ai-adapter-google.md)
- [`@apostrophecms/ai-adapter-bedrock`](/reference/modules/ai-adapter-bedrock.md) — Anthropic, OpenAI and other vendors' models through Amazon Bedrock
- [`@apostrophecms/ai-localize`](/reference/modules/ai-localize.md) — Smart Localization, which runs on this engine
- [`@apostrophecms/log`](/reference/modules/log.md) — where the engine's records go
- [`@apostrophecms/notification`](/reference/modules/notification.md) — the transport behind background job progress

All of these modules are registered in core's `defaults.js`. There is nothing to install and nothing to add to `app.js` to make them exist.

## Quick start

**1. Set a key in the environment.**

```bash
export APOS_ANTHROPIC_KEY=sk-ant-...
```

**2. Name the provider.**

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
    summarizer: {}
  }
});
```
  <template v-slot:caption>
    app.js
  </template>
</AposCodeBlock>

An empty entry is a complete configuration: the adapter supplies the base URL, the environment variable name, the model lineup and a three-level effort table.

**3. Call it.**

<AposCodeBlock>

```javascript
export default {
  apiRoutes(self) {
    return {
      post: {
        async summarize(req) {
          const result = await self.apos.ai.generate(req, {
            system: 'You write concise editorial summaries.',
            messages: [
              { role: 'user', content: req.body.text }
            ],
            effort: 'low'
          });

          return { summary: result.text };
        }
      }
    };
  }
};
```
  <template v-slot:caption>
    modules/summarizer/index.js
  </template>
</AposCodeBlock>

**4. Develop offline.** Set `APOS_AI_MOCK=1` and every call is answered by a built-in mock through the real pipeline — no key, no network. See [Mock mode](#mock-mode-and-testing).

```bash
APOS_AI_MOCK=1 npm run dev
```

## Options

Everything lives under the `@apostrophecms/ai` module's options. Options are flat: tunables are scalars, and `providers`, `effort` and `image` are configuration data.

Like any Apostrophe module, it can be configured in either of the usual two places — inside `modules` in `app.js`, or in a project-level module file. The snippets below show just the module entry; both of these put it in context:

<AposCodeBlock>

```javascript
import apostrophe from 'apostrophe';

apostrophe({
  root: import.meta,
  shortName: 'example-site',
  modules: {
    // 👇 The module entry the snippets below show
    '@apostrophecms/ai': {
      options: { /* … */ }
    }
  }
});
```
  <template v-slot:caption>
    app.js
  </template>
</AposCodeBlock>

<AposCodeBlock>

```javascript
export default {
  options: { /* … */ }
};
```
  <template v-slot:caption>
    modules/@apostrophecms/ai/index.js
  </template>
</AposCodeBlock>

| Property | Type | Default | Description |
|---|---|---|---|
| [`providers`](#providers) | object | `{}` | The services that exist in this project. |
| [`provider`](#provider) | string | the only entry | The default provider, required when more than one is configured. |
| [`effort`](#effort) | object | the default provider's own rows | The routing table feature code selects with. |
| [`image`](#image) | object | none | The route image generation uses. |
| [`maxSteps`](#tunables) | integer | `5` | Cap on model turns in one tool-calling call. |
| [`retryAttempts`](#tunables) | integer | `5` | Attempts allowed for one adapter call. |
| [`retryBaseDelay`](#tunables) | integer | `1000` | Base milliseconds for the backoff curve. |
| [`retryMaxElapsed`](#tunables) | integer | `60000` | Total milliseconds one call may spend, retry waits included. |
| [`jobExpireAfter`](#tunables) | integer | `86400` | Seconds a background AI job record is kept. |
| [`jobPollInterval`](#tunables) | integer | `2000` | Milliseconds between cancellation checks on a background run. |
| [`mock`](#mock-mode-and-testing) | function | built-in | Answers chat calls under `APOS_AI_MOCK`. |
| [`mockImage`](#mock-mode-and-testing) | function | built-in | The same for image calls. |
| [`usageMetadata`](#tracking-ai-usage) | object | `{}` | Copied onto every usage record as its `metadata`. |

```javascript
'@apostrophecms/ai': {
  options: {
    providers: { /* … */ },  // which services exist
    provider: 'anthropic',   // the default one
    effort: { /* … */ },     // the routing table
    image: { /* … */ },      // the image route
    usageMetadata: { /* … */ }, // labels every usage record
    maxSteps: 5,
    retryAttempts: 5,
    retryBaseDelay: 1000,
    retryMaxElapsed: 60000,
    jobExpireAfter: 86400,
    jobPollInterval: 2000
  }
}
```

### `providers`

`providers` maps a provider name you choose to an entry describing the service. Every field of an entry is optional.

```javascript
providers: {
  anthropic: {
    envKey: 'MY_CLAUDE_KEY',  // read the key from this environment variable
    baseUrl: 'https://…',     // override the adapter's default endpoint
    adapter: 'anthropic',     // which adapter speaks for it
    models: { /* … */ },      // add or amend model metadata
    effort: { /* … */ },      // this provider's own effort rows
    capabilities: { /* … */ } // override what the adapter declares
  }
}
```

| Field | Meaning |
|---|---|
| `adapter` | The registered adapter name. Omit it and the entry's own key is used as the adapter name — which is why `providers: { anthropic: {} }` works. Naming a different adapter makes the entry *aliased*; see [config-only providers](/reference/modules/ai-adapter-openai-compatible.md#a-new-provider-with-no-code-at-all). |
| `envKey` | The environment variable the key is read from. Defaults to the adapter's own, except for an aliased entry of [`openai-compatible`](/reference/modules/ai-adapter-openai-compatible.md#a-new-provider-with-no-code-at-all), which has none. |
| `baseUrl` | Endpoint override — the whole point of pointing a standard adapter at a different host. |
| `models` | Per-model metadata, merged over the adapter's table, entry wins. An aliased entry of `openai-compatible` gets no adapter table, so its own is the whole list. See [Model metadata](#model-metadata). |
| `effort` | Effort rows for this provider, `{ level: { model, reasoning? } }`. No `provider` key — the entry is the provider. |
| `capabilities` | Booleans merged over the adapter's declaration, entry wins. Use it to say "this host cannot do images". |
| *adapter settings* | Any extra key the entry's adapter declares — a service fact only that dialect knows. The `anthropic` adapter declares [`workspaceId`](#adapter-settings). Anything else fails the boot. |

#### Adapter settings

Some services need one more fact about the credential than a key. Anthropic is the shipped example: an identity-linked API key that is **not** scoped to a single workspace must send the workspace it acts in on every request (the `anthropic-workspace-id` header), or the API answers `400 … anthropic-workspace-id is required`. A workspace-scoped key never needs it.

So the `anthropic` adapter declares a `workspaceId` setting, and any entry it speaks for may carry it:

```javascript
providers: {
  anthropic: {
    workspaceId: 'wrkspc_01...' // or export APOS_ANTHROPIC_WORKSPACE_ID
  }
}
```

Settings follow the same rules as the key: the environment variable the adapter names (`APOS_ANTHROPIC_WORKSPACE_ID`) overrides the configured value, and the value must be a string.

Because each adapter declares exactly the settings it reads, an entry key that is neither standard nor declared is a typo — the boot fails and names it, instead of the request failing later for a reason you would have to debug at the provider.

::: warning
Unlike the key, a setting's variable name **cannot** be renamed with `envKey`. See [A setting with your own environment variable](#a-setting-with-your-own-environment-variable).
:::

Adapters and the settings they declare are listed in each adapter's reference page; today only [`anthropic`](/reference/modules/ai-adapter-anthropic.md#adapter-settings) declares one.

::: warning
Keys belong in the environment. An entry may carry an `apiKey` directly — it exists for local experiments and for configuration assembled at runtime from a secrets manager — but **a literal key in a committed file is not acceptable in production**. The environment always wins: when the variable named by `envKey` is set and non-empty it overrides a configured `apiKey`, so a key left in code can never silently beat the one in the deployment environment.
:::

Already have the key in a variable of your own? Name that variable rather than renaming it or moving the key into code.

```javascript
providers: {
  openai: {
    envKey: 'OPENAI_API_KEY'
  }
}
```

**A key is required.** Every shipped adapter fails the boot when its provider entry resolves to no key. A local runtime with no authentication still needs one, so give it an `apiKey`. Any string works.

```javascript
providers: {
  ollama: {
    adapter: 'openai-compatible',
    baseUrl: 'http://localhost:11434/v1',
    apiKey: 'ollama'
  }
}
```

#### A setting with your own environment variable

`envKey` in a provider entry renames the variable for the **api key only**. A setting's variable name is fixed by the adapter's declaration — there is no per-entry rename. When your deployment already holds the value in a variable of its own, you have two routes.

**Read your variable in the configuration.** Configuration is assembled at runtime, so the entry can read any variable directly:

```javascript
providers: {
  anthropic: {
    workspaceId: process.env.MY_CLAUDE_WORKSPACE
  }
}
```

Be sure the adapter's own variable is not set. The environment always wins: if `APOS_ANTHROPIC_WORKSPACE_ID` is present and non-empty, it overrides the configured value — including one you just read from `MY_CLAUDE_WORKSPACE`. This route only works when the declared variable is absent from the deployment environment.

**Or rename the declared variable.** The adapter definition is built by the adapter module's `adapter()` method, an ordinary override seam. Extending it renames the variable for real — the adapter then reads yours and never looks at its default:

<AposCodeBlock>

```javascript
export default {
  extendMethods(self) {
    return {
      adapter(_super) {
        const definition = _super();
        definition.settings.workspaceId.envKey = 'MY_CLAUDE_WORKSPACE';
        return definition;
      }
    };
  }
};
```
  <template v-slot:caption>
    modules/@apostrophecms/ai-adapter-anthropic/index.js
  </template>
</AposCodeBlock>

Prefer the first route for a one-off; prefer the rename when the declared variable might legitimately exist in your environment for something else, or when you cannot guarantee its absence.

### `provider`

With exactly one provider configured, it is the default automatically. With more than one, `provider` must name the default, or the boot fails.

```javascript
providers: {
  anthropic: {},
  openai: {}
},
provider: 'anthropic'
```

### `effort`

Effort levels are the everyday routing vocabulary: feature code says how much thinking a task deserves, and the project decides which model that is.

```javascript
effort: {
  default: 'medium', // the level an effortless call lands on; 'medium' by default
  levels: {
    low: { provider: 'anthropic', model: 'claude-haiku-5-5' },
    medium: { provider: 'anthropic', model: 'claude-sonnet-5-5', reasoning: 'medium' },
    high: { provider: 'openai', model: 'gpt-6.1-sol', reasoning: 'high' }
  }
}
```

How the table is built:

- The default provider's own effort rows — the adapter's, merged with the entry's — are the base. That is why `providers: { anthropic: {} }` alone gives you working `low` / `medium` / `high` levels.
- `effort.levels` then replaces the table level by level. Each row there must carry `provider` and `model`, and may carry `reasoning`.

The level names are yours. `low` / `medium` / `high` are what the shipped adapters declare, but a project is free to define `draft`, `review` and `flagship` instead — just remember to point `effort.default` at one that exists.

A level naming an unconfigured provider fails the boot, and so does a default level that resolves to no row.

### `image`

Image generation is routed separately, because the model that writes your copy is rarely the one that draws your pictures.

```javascript
image: {
  provider: 'openai',
  model: 'gpt-image-2.6-sunburst',
  aspect: 'landscape', // default shape for calls that don't say
  quality: 'medium'    // default spend for calls that don't say
}
```

The named provider must be configured and declare the `image` capability, or the boot fails. `quality` accepts `low`, `medium` or `high`.

`aspect` accepts a `W:H` ratio, or one of three named tokens that ground to conventional photo ratios:

| Token | Ratio |
|---|---|
| `square` | `1:1` |
| `portrait` | `3:4` |
| `landscape` | `4:3` |

::: warning
`landscape` is **4:3**, not 16:9. For a widescreen image, pass the ratio itself — `aspect: '16:9'`.
:::

Whichever form is used, the value resolves to the nearest ratio the routed model declares, and the resolved ratio comes back on the result.

### Model metadata

Adapters declare what they know about their models. A provider entry can amend or extend that table — useful the day a provider ships a model newer than your Apostrophe version.

```javascript
providers: {
  anthropic: {
    models: {
      'claude-opus-6': {
        label: 'Opus 6',
        contextWindow: 1000000,
        maxOutputTokens: 64000,
        reasoning: [ 'low', 'medium', 'high', 'max' ]
      }
    },
    effort: {
      high: { model: 'claude-opus-6', reasoning: 'high' }
    }
  }
}
```

| Field | Meaning |
|---|---|
| `label` | Human name for pickers and receipts. The id stays the wire truth. |
| `contextWindow` | Total token window. Informational. |
| `maxOutputTokens` | The default output cap a call inherits when it sets no `maxTokens`. |
| `reasoning` | The values a call may pass as `reasoning` for this model, in the provider's own vocabulary. Informational — read back by [`modelCatalog()`](#modelcatalog) for building pickers, never enforced by the engine. The provider still rejects what it rejects. |
| `aspects` | Image models only: the `W:H` ratios the model supports. A requested `aspect` resolves to the nearest declared one. |

Metadata is optional. An unknown model is not an error — the call still runs; you simply get no defaults and no introspection data for it.

### Capabilities

Each adapter declares what its service offers. A provider entry can override any of them.

| Capability | Gated by the engine? |
|---|---|
| `text` | Yes — `generate` requires it. |
| `tools` | Yes — a call passing `tools` requires it. |
| `structured` | Yes — a call passing `schema` requires it. |
| `image` | Yes — `generateImage` requires it, and the image route is checked at boot. |
| `imageInput` | Yes — a call whose messages carry an image part requires it, replayed messages included. |
| `documentInput` | Yes — a call whose messages carry a document part, such as a PDF, requires it, replayed messages included. |
| `caching` | No — declarative metadata, readable via `modelCatalog()`. |

Routing a call to a provider that lacks the capability it needs is a clear `invalid` error, never a silent re-route to another provider.

### Tunables

| Option | Default | Meaning |
|---|---|---|
| `maxSteps` | `5` | Cap on model turns in one tool-calling call. Any call may override it. |
| `retryAttempts` | `5` | How many times one adapter call may be attempted before a transient failure gives up. |
| `retryBaseDelay` | `1000` | Base milliseconds for the exponential backoff curve. |
| `retryMaxElapsed` | `60000` | Total milliseconds one call may spend including its retry waits. A delay that would land past this stops the call. |
| `jobExpireAfter` | `86400` | Seconds a background AI job record is kept before the database expires it. `0` keeps records forever. Overridable per call. |
| `jobPollInterval` | `2000` | Milliseconds between checks of a background run's cancellation flag. |

### Environment variables

| Variable | Effect |
|---|---|
| `APOS_AI_MOCK` | `'1'` turns on mock mode. Read once at startup. |
| `APOS_ANTHROPIC_KEY` | Default key variable for the `anthropic` adapter. |
| `APOS_ANTHROPIC_WORKSPACE_ID` | The `anthropic` adapter's [`workspaceId` setting](#adapter-settings): the workspace requests act in, required by Anthropic with an identity-linked multi-workspace key. Overrides a configured `workspaceId`. |
| `APOS_OPENAI_KEY` | Default for `openai`. The `openai-compatible` adapter has no default variable. |
| `APOS_GEMINI_KEY` | Default for `google`. |

Boolean flags follow the Apostrophe convention: the value is compared to the string `'1'`, not tested for truthiness.

### Configuration recipes

**One provider, defaults for everything**

```javascript
'@apostrophecms/ai': {
  options: {
    providers: { openai: {} }
  }
}
```

**Cheap by default, a flagship for the hard level**

```javascript
'@apostrophecms/ai': {
  options: {
    provider: 'anthropic',
    providers: {
      anthropic: {},
      openai: {}
    },
    effort: {
      default: 'low',
      levels: {
        high: { provider: 'openai', model: 'gpt-6.1-sol', reasoning: 'high' }
      }
    }
  }
}
```

**Text from one service, images from another**

```javascript
'@apostrophecms/ai': {
  options: {
    provider: 'anthropic',
    providers: {
      anthropic: {},
      google: {}
    },
    image: {
      provider: 'google',
      model: 'gemini-3-pro-image',
      aspect: 'landscape'
    }
  }
}
```

For a gateway or a local runtime with no adapter code at all, see [the `openai-compatible` adapter](/reference/modules/ai-adapter-openai-compatible.md).

### What fails the boot

Configuration mistakes are startup failures with a message naming the offending entry, prefixed `@apostrophecms/ai:`. Nothing waits until an editor clicks a button.

- an option of the wrong shape (`"providers.groq.envKey" must be a string`)
- a provider naming an unknown adapter
- an entry key its adapter does not declare — `"providers.anthropic.workspaceID" is neither a standard entry key nor a setting of adapter "anthropic"`. Note the typo it just caught
- several providers with no `provider` naming the default
- an effort level or an image route naming an unconfigured provider
- an image route whose provider does not declare the `image` capability
- a default effort level that resolves to no routing row
- an adapter whose `validate()` rejects the entry — a missing key above all
- a malformed tool registration

## Properties

### `active`

`true` when AI is usable — a provider is configured, or mock mode is on. Check it before offering an AI feature in the UI.

```javascript
if (!self.apos.ai.active) {
  return;
}
```

### `mockMode`

`true` when `APOS_AI_MOCK` is `'1'` — that is, when answers are coming from the built-in mock rather than a provider. Use it to label placeholder output, so nobody mistakes a mock answer for a real one.

```javascript
if (self.apos.ai.mockMode) {
  // e.g. flag the result in the UI as a placeholder
}
```

Resolved once at startup and never re-read per call, so it is a stable boolean rather than a live check of the environment. Note that it is independent of [`active`](#active): under mock mode `active` is `true` even with no provider configured. See [Mock mode and testing](#mock-mode-and-testing).

## Featured methods

Every method takes `req` first. The engine never invents an identity: the request you pass is the one that reaches events, adapters and tool handlers.

### `async generate(req, prompt | options, [options])`

The language method. Plain text, multi-turn chat, structured output and the tool-calling agent loop are all this one method with different options.

```javascript
// Prompt string
const a = await self.apos.ai.generate(req, 'Write a headline about spring gardening.');

// Prompt string plus options
const b = await self.apos.ai.generate(req, 'Write a headline.', { effort: 'low' });

// Options alone (no second argument is accepted then)
const c = await self.apos.ai.generate(req, {
  system: 'You are an editorial assistant.',
  messages: [ { role: 'user', content: 'Write a headline.' } ]
});
```

A prompt string is the final user turn: it is the whole conversation when there are no `messages`, and is appended as the latest turn when there are.

#### Options

| Option | Type | Meaning |
|---|---|---|
| `system` | string | The system prompt. A top-level option, never a message. |
| `messages` | array | The conversation so far. See [Messages](#messages). |
| `tools` | string[] | Registered tool names the model may call. See [Tools](#tools). |
| `maxSteps` | integer | Cap on model turns for this call. Defaults to the module option. |
| `pending` | `'refuse'` \| `'execute'` | What to do with a transcript ending in unanswered tool calls. See [Suspension](#suspension-asking-the-user-mid-run). |
| `toolInput` | object | Answers for suspended tool calls, keyed by tool call id. Requires `pending: 'execute'`. |
| `schema` | object | JSON Schema (object root) for structured output. |
| `effort` | string | The routing level to resolve. Defaults to the value of `effort.default`. |
| `provider` + `model` | string | Pin one model, bypassing the routing table. Required together. |
| `reasoning` | string | Override the resolved row's reasoning, in the provider's vocabulary. |
| `maxTokens` | integer | Output cap. Defaults to the routed model's declared `maxOutputTokens`. |
| `cache` | `false` \| `'short'` \| `'long'` | Prompt-cache policy the adapter translates for its provider. `'short'` by default. |
| `signal` | AbortSignal | Cancels the call. See [Cancellation](#cancellation). |
| `onMessage` | function | Called and awaited with each intermediate assistant turn, before its tools run. See [Hooks](#hooks). |
| `onToolCall` | function | Called and awaited twice around every tool handler — `phase: 'start'` and `'end'`. See [Hooks](#hooks). |

An unknown option name is an `invalid` error. Bad input is rejected before any provider is touched.

#### Hooks

Both hooks are awaited, so the round reports itself while it happens rather than when it is over. A throw from either stops the call — with one exception, noted below.

**`onMessage(message, meta)`**

Called with each *intermediate* assistant turn — one whose tool requests the loop is about to execute — and awaited before those tools run. The final answer is not reported here; it is the return value.

```javascript
async onMessage(message, meta) {
  // message: the assistant turn, { role, content }
  // meta.step: the model turn it came from, counting from 1
}
```

**`onToolCall(event)`**

Called twice around every tool handler the loop runs.

| `event` property | Meaning |
|---|---|
| `phase` | `'start'` before the handler, `'end'` after it. |
| `call` | The request, exactly as the model made it: `{ id, name, input }`. |
| `step` | The model turn that asked for it, counting from 1. Continued runs report their trailing calls at step `0`. |
| `result` | On `'end'` only, when the handler returned. |
| `error` | On `'end'` only. A recoverable failure is the message the model was told; a hard-stopping one is the message about to be thrown. |
| `suspended` | On `'end'` only: the ask of a handler that paused the run. |

A call naming no registered tool never starts and is not reported. A throw from `onToolCall` stops the call, **except** from the end report of a handler whose own failure is already stopping it — that throw is logged as a [`hook` record](#the-event-types) instead of replacing the failure in flight.

::: info
Under [`generateJob`](#async-generatejob-req-prompt-options-options) both hooks receive `{ jobId }` merged into their meta — so `onToolCall` takes a second argument there that it does not take in a plain `generate`.
:::

#### The return value

One shape, always. Which fields are populated is what tells you what happened.

```javascript
{
  text: 'The final assistant text; may be an empty string.',
  object: { /* structured output, when `schema` was passed and the call finished 'stop' */ },
  messages: [ /* the full transcript, resumable as the next call's `messages` */ ],
  steps: [ /* what the tool loop executed, in model order; present when the call carried tools */ ],
  toolCalls: [ /* unexecuted tool requests you must handle yourself */ ],
  suspended: [ /* the asks of handlers that paused the run */ ],
  finishReason: 'stop',
  usage: { inputTokens: 1200, outputTokens: 310, cacheReadTokens: 900, cacheWriteTokens: 0 },
  model: 'claude-sonnet-5-5',
  provider: 'anthropic'
}
```

| `finishReason` | Meaning |
|---|---|
| `stop` | The model answered. |
| `length` | The output token budget cut the answer off. |
| `maxSteps` | The step budget cut the loop off. The last turn's requests are on `toolCalls`, unexecuted. |
| `cancel` | The call's `signal` fired. Partial `text`, `steps` and `usage` are preserved. |
| `input` | A tool handler paused the run waiting for outside input. The asks are on `suspended`. |

`usage` is aggregated across every model turn of the call. `inputTokens` counts every input token the provider billed, cached or not, and `outputTokens` every output token, reasoning included. When the provider breaks those totals down, more fields carry the parts that can be billed at a rate of their own:

| Field | Meaning |
|---|---|
| `cacheReadTokens` | The part of `inputTokens` served from the provider's prompt cache. |
| `cacheWriteTokens` | The part of `inputTokens` written to the cache. |
| `imageInputTokens` | The part of `inputTokens` that was images. |
| `imageOutputTokens` | The part of `outputTokens` that was images. |

Each is a part of its total, never an addition to it, so `inputTokens - cacheReadTokens - cacheWriteTokens` is what the provider charged at the full input rate. A field is present only when the provider reported it: absent means unknown, not zero. Anthropic and OpenAI report both cache shares; Google reports reads only, and only on a cache hit; a Chat Completions host reports whatever it implements. The image shares come from OpenAI's image models and from Google, which reports them on chat calls too. Image results carry no cache shares.

To bill or price AI work, use the [`usage` event](#tracking-ai-usage) rather than this total: providers price each model request on its own, and a call that throws returns no `usage` at all.

#### Messages

A message is `{ role, content }` where `role` is `'user'`, `'assistant'` or `'tool'`, and `content` is an array of content parts — or a plain string, which is shorthand for a single text part.

```javascript
messages: [
  {
    role: 'user',
    content: [
      { type: 'text', text: 'What is in this picture?' },
      { type: 'image', image: { url: 'https://example.com/harbour.jpg' } }
    ]
  },
  // The answer to that turn. A plain string is shorthand for one text part
  { role: 'assistant', content: 'A harbour at dawn, with two boats at the quay.' },
  {
    role: 'user',
    content: [
      { type: 'text', text: 'And this one?' },
      { type: 'image', image: { url: 'https://example.com/market.jpg' } }
    ]
  }
]
```

Roles alternate, as they would in any chat transcript. You rarely build the assistant turns by hand — they come back on `result.messages`, which you hand to the next call as its `messages`.

There are four content part types in total, each valid in particular roles:

| Part | Shape | Valid in | |
|---|---|---|---|
| text | `{ type: 'text', text }` | `user`, `assistant` | shown above |
| image | `{ type: 'image', image: { url } }` or `{ type: 'image', image: { data, mediaType } }` | `user`, `assistant` | shown above |
| tool call | `{ type: 'toolCall', id, name, input }` | `assistant` | see below |
| tool result | `{ type: 'toolResult', toolCallId, output }` or `{ …, error }` | `tool` | see below |

::: warning
An image `url` is fetched server-side by the adapter. Vetting and authorizing a user-supplied URL is the caller's job before it reaches this surface.
:::

The first two are the parts you write. The other two you mostly read: they are how a tool round is recorded in the transcript the engine builds — an assistant turn asking for a tool, then a `tool` message answering it.

```javascript
// A tool round, as it appears in `result.messages`
{
  role: 'assistant',
  content: [
    { type: 'toolCall', id: 'call_abc', name: 'find_pages', input: { search: 'gardening' } }
  ]
},
{
  role: 'tool',
  content: [
    { type: 'toolResult', toolCallId: 'call_abc', output: { pages: [ /* … */ ] } }
  ]
}
```

The `toolCallId` is what pairs a result back to its call. A failed call carries `error` instead of `output`, holding the message the model was told. You do not assemble either by hand — the engine appends them as the loop runs, and hands them back for you to store. See [Tools](#tools).

Transcripts round-trip. Hand `result.messages` straight back as the next call's `messages` and the conversation continues — including through a provider's own reasoning artifacts, which travel verbatim so a model keeps its thinking continuity across turns.

```javascript
let messages = [];

async function ask(req, question) {
  const result = await self.apos.ai.generate(req, question, { messages });
  messages = result.messages;
  return result.text;
}
```

#### Routing a single call

```javascript
// By effort level - the normal way
await self.apos.ai.generate(req, prompt, { effort: 'high' });

// Pinned to one model - bypasses the routing table entirely
await self.apos.ai.generate(req, prompt, {
  provider: 'anthropic',
  model: 'claude-opus-5-5',
  reasoning: 'max'
});
```

`provider` and `model` must be given together. Resolution order: explicit `provider` + `model`, else the call's `effort` level, else the default level.

#### Tool calling

```javascript
const result = await self.apos.ai.generate(req, {
  system: 'You help editors find and audit content.',
  messages: [ { role: 'user', content: 'Which pages have no meta description?' } ],
  tools: [ 'find_pages', 'get_page' ],
  maxSteps: 8,
  onToolCall(event) {
    if (event.phase === 'start') {
      self.apos.util.log(`running ${event.call.name}`);
    }
  }
});

for (const step of result.steps) {
  // step.toolCall, and either step.result or step.error
}
```

The engine drives the whole loop: it sends the model the tools it may call, validates the arguments the model produces, runs the handlers, feeds the results back, and asks again until the model answers or the step budget runs out. See [Tools](#tools).

`maxSteps: 1` is manual mode: one model turn, no execution. The requests come back on `toolCalls` for you to run yourself.

#### Structured output

Pass a JSON Schema with an object root and the engine constrains the provider's native structured mode to it. The validated result comes back on `object`.

```javascript
const result = await self.apos.ai.generate(req, {
  messages: [ { role: 'user', content: article } ],
  schema: {
    type: 'object',
    properties: {
      title: { type: 'string' },
      tags: {
        type: 'array',
        items: { type: 'string' },
        maxItems: 5
      },
      tone: { type: 'string', enum: [ 'formal', 'casual' ] }
    },
    required: [ 'title', 'tags' ]
  }
});

result.object.title; // typed, validated
```

- Capability-gated on `structured`.
- Combines with `tools`: the schema constrains only the final answer; tool turns run the loop normally.
- The engine validates the returned object as a backstop. A response that does not conform is treated as a bad answer and retried, not returned short.
- On a `length` finish there is no `object` — the finish reason tells you why.

#### Cancellation

Pass an `AbortSignal`. When it fires the loop winds down rather than failing:

- the in-flight step is waited out — a running tool handler is never abandoned, and its completed work stays recorded;
- the aborted provider call is not retried;
- the call returns normally with `finishReason: 'cancel'`, partial `text`, `steps` and `usage` preserved, and unexecuted requests on `toolCalls`.

```javascript
const controller = new AbortController();
setTimeout(() => controller.abort(), 30000);

const result = await self.apos.ai.generate(req, prompt, {
  tools: [ 'find_pages' ],
  signal: controller.signal
});

if (result.finishReason === 'cancel') {
  // partial, but usable
}
```

The signal also reaches every tool handler, on `args._context.signal`.

#### Suspension: asking the user mid-run

A tool handler that cannot finish without outside input — a confirmation, a choice, a missing value — throws `aiInput` with the ask riding the error's `data`. The run does not fail; it pauses.

```javascript
// In a tool handler
if (!args.confirmed) {
  throw self.apos.error('aiInput', 'confirmation required', {
    question: 'Archive 12 pages?',
    choices: [ 'yes', 'no' ]
  });
}
```

The call returns with:

```javascript
{
  finishReason: 'input',
  suspended: [
    { callId: 'call_abc', name: 'archive_pages', payload: { question: '…', choices: [ … ] } }
  ],
  toolCalls: [ /* the suspended calls and any actions that never started */ ],
  messages: [ /* the transcript, with everything that DID execute recorded */ ]
}
```

Store the transcript, ask the user, then continue by handing it back:

```javascript
const result = await self.apos.ai.generate(req, {
  messages: storedTranscript,
  tools: [ 'archive_pages' ],
  pending: 'execute',
  toolInput: {
    call_abc: { confirmed: true }
  }
});
```

The trailing calls run first — each handler reading its answer on `args._context.input` — their results complete the tool message, and only then is the model asked. The engine has no idea how long the transcript sat in your database; the request it builds looks exactly like an ordinary mid-loop step.

Rules worth stating explicitly:

- `pending` defaults to `'refuse'`: a transcript ending in unanswered tool calls throws a clear `invalid`, because no provider accepts that shape.
- Every `toolInput` key must name an unanswered trailing call.
- A prompt string cannot be combined with a suspended transcript.
- A handler may suspend again. There is no limit on re-suspension.
- Within a batch, queries all complete together (so several may suspend at once), and no action past the earliest suspended call ever starts.
- A cancellation observed at the suspension wins: the run ends `cancel`, no ask.

### `async generateImage(req, prompt, [options])`

Text → image, or image(s) + text → image when `images` sources are passed.

```javascript
const result = await self.apos.ai.generateImage(req, 'A watercolor of a harbour at dawn', {
  count: 2,
  aspect: 'landscape',
  quality: 'high'
});

result.images;   // [ { type: 'png', data: '<base64>' }, … ]
result.provider;
result.model;
result.aspect;   // the resolved native ratio, e.g. '3:2'
result.size;     // native pixel size, when the provider works in pixels
result.usage;
```

| Option | Meaning |
|---|---|
| `count` | How many images. `1` by default. |
| `aspect` | A `W:H` ratio, or `square` (`1:1`), `portrait` (`3:4`) or `landscape` (`4:3`). Resolved to the nearest ratio the routed model declares. See [the image route](#image) — `landscape` is 4:3, not 16:9. |
| `quality` | `low`, `medium`, `high`. Mapped to the provider's own knob; providers without one ignore it. |
| `images` | Source images (`{ url }` or `{ data, mediaType }`). Their presence is what makes the call an edit — the prompt then instructs the edit. |
| `provider` + `model` | Pin one model, bypassing the image route. The route's default dials do not apply then. |
| `signal` | Aborts the in-flight call. |

An omitted dial is not sent at all, leaving the provider's own default in place.

Editing an existing image:

```javascript
const edited = await self.apos.ai.generateImage(req, 'Make the sky stormy', {
  images: [ { url: self.apos.attachment.url(attachment, { size: 'full' }) } ]
});
```

Storing the result as an [attachment](/reference/modules/attachment.md):

```javascript
import os from 'node:os';
import path from 'node:path';
import fs from 'node:fs/promises';

const [ image ] = result.images;
const file = path.join(os.tmpdir(), `${self.apos.util.generateId()}.${image.type}`);

await fs.writeFile(file, Buffer.from(image.data, 'base64'));

const attachment = await self.apos.attachment.insert(req, {
  name: `harbour.${image.type}`,
  path: file
});

await fs.unlink(file);
```

### `async generateJob(req, prompt | options, [options])`

The non-blocking form of `generate`. The `await` covers job creation only: the method returns as soon as the record exists, and the run continues in the background.

```javascript
const { jobId, cancel } = await self.apos.ai.generateJob(req, {
  messages,
  tools: [ 'find_pages', 'update_page' ],
  maxSteps: 20,
  async onEnd(error, result) {
    if (error) {
      return self.logError(req, 'assistant-failed', error.message);
    }
    await self.saveTranscript(req, result.messages);
  }
});
```

It accepts everything `generate` accepts, plus:

| Option | Meaning |
|---|---|
| `onEnd(error, result)` | Called once when the run ends. A cancelled run is a *result* with `finishReason: 'cancel'`, not an error. A throw from `onEnd` is logged, never recorded on the job. |
| `expireAfter` | Seconds the job record is kept. Defaults to `jobExpireAfter`; `0` keeps it forever. |
| `notify` | Publish progress to the caller's browser. `true` by default. |

Invalid options throw synchronously — a job record is created only for a run that can actually start.

The [hooks](#hooks) are passed through untouched except that `{ jobId }` is merged into their meta: `onMessage(message, { step, jobId })`, and `onToolCall(event, { jobId })` — a second argument the hook does not receive in a plain `generate`.

The exact object `generate` would have returned is stored on the job record as `results`; a failure stores its error instead. Read it through the job module's status route.

#### Progress in the browser

With `notify` on, the run publishes four stages over the notification channel. Each arrives as a one-shot `apos.bus` event named `ai-generate-job`, emitted in exactly one tab.

```javascript
apos.bus.$on('ai-generate-job', (data) => {
  if (data.jobId !== myJobId) {
    return;
  }
  switch (data.stage) {
    case 'started': break;
    case 'message': /* data.message is the intermediate assistant turn, data.step its number */ break;
    case 'tool': /* data.phase, data.name, data.id, data.step, data.chars | data.error */ break;
    case 'ended': /* data.status: 'completed' | 'canceled' | 'failed', plus finishReason or error */ break;
  }
});
```

- The `tool` stage is a *progress line, not the work*: it carries the result's size in characters, never the result itself. The transcript carries that.
- Correlate by `jobId` and read the stored result from the status route — the record may flip to its terminal status moments after the `ended` event.
- Notifications reach logged-in users only. A `req` without a user is a silent no-op.

::: warning
The terminal status is spelled `canceled`, with one `l`, while `finishReason` on the result is `cancel`. Compare against the exact strings.
:::

Set `notify: false` when you have your own transport; the hooks (`onMessage`, `onToolCall`, `onEnd`) then own it entirely. Cancellation stays on the job layer either way.

#### Cancelling

`generateJob` resolves with the job's id and a `cancel` function — the two things the caller needs to follow the run it just started.

```javascript
const { jobId, cancel } = await self.apos.ai.generateJob(req, options);

// Later, in the same process: stop that run
await cancel();
```

Or, cross-process and from the browser, by `jobId`:

```
POST /api/v1/@apostrophecms/job/:jobId/cancel
GET  /api/v1/@apostrophecms/job/:jobId        // status, results, error
```

Either way the flag travels through the job record, the abort signal reaches the in-flight provider call and every handler, the run winds down per `generate`'s cancellation semantics with the partial result stored, and the job ends `canceled`.

::: warning
Tool handlers may not start jobs. A subagent's work is blocking by design; `generateJob` from inside a handler throws `invalid`.
:::

### `modelInfo(options)`

Resolves exactly as a call would — including its `invalid` errors, so a routing that cannot resolve here would fail the same way for real. An unknown model is the exception: no error, just undefined limits.

```javascript
const info = self.apos.ai.modelInfo({ effort: 'high' });
// { provider, model, reasoning?, contextWindow, maxOutputTokens, capabilities }

const imageInfo = self.apos.ai.modelInfo({ capability: 'image' });
// … plus `aspects`
```

### `modelCatalog()`

The whole configuration, shaped for building pickers. Returns copies, safe to serialize or amend. Nothing reaches the browser unless you send it there.

```javascript
const catalog = self.apos.ai.modelCatalog();
// {
//   effort: { default: 'medium', levels: { low: { provider, model }, … } },
//   providers: {
//     anthropic: {
//       label: 'Anthropic (Claude)',
//       capabilities: { text: true, tools: true, … },
//       models: { 'claude-sonnet-5-5': { label, contextWindow, maxOutputTokens, reasoning } }
//     }
//   }
// }
```

Three introspection surfaces that are easy to confuse, and the question each answers:

| | Answers |
|---|---|
| [`active`](#active) | Is AI usable at all? |
| [`mockMode`](#mockmode) | Is anything real happening, or is this the built-in mock? |
| `modelCatalog()` | What is actually configured? |

Under mock mode with no providers at all, `active` is `true`, `mockMode` is `true`, and the catalog is empty — features work, nothing is real, and there is nothing to build a picker from.

### `can(req, action, docOrType, [mode])`

**Use this wherever the AI is about to act on the current user's behalf** — most often inside a [tool handler](#permissions-in-handlers), before it carries out what the model asked for.

The AI has exactly the permissions of the person driving it, and no more: the engine never invents an identity, so the `req` reaching a handler is the caller's own. What the engine does *not* do is the checking. It validates the model's arguments, but it has no opinion on whether this user may change that page. That decision belongs to your handler, and this is the method for it.

```javascript
// In a tool handler, before acting
if (!self.apos.ai.can(req, 'edit', 'article')) {
  throw self.apos.error('forbidden');
}
```

Same signature and semantics as `apos.permission.can` — see [Permissions and workflow](/guide/permissions-and-workflow.md) — but it is **not** a plain proxy: it applies AI-specific policy first, and can only ever be as restrictive as `apos.permission.can`, never looser.

::: warning
Always this one, never `apos.permission.can` directly. A model can be talked into asking for things a person would not, so the project needs one place to deny the AI an action even when the user's own permissions would allow it. Calling straight through to `apos.permission.can` bypasses that, and scatters the decision across handlers.
:::

#### Denied doc types

Some doc types are refused to the AI outright, **whatever the user's own permissions**, for every action — `view` included:

| Type | |
|---|---|
| `@apostrophecms/user` | Accounts |
| `@apostrophecms-pro/advanced-permission-group` | Permission grants |

These are where a model's mistake is a privilege escalation, so the refusal is unconditional and not configurable. It applies whether the type is named as a string or passed as a document.

The practical consequence for tool authors: a tool cannot read user documents to answer a question about people. A feature that legitimately needs user data ships a narrow tool that returns exactly the fields it needs, rather than handing the model the document.

```javascript
self.apos.ai.can(req, 'view', '@apostrophecms/user'); // false, always
```

## Tools

Tools are how a model does things: read content, search, draft copy, change a field. The engine owns the loop; you own the handlers.

### `addTool(definition)`

Tools are registered in a module's `init`, from core, Pro, project or third-party code — the same call for everyone.

#### The smallest tool that works

Four required fields, plus the one option worth setting from the very first tool:

<AposCodeBlock>

```javascript
export default {
  init(self) {
    self.apos.ai.addTool({
      name: 'count_pages',
      description: 'Count the published pages on this site.',
      kind: 'query',
      input: { type: 'object' },
      async handler(req) {
        return { total: await self.apos.page.find(req).toCount() };
      }
    });
  }
};
```
  <template v-slot:caption>
    modules/page-tools/index.js
  </template>
</AposCodeBlock>

`input` is a JSON Schema describing the arguments the model may pass. This tool takes none, so `{ type: 'object' }` — an object with nothing in it — is the whole schema.

**A handler must always return an object.** Not a string, not a number, not an array — `{ total: 42 }` rather than `42`. That holds whether or not the tool declares a result [`schema`](#the-definition): the schema adds validation on top, it is not what makes the object required. Returning anything else is a bug and stops the call. Whatever object you return is serialized as-is, and that is what the model reads.

`kind: 'query'` says the tool only reads. Queries the model asks for together run in parallel; without it a tool defaults to `'action'` and runs serially, one after another. Tag your read-only tools and a model that asks for six of them at once gets its answer in the time of the slowest, not the sum. See [Kinds and scheduling](#kinds-and-scheduling).

Use it by name:

```javascript
await self.apos.ai.generate(req, 'How many pages does this site have?', {
  tools: [ 'count_pages' ]
});
```

#### Giving the model arguments

Describe them in `input` and they arrive on `args`, already validated — a call whose arguments do not fit never reaches your handler.

```javascript
self.apos.ai.addTool({
  name: 'find_pages',
  description: 'Search pages by title. Returns matching pages with their ids and slugs.',
  kind: 'query',
  input: {
    type: 'object',
    properties: {
      search: { type: 'string', description: 'Words to match against the title' },
      limit: { type: 'integer', minimum: 1, maximum: 50, default: 10 }
    },
    required: [ 'search' ]
  },
  async handler(req, args) {
    const pages = await self.apos.page
      .find(req, { title: new RegExp(self.apos.util.regExpQuote(args.search), 'i') })
      .project({ title: 1, slug: 1 })
      .limit(args.limit)
      .toArray();

    return {
      pages: pages.map(({ _id, title, slug }) => ({ _id, title, slug }))
    };
  }
});
```

Two things this buys you beyond validation: the `description` on each property is read by the model, so it is worth writing, and a `default` is filled in when the model omits the argument — `args.limit` is `10` here even when the model never mentions it.

#### The definition

| Field | Required | Meaning |
|---|---|---|
| `name` | ✓ | 1–64 letters, digits, `_` or `-`, starting with a letter — the intersection of the provider naming rules. Unique; re-registering overrides (last wins), so a project can replace a standard tool. |
| `description` | ✓ | What the model chooses the tool by. Treat it as part of the prompt. |
| `input` | ✓ | JSON Schema (draft 2020-12) with an object root. Sent to the provider. Declared `default` values are written into the arguments the handler receives when the model omits them — the transcript still records the call as the model made it. May also be a function returning the schema, called once at activation, for a schema that depends on the site's configuration. |
| `handler` | ✓ | An `async (req, args)` function, or a `'moduleName:methodName'` string resolved at activation. |
| `schema` | | JSON Schema for the handler's *result*. Internal: never sent to the model. Validated on every call; the result is serialized for the model verbatim either way, never coerced. |
| `kind` | | `'query'`, `'action'` (default) or `'agent'`. See [Kinds and scheduling](#kinds-and-scheduling). |
| `tags` | | Strings to query the registry by. Some tags offer the tool to the built-in assistant and MCP clients — see [Tags that offer a tool to the assistant and MCP clients](#tags-that-offer-a-tool-to-the-assistant-and-mcp-clients). |
| `label` | | Human-facing name for chat logs and activity trails; may be an i18n key. Defaults from the name (`find_pages` → `Find Pages`). Never sent to the model. |
| `maxResultChars` | | Result-size budget in serialized characters. See [Errors in handlers](#errors-in-handlers). |
| `summary` | | A `(args, result)` function describing what a call did, for a UI that shows it, such as the assistant's steps. See [Summaries](#summaries). Never sent to the model. |

A fuller registration:

```javascript
self.apos.ai.addTool({
  name: 'find_pages',
  description: 'Search pages by title. Returns matching pages with their ids and slugs.',
  kind: 'query',
  input: { /* as above */ },

  // Human-facing name for a chat log or activity trail. Never sent to the
  // model. Defaults to 'Find Pages', derived from the name
  label: 'Find Pages',

  // Query the registry by these; a feature can then assemble its toolset
  // with getTools({ tags: [ 'page-tools' ] }) instead of naming tools one
  // by one. Don't tag a tool `content`, `assistant` or `mcp` unless the
  // built-in assistant or MCP clients should get it too
  tags: [ 'page-tools', 'read' ],

  // A safety net on YOUR result: a size budget, so a broad search cannot
  // flood the context window. Over budget, the model is told the size and
  // asked for less rather than being handed the payload
  maxResultChars: 20000,

  // Optional result schema. It is NOT sent to the model - it is an internal
  // check that your handler returns what you think it returns. A mismatch is
  // treated as a bug in your code, so add it once a tool matters, not to get
  // started
  schema: {
    type: 'object',
    properties: {
      pages: {
        type: 'array',
        items: {
          type: 'object',
          properties: {
            _id: { type: 'string' },
            title: { type: 'string' },
            slug: { type: 'string' }
          },
          required: [ '_id', 'title', 'slug' ]
        }
      }
    },
    required: [ 'pages' ]
  },

  // Either form works: an inline function, or 'moduleName:methodName'
  // naming a method on any module, resolved at startup
  handler: 'page-tools:findPages'
});
```

#### The registry is static and frozen

- Register in `init`, which is early enough for any module. Registration must happen before `apostrophe:ready` — `init` always is. Registering later, from a route or a handler on a later event, throws.
- Only registered tools can participate in a call. `generate` selects them **by name**; definitions never travel through a call.
- Everything but the name is validated at activation, and any problem **fails the boot** with a message naming the tool.
- `'moduleName:methodName'` handlers resolve at activation, so registration order and module overrides do not matter.
- Registering an existing name overrides it, last module wins — how a project replaces a tool it did not write.

#### Summaries

A tool's `summary` tells a UI what one call did, in terms a person reads: the assistant shows it on each step of a request. Without one, the UI shows the step with no summary.

It's called with the arguments as the model gave them, and the result, which is `null` when the call failed or hasn't returned. It returns an array of items, each one of:

- **A document:** `{ _id, title, locale, action }`. Only `_id` is required. A missing title is read from the document.
- **A type:** `{ type, action }`. Only `type` is required.
- **Text:** `{ text, title, type, locale }`. `text` is an i18n key or plain text, translated with the other properties as its interpolation values.

`action` names what happened to a document or type, such as `'edited'` or `'published'`, from the list the UI knows. An item with an action the UI doesn't know shows without one.

```javascript
summary(args, result) {
  return [ { _id: args._id, action: result ? 'edited' : null } ];
}
```

### `removeTool(name)`

Takes a tool out of the registry, so no call and no tag selection ever sees it. Use it to remove a standard tool the site shouldn't offer:

```javascript
export default {
  init(self) {
    // No image generation in the assistant on this site
    self.apos.ai.removeTool('generate_image');
  }
};
```

A removal wins whatever the module order: a tool registered later under a removed name still never activates. Removing a name nobody registers does nothing. Like `addTool`, it must run before `apostrophe:ready`, so call it in `init`. Calling it later throws.

### `hasTool(name)` · `getTool(name)` · `getTools([options])`

```javascript
self.apos.ai.hasTool('find_pages');            // boolean
self.apos.ai.getTool('find_pages');            // the activated definition, or undefined
self.apos.ai.getTools();                       // all of them
self.apos.ai.getTools({ tags: 'content' });    // by tag (a single tag may be a string)
self.apos.ai.getTools({ tags: [ 'read', 'write' ] }); // union
```

::: warning
Treat the returned array and definitions as read-only — the registry hands out the objects it holds, not copies.
:::

This is how a feature builds its toolset:

```javascript
const tools = self.apos.ai.getTools({ tags: [ 'page-tools' ] }).map(tool => tool.name);
await self.apos.ai.generate(req, { messages, tools });
```

### Tags that offer a tool to the assistant and MCP clients

Most tags are yours to choose. Four are read by core: the [built-in assistant](/guide/ai-assistant.md) and the [MCP server](/guide/mcp-server.md) each offer their model every tool with the tags they select.

| A tool tagged… | The assistant | MCP clients |
| --- | --- | --- |
| `content` | ✓ | ✓ |
| `assistant`, with or without `content` | ✓ | |
| `mcp`, with or without `content` | | ✓ |
| `browser`, with `content` or `assistant` | ✓ | |
| none of `content`, `assistant` or `mcp` | | |

So tag a tool `content` when you mean both to offer it, and `assistant` or `mcp` for just one. A tool tagged `mcp` never reaches the assistant, and one tagged `assistant` or `browser` never reaches MCP clients, whatever other tags it has. A tool with none of `content`, `assistant` or `mcp` is only used by your own `generate` calls.

A tool that changes content should write through [`apos.aposHarness.writeDocuments()`](/reference/modules/harness.md#async-writedocuments-req-targets), so its changes are recorded and can be reverted like the standard tools'. See [Adding your own tools](/guide/ai-assistant.md#adding-your-own-tools).

### Kinds and scheduling

`kind` declares a tool's consequence class, and scheduling follows from it.

| Kind | Meaning | Scheduling |
|---|---|---|
| `query` | Effect-free. | All queries in a batch run in parallel. |
| `action` (default) | Has effects. | Actions run serially, in the order the model requested them. Never re-run, never reordered. |
| `agent` | The handler makes its own `generate` call — a subagent with its own budgets. | Serial, like an action. |

When a model turn requests several tools, queries all run first and together, then actions follow in model order.

**Nesting is one level deep.** A handler may run a subagent; the subagent's tools may not `generate` further. At the allowed depth, `agent` tools are silently dropped from the set rather than rejected — so a toolset needs no curating per depth — and a `generate` call below that level throws `invalid`.

### The handler contract

```javascript
async function handler(req, args) {
  // args: the model's arguments, validated against `input`, with declared
  // defaults filled in, plus args._context
  return { /* always an object */ };
}
```

- `req` is the caller's request, cloned and stamped with the AI nesting depth. The original is untouched, so concurrent calls sharing it are unaffected.
- The handler **must return an object — always**, including when the tool declares no result `schema`. A string, a number, an array or `undefined` is a bug and stops the call.
- A declared result `schema` adds validation on top of that requirement; it is not what creates it. With one, the object is checked against it on every call. Without one, it only has to be an object.
- Either way the object is serialized for the model exactly as returned — never coerced, never normalized, never mutated.

`args._context` is injected by the engine *after* argument validation, so a model-provided property can never pose as core injection.

| `_context` property | Meaning |
|---|---|
| `call` | `{ id, name }` — the request this handler is answering, so a handler that records what it did can say which call it was. |
| `depth` | The nesting depth of this batch. |
| `signal` | The call's abort signal, when it has one. |
| `input` | This call's entry from `toolInput`, on a continued run only. Never the whole map — a handler sees only its own answer. |

### Permissions in handlers

The engine never checks permissions for you. A tool handler is ordinary server code and must authorize its own work against `req`.

```javascript
async function archivePage(req, args) {
  const page = await self.apos.page.find(req, { _id: args._id }).toObject();

  if (!page) {
    throw self.apos.error('aiToolError', 'no page with that id');
  }
  if (!self.apos.ai.can(req, 'edit', page)) {
    throw self.apos.error('forbidden', 'you may not edit this page');
  }
  // …
}
```

Note the difference in the two throws — which brings us to:

### Errors in handlers

A throw from a handler has three possible outcomes, and **the error code alone decides which**.

**1. Recoverable — `aiToolError`.** The message is fed back to the model as this call's result, siblings are unaffected, and the loop continues. Use it for anything the model can correct: a bad id, an empty search, a value out of range.

```javascript
throw self.apos.error('aiToolError', 'no page with that id; call find_pages first');
```

**2. Pause — `aiInput`.** The run does not fail; it stops and returns with `finishReason: 'input'`, carrying the ask for you to put to the user. Use it when the handler cannot finish without outside input — a confirmation, a choice, a missing value.

```javascript
throw self.apos.error('aiInput', 'confirmation required', {
  question: 'Archive 12 pages?',
  choices: [ 'yes', 'no' ]
});
```

The throw's `data` is the ask. [Suspension](#suspension-asking-the-user-mid-run) covers the whole round trip, including how to continue the run once the user answers. In a nested run this converts to `aiToolError` — a delegated run has no one to ask.

**3. Hard stop — anything else.** The throw propagates and ends the whole call, and no trace of it ever reaches a model-bound message. Use it for authorization failures, infrastructure failures and bugs.

Two further failures the engine generates for you, without a throw from your handler, both recoverable:

- **Invalid arguments.** Arguments that do not satisfy `input` never reach the handler; the validation message goes back to the model.
- **Oversized results.** A result over `maxResultChars` is withheld, and the model is told the actual size, the budget and the largest properties, so it can ask for less. A result that violates the declared result `schema`, by contrast, is a handler bug: it stops the call, and nothing about it is fed back.

### A subagent tool

```javascript
self.apos.ai.addTool({
  name: 'draft_section',
  description: 'Write a section of body copy on a given topic.',
  kind: 'agent',
  input: {
    type: 'object',
    properties: {
      topic: { type: 'string' },
      words: { type: 'integer', default: 200 }
    },
    required: [ 'topic' ]
  },
  async handler(req, args) {
    const result = await self.apos.ai.generate(req, {
      system: 'You write clean, plain body copy. No headings.',
      messages: [ { role: 'user', content: `Write ~${args.words} words about: ${args.topic}` } ],
      effort: 'low'
    });

    return { text: result.text };
  }
});
```

The subagent inherits the stamped `req`, so its own tools cannot `generate` further.

## Adapter helpers

These exist for adapter authors. See [writing a new adapter](/reference/modules/ai-adapter-openai-compatible.md#writing-a-new-adapter).

| Method | Meaning |
|---|---|
| `addAdapter(adapter)` | Register an adapter. Called from the adapter module's `init`. Re-registering a name overrides it, so a custom adapter can replace a standard one. |
| `getAdapter(name)` | The adapter registered under `name`, or `undefined`. |
| `normalizeHttpError(error, [options])` | Map a transport error onto an apos error code, with `status`, `kind`, `retryAfter` and `requestId` hints on `error.data`. |
| `parseRetryAfter(value)` | A `Retry-After` count or HTTP date → seconds. |
| `requireApiKey(adapter)` | The boot-time key check nearly every `validate()` is. |
| `pause(ms)` | Await a delay. Useful for spacing requests an adapter fans out — the `google` adapter uses it to stagger the concurrent calls a multi-image request becomes. |
| `logError` | Emit a record under `@apostrophecms/ai`, so adapter failures land in the same log stream rather than under the adapter's own module name. |

## Server events

| Event | Payload |
|---|---|
| `beforeGenerate` / `afterGenerate` | `(req, context)` — one shared mutable object carrying `callId`, `provider`, `request` and, afterwards, `result`. Handlers can enrich the request and correlate the two. `afterGenerate` fires only when the call returns. |
| `beforeGenerateImage` / `afterGenerateImage` | The same, around an image call. |
| `beforeToolCall` / `afterToolCall` | `(req, payload)` — `call`, `tool`, and afterwards `result`, `error` or `suspended`. |
| `usage` | `(req, record)` — one record per provider response, the unit providers bill. See [Tracking AI usage](#tracking-ai-usage). |

<AposCodeBlock>

```javascript
export default {
  handlers(self) {
    return {
      '@apostrophecms/ai:beforeGenerate': {
        addHouseStyle(req, context) {
          context.request.system = `${context.request.system || ''}\nHouse style: British English.`;
        }
      }
    };
  }
};
```
  <template v-slot:caption>
    modules/house-style/index.js
  </template>
</AposCodeBlock>

Because every AI call passes through these events, they are the one place to audit what AI did project-wide — no feature has to opt in.

<AposCodeBlock>

```javascript
export default {
  handlers(self) {
    return {
      '@apostrophecms/ai:afterGenerate': {
        // One entry per finished call, with its total usage
        async recordCall(req, context) {
          await self.db.insertOne({
            at: new Date(),
            userId: req.user?._id,
            callId: context.callId,
            provider: context.result.provider,
            model: context.result.model,
            usage: context.result.usage,
            finishReason: context.result.finishReason
          });
        }
      },
      '@apostrophecms/ai:afterToolCall': {
        // What the AI actually did, tool by tool
        async recordAction(req, payload) {
          if (payload.tool.kind === 'query') {
            return;
          }
          await self.db.insertOne({
            at: new Date(),
            userId: req.user?._id,
            tool: payload.tool.name,
            input: payload.call.input,
            outcome: payload.error ? 'error' : 'ok'
          });
        }
      }
    };
  }
};
```
  <template v-slot:caption>
    modules/ai-audit/index.js
  </template>
</AposCodeBlock>

What makes this a real trail: the events fire for every call, background jobs and subagents included, and `afterToolCall` sees the arguments as validated, so what you record is what the handler actually ran with. Skipping `kind: 'query'` keeps the trail to actions that changed something. `afterGenerate` fires only when a call returns, so its total is a summary of finished work, not a bill: for that, see [Tracking AI usage](#tracking-ai-usage).

::: info
One gap to know about: a handler that fails with a hard-stopping error propagates immediately, so `afterToolCall` does not fire for it. Pair with `beforeToolCall` — which always fires — when the trail must show attempts as well as outcomes.
:::

## Tracking AI usage

`@apostrophecms/ai:usage` fires once for every response a provider sends back, with that response's own token counts. It is the complete, low-level record of what was billed: a project that bills its own customers for AI, or just wants to know what AI costs, listens to it and nothing else. Apostrophe reports tokens; it never computes a price, because prices change and belong to whoever holds the provider contract.

Why one record per response, rather than one per call:

- **Providers price each request on its own.** Some models charge higher rates for a request whose prompt passes a size threshold, and cached tokens count toward that size. A tool-calling call makes several requests whose prompts grow turn by turn, so one call can straddle the threshold. Only per-request counts can be priced exactly.
- **Responses that were billed but discarded are reported too.** A response the engine rejects — malformed, or structured output that does not match the schema — was still billed, and the engine asks again. A call that stops partway, refused by the model or stopped by a tool handler, has already paid for its earlier turns. None of these reach `afterGenerate`; every one of them is a `usage` record.

### The record

```javascript
{
  callId: 'clxyz…',            // the generate or generateImage call; also on its event context
  parentCallId: 'clabc…',      // the delegating call, on a subagent's records only
  kind: 'chat',                // 'chat' or 'image'
  provider: 'anthropic',
  model: 'claude-sonnet-5-5',    // what answered, as the provider reported it
  step: 2,                     // the model turn within the call, counting from 1
  attempt: 1,                  // the retry attempt within that turn, counting from 1
  outcome: 'accepted',         // or 'rejected': billed, but retried or the call stopped
  usage: { inputTokens: 41200, outputTokens: 310, cacheReadTokens: 38000, cacheWriteTokens: 2900 },
  cache: 'short',              // the cache policy the request asked for: false, 'short' or 'long'
  metadata: { /* a copy of the usageMetadata option */ },
  at: new Date()
}
```

| Property | Meaning |
|---|---|
| `callId` | The call the response belongs to. The same value is `context.callId` on that call's `beforeGenerate` / `afterGenerate` (or image) events, so a record joins its call. |
| `parentCallId` | On a [subagent](#a-subagent-tool)'s records: the call whose tool started it. |
| `kind` | `'chat'` or `'image'`. |
| `provider`, `model` | The provider entry, and the model as the provider reported it — possibly a dated snapshot of the one requested. |
| `step`, `attempt` | Which model turn of the call, and which retry attempt of that turn. An attempt that failed with an HTTP error sent nothing back and has no record, but still advances `attempt`. |
| `outcome` | `'accepted'` when the engine kept the response, `'rejected'` when it threw it away. Both were billed. |
| `usage` | This response's counts, shaped like the [call's `usage`](#the-return-value): `inputTokens` is every input token billed, cached or not; `cacheReadTokens` and `cacheWriteTokens` are the parts of it the provider's prompt cache served or stored, and `imageInputTokens` and `imageOutputTokens` the parts of either total that were images, each present when the provider reports it. On an image record, present only when the provider reported tokens. |
| `cache` | Chat only: the cache lifetime the request asked for. Providers that price cache lifetimes differently bill writes by it. |
| `images`, `quality`, `aspect`, `size` | Image only, describing what was made: how many images came back; `quality` and `aspect` as the call resolved them, in Apostrophe's own vocabulary, before the adapter translated them; and `size`, the provider's native pixel size, when its dialect works in one. |
| `metadata` | A copy of the [`usageMetadata`](#labeling-records-with-metadata) option, `{}` by default. Each record gets its own shallow copy, so changing a top-level key on one record never reaches another. |
| `mock` | `true` under [mock mode](#mock-mode-and-testing): the counts are an estimate and nothing was billed. Absent otherwise. |
| `at` | When the response arrived. |

**Summing records.** Count every record, rejected ones included. A subagent's work is its own call with its own records, and the delegating call's `usage` leaves it out, so summing every record counts each token exactly once.

**Pricing a record.** Price each record by itself, against the provider's price list:

- Pick the rate tier from the record's own `usage.inputTokens`, the full prompt of that request.
- The uncached share is `inputTokens - cacheReadTokens - cacheWriteTokens` (an absent share counts as zero). Price the uncached share, the cache reads and the cache writes at their own rates, using the write rate that matches the record's `cache` lifetime.
- Price `outputTokens`, which includes any reasoning tokens.
- Price image records from `usage` when it is present: the shipped image providers bill images as tokens. Where the price list has a separate rate for image tokens, price `imageInputTokens` and `imageOutputTokens` at it and the rest of each total at the text rate; the rest of an image record's `outputTokens` is text and reasoning. `images`, `quality` and `size` are there for a provider that prices per image instead.

### Collecting records

A `usage` handler is awaited inside the AI call, like every event handler, so it should hand records off rather than make a slow network call per response. A handler that throws is logged as a [`hook` record](#the-event-types) and never fails the AI call. The module below batches records and sends them to a central billing service once a minute:

<AposCodeBlock>

```javascript
export default {
  init(self) {
    self.pending = [];
    self.timer = setInterval(() => self.flushUsage(), 60 * 1000);
    // Don't keep command-line tasks running just for this timer
    self.timer.unref();
  },
  handlers(self) {
    return {
      '@apostrophecms/ai:usage': {
        collect(req, record) {
          // Mock mode estimates; nothing was billed
          if (record.mock) {
            return;
          }
          self.pending.push({
            ...record,
            userId: req.user?._id
          });
        }
      },
      'apostrophe:destroy': {
        async flushOnShutdown() {
          clearInterval(self.timer);
          await self.flushUsage();
        }
      }
    };
  },
  methods(self) {
    return {
      async flushUsage() {
        const batch = self.pending.splice(0);
        if (!batch.length) {
          return;
        }
        try {
          await self.apos.http.post('https://billing.example.com/ai-usage', {
            body: batch
          });
        } catch (e) {
          // Keep the batch for the next flush
          self.pending.unshift(...batch);
          self.logError('usage-flush-failed', e.message, { records: batch.length });
        }
      }
    };
  }
};
```
  <template v-slot:caption>
    modules/ai-usage/index.js
  </template>
</AposCodeBlock>

The queue lives in memory, so it is a sketch rather than a ledger: records still pending when the process crashes are lost, and a long billing-service outage grows the queue without limit. Where every record must survive, write it to a collection of your own instead and send or total it from there. Either way, store each record whole, so it can be priced or re-priced later.

### Labeling records with metadata

The `usageMetadata` option is copied onto every record as `metadata` — a place for whatever your billing needs to know that the engine does not, such as which customer or plan the instance serves:

```javascript
'@apostrophecms/ai': {
  options: {
    usageMetadata: {
      tenant: 'acme',
      plan: 'enterprise'
    }
  }
}
```

In a multisite project, the `@apostrophecms-pro/multisite` extension sets it on every instance: `{ instance: 'site', siteId, shortName }` on each site — `siteId` is the site's `_id` and the key to total by, `shortName` a label that may be renamed — and `{ instance: 'dashboard' }` on the dashboard. Add keys of your own by returning `usageMetadata` from the [`sites(site)` function](/tutorials/passing-site-data-in-multisite.md), or from the `dashboard` option for the dashboard:

```javascript
sites(site) {
  return {
    modules: {
      '@apostrophecms/ai': {
        options: {
          usageMetadata: { plan: site.plan }
        }
      }
    }
  };
}
```

Your keys are deep-merged with multisite's, and yours win on a collision, so avoid reusing `instance`, `siteId` or `shortName`. A `usageMetadata` option set in `sites/modules/@apostrophecms/ai/index.js` is replaced by multisite's, because configuration passed from `app.js` takes precedence over a module file's `options`. Use `sites(site)` instead.

To label a single call rather than the whole instance, add keys to `record.metadata` in a `usage` handler. The handler receives the call's own `req` (a subagent's records get a clone of it), so a property the calling code sets on `req` before calling `generate` can be read there. Handlers run in the order they were registered: module by module in the order modules initialize, which for project modules follows `app.js`, then in the order declared within a module. Put the labeling handler in a module that initializes before the collecting one, or do the labeling in the collecting handler itself.

### What a record cannot tell you

A record exists only for a response that arrived with readable token counts. Three things can be billed, or partly billed, without one:

- **Cancellation.** A call cancelled through its `signal` abandons the provider request in flight. The provider may still bill the work it did, but no response ever arrives.
- **HTTP errors.** An attempt that failed with an HTTP error sent nothing back, so there is nothing to report. When a later attempt succeeds, its record's `attempt` shows the gap.
- **Unreadable counts.** A response whose token counts the engine could not read leaves a [`usage-unreported`](#the-event-types) log record instead, carrying `provider`, `model`, `callId` and `attempt`. An image response is still reported, without `usage`, since its images are billed either way.

## Error codes

| Code | HTTP | When |
|---|---|---|
| `invalid` | 400 | The caller's mistake — thrown before any provider is touched. |
| `aiRetry` | 503 | A transient provider failure that outlasted the retry budget. |
| `aiRefusal` | 422 | The model refused. Never retried. |
| `aiToolError` | 422 | A recoverable tool failure. See [Errors in handlers](#errors-in-handlers). |
| `aiInput` | 422 | A tool handler needs outside input. See [Suspension](#suspension-asking-the-user-mid-run). |
| `forbidden` | 403 | Standard, from adapter error normalization of a 401 or 403. |
| `notfound` | 404 | Standard, from adapter error normalization of a 404. |

**Retry policy.** Only `aiRetry` is retried. The provider's `Retry-After` (in seconds) replaces the computed backoff; otherwise the delay is exponential from `retryBaseDelay`, scaled by a random factor so synchronized clients spread out. `retryAttempts` and `retryMaxElapsed` bound the whole thing.

**A bad answer is a retry, not a short success.** A malformed assistant turn, an empty image batch, or structured output that does not conform to the schema all travel the retry path rather than returning truncated.

Every failure is logged, whether it is thrown or swallowed.

## Logging

The engine's observability is structured logging, not a collection you have to fetch: every retry decision, every stop and every non-fatal failure emits one record through [Apostrophe's standard logging](/reference/modules/log.md). There is no debug mode to switch on — the records are there in production, at `warn` and `error`, which the default filter keeps.

**One module to filter on.** Every record is emitted by `@apostrophecms/ai`, including the ones adapters raise (an adapter logs through `apos.ai.logError`). So one filter catches everything AI, whichever provider was involved.

**The envelope.** Records carry the standard Apostrophe log fields — `module`, `type`, `severity` and the message exactly as written; the module name and event type are **fields, not a message prefix** — plus the request fields, because `req` is always passed: `url`, `path`, `method`, `ip`, `query` and `requestId`. That last one is Apostrophe's per-request id, so every record of one editor action correlates.

### The event types

| `type` | Severity | Emitted when |
|---|---|---|
| `retry` | `warn` | One transient provider failure, about to be retried. |
| `failure` | `error` | A call stopped — the error is being thrown to the caller. |
| `image-partial` | `error` | An image batch delivered fewer images than requested: some of the parallel provider requests failed, but not all, so the call still succeeds with what arrived. |
| `notify` | `error` | A background job's progress event could not be delivered to the browser. |
| `hook` | `error` | A caller hook threw where its throw must not replace what is already happening — `onEnd`, the end report of a tool call that is already failing, or a `usage` handler. |
| `usage-unreported` | `warn` | A provider response carried token counts the engine could not read, so it has no [usage record](#tracking-ai-usage). |
| `watcher` | `error` | A background job's cancellation watcher died. The run continues, but a cancel request can no longer stop it before it finishes. |

### The fields on `retry` and `failure`

These two share one data shape, so a rate limit, an overload, a timeout and a bad configuration are all tellable apart from a single record.

| Field | Meaning |
|---|---|
| `provider`, `model` | The resolved route the call was using. |
| `code` | The normalized apos error code: `aiRetry`, `aiRefusal`, `forbidden`, `invalid`, … |
| `status` | The provider's HTTP status, when there was one. |
| `kind` | `rateLimit`, `overload`, `timeout` or `network` — on transient failures. |
| `requestId` | The provider's own request id, when it issues one. This is what a support ticket with the provider needs. Distinct from the envelope's Apostrophe `requestId`. |
| `retryAfter` | Seconds the provider asked us to wait, when it said so. |
| `attempt` | Which attempt this was, counting from 1. |
| `elapsed` | Milliseconds since the first attempt of this call. |
| `action` | `'retry'` or `'stop'` — what the engine did about it. |
| `delay` | Milliseconds waited before the next attempt (`retry`), or the delay that would have overrun the budget (`failure`, budget stop). |
| `reason` | On `failure` only: `'attempts'` (the attempt cap was reached) or `'budget'` (the next delay would land past `retryMaxElapsed`). Absent means the code was simply not retryable — retrying was never on the table. |
| `stack` | On `failure` only: the stack of the original throw, which is the useful trace when an adapter wrapped a client error. |

`image-partial` carries `provider`, `model`, `code`, `status`, `kind`, plus `requested` and `delivered`. `notify` carries `jobId`, `stage` and `stack`. `hook` carries `stack`, plus `jobId` and `hook: 'onEnd'` (for `onEnd`), the tool name (for a tool's end report), or `event: 'usage'` and `callId` (for a `usage` handler). `watcher` carries `jobId` and `stack`. `usage-unreported` carries `provider`, `model`, `callId` and `attempt`.

### Reading them

| What you see | What it means |
|---|---|
| A run of `retry` with `kind: 'rateLimit'` | The provider is throttling you. `retryAfter` is what it asked for. |
| `failure` with `reason: 'attempts'` or `'budget'` | Transient failures outlasted the retry budget. Raising `retryAttempts` or `retryMaxElapsed` is the lever. |
| `failure` with no `reason`, `code: 'forbidden'` or `'invalid'` | Credentials or configuration. Retrying would never have helped, and the engine did not try. |
| `failure` with `code: 'aiRetry'` and a malformed message | The provider answered, but broke its contract. Usually an adapter or a model-behavior problem, not an outage. |

**The swallowed failures matter most.** `notify`, `hook`, `watcher`, `image-partial` and `usage-unreported` all record something that did *not* fail the run: a broken progress transport, a throwing hook, a dead cancellation watcher, a partial image batch and a response with unreadable token counts are all survivable by design. That is exactly why they are logged — without the record they would be invisible. If a user reports "the progress bar froze but the job finished", `notify` is the first thing to look at.

### Configuring

Standard [Apostrophe log filtering](/reference/modules/log.md#filter). The production default (`warn` and `error`) keeps every AI record, so usually there is nothing to do. To keep AI records while quieting everything else:

```javascript
'@apostrophecms/log': {
  options: {
    filter: {
      '*': { severity: [ 'error' ] },
      '@apostrophecms/ai': { events: [ 'retry', 'failure', 'image-partial' ] }
    }
  }
}
```

The same through the environment, which overrides the option:

```bash
APOS_FILTER_LOGS='*:severity:error;@apostrophecms/ai:events:retry,failure'
```

::: warning For adapter authors
Everything an adapter puts on a normalized error's `data` — `status`, `kind`, `retryAfter`, `requestId` — is written verbatim into these records. Treat `error.data` as log-bound: **never put keys, credentials or personal data there.**
:::

## Mock mode and testing

`APOS_AI_MOCK=1` answers every AI call offline, through the real pipeline — routing, validation, the tool loop, retries and error normalization all still run. The environment variable is read once at startup.

```bash
APOS_AI_MOCK=1 npm run dev
```

- With providers configured, real routing still applies, so the configuration stays exercised.
- With no providers at all, placeholder routing stands in and `apos.ai.active` is still `true` — features work with no key anywhere.
- `apos.ai.mockMode` tells feature code it is in mock mode, for a UI that wants to label placeholder output as such.
- [Usage records](#tracking-ai-usage) are still emitted, with estimated counts and `mock: true`, so usage handlers are testable offline.
- Chat calls return `[mock] <the last user text>`; a structured call returns a deterministic object conforming to its schema; image calls return placeholder pixels.

Script the mock for tests:

```javascript
'@apostrophecms/ai': {
  options: {
    // Return a full assistant turn, a { text } shorthand, or undefined to
    // fall through to the built-in default. req comes first, like every AI
    // surface, so a mock can answer per current user.
    mock(req, request) {
      if (request.messages.at(-1).content[0].text.includes('headline')) {
        return { text: 'Spring Gardening Made Simple' };
      }
    },
    mockImage(req, request) {
      return [ { type: 'png', data: myFixtureBase64 } ];
    }
  }
}
```

Two things this enables that are worth calling out:

- A scripted mock turn may request tools, and the loop then runs your **real handlers** — so tool code is fully testable offline.
- A mock that throws normalized codes exercises the real error paths, retries included, because errors pass through the mock's normalization untouched.




