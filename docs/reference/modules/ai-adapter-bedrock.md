---
extends: '@apostrophecms/module'
---

# `@apostrophecms/ai-adapter-bedrock`

<AposRefExtends :module="$frontmatter.extends" />

The adapters for [Amazon Bedrock](https://aws.amazon.com/bedrock/). Bedrock serves other vendors' models behind its own endpoint, key and model ids, so this module doesn't have a dialect of its own: each of its adapters pairs a standard vendor adapter with Bedrock's endpoint and model ids. It registers itself at startup. There's nothing to install.

| Adapter name | Speaks | For |
|---|---|---|
| `bedrock-anthropic` | The [Anthropic](/reference/modules/ai-adapter-anthropic.md) Messages dialect | Claude models |
| `bedrock-openai` | The [OpenAI](/reference/modules/ai-adapter-openai.md) Responses dialect | OpenAI models |
| `bedrock-openai-compatible` | The [OpenAI-compatible](/reference/modules/ai-adapter-openai-compatible.md) Chat Completions dialect | Every other vendor Bedrock serves, such as Mistral or Llama |

The vendor adapters do the translating, so their options and overrides apply through Bedrock too: the Anthropic adapter's `timeout`, `version` and `thinkingBudgets`, for example, and any project-level override of its `buildBody`. Routing, retries, the agent loop and mock mode belong to [`@apostrophecms/ai`](/reference/modules/ai.md).

## Related documentation

- [`@apostrophecms/ai`](/reference/modules/ai.md): the engine, and where providers are configured
- [`@apostrophecms/ai-adapter-anthropic`](/reference/modules/ai-adapter-anthropic.md) and [`@apostrophecms/ai-adapter-openai`](/reference/modules/ai-adapter-openai.md): the dialects behind `bedrock-anthropic` and `bedrock-openai`
- [Setting up and extending the AI assistant](/guide/ai-assistant.md)

## Using it

Name a provider entry after the adapter, with its AWS region and its [cross-region inference profile](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html), and set a Bedrock API key in the environment:

```bash
export APOS_BEDROCK_KEY=...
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
          'bedrock-anthropic': {
            region: 'us-east-1',
            profile: 'us'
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

The entry's own key names the adapter, so it gets the adapter's models and its `low`, `medium` and `high` effort levels. See [`providers`](/reference/modules/ai.md#providers) for the full entry shape.

| | `bedrock-anthropic` | `bedrock-openai` | `bedrock-openai-compatible` |
|---|---|---|---|
| **Label** | Anthropic (Claude) on Amazon Bedrock | OpenAI on Amazon Bedrock | OpenAI Completions on Amazon Bedrock |
| **Default env key** | `APOS_BEDROCK_KEY` | `APOS_BEDROCK_KEY` | `APOS_BEDROCK_KEY` |
| **Settings** | `region`, `profile` | `region`, `profile` | `region` |
| **Capabilities** | The Anthropic adapter's, without image generation | The OpenAI adapter's, without image generation | The OpenAI-compatible adapter's, without image generation |

Bedrock serves no image generation through these adapters. An [`image` route](/reference/modules/ai.md#image) must name another provider, and so must the assistant's image generation.

### The key

`APOS_BEDROCK_KEY` holds a [Bedrock API key](https://docs.aws.amazon.com/bedrock/latest/userguide/api-keys.html). To use short-term keys instead, set the entry's `apiKey` to an async function that returns a current one. The engine calls it before every request:

```javascript
providers: {
  'bedrock-anthropic': {
    region: 'us-east-1',
    profile: 'us',
    async apiKey() {
      return getShortTermBedrockKey();
    }
  }
}
```

## Adapter settings

Beyond the standard entry keys, the adapters declare these settings. Both decide the price of a request, so both are copied onto every [usage record](/reference/modules/ai.md#tracking-ai-usage), with the model id actually sent to Bedrock.

| Setting | Required by | What it is |
|---|---|---|
| `region` | Every Bedrock adapter | The AWS region whose Bedrock endpoint requests go to, such as `us-east-1` or `eu-west-1`. Requests go to `https://bedrock-runtime.<region>.amazonaws.com`, unless the entry sets a `baseUrl`, such as an outbound proxy. |
| `profile` | `bedrock-anthropic`, `bedrock-openai` | The cross-region inference profile Bedrock routes requests through, such as `us`, `eu` or `global`. It's the prefix of the model id sent to Bedrock: `claude-sonnet-5-5` is sent as `us.anthropic.claude-sonnet-5-5`. |

The site stops at startup when an entry has no key, no region, a region that isn't an AWS region's name, or no profile where the adapter needs one. `bedrock-openai-compatible` refuses a `profile`: its model ids are sent as given.

## Options

| Property | Type | Default | Description |
|---|---|---|---|
| `anthropicModels` | Array | `[ 'claude-haiku-5-5', 'claude-sonnet-5-5', 'claude-opus-5-5' ]` | The Anthropic adapter's models that Bedrock serves. Only these are in `bedrock-anthropic`'s catalog. |
| `openaiModels` | Array | `[ 'gpt-6-luna', 'gpt-6.1-sol', 'gpt-6-astra', 'gpt-5.6-terra' ]` | The OpenAI adapter's chat models that Bedrock serves. Only these are in `bedrock-openai`'s catalog. |

Each list replaces the shipped one, so include the models that were already in it:

<AposCodeBlock>

```javascript
export default {
  options: {
    anthropicModels: [
      'claude-haiku-5-5', 'claude-sonnet-5-5', 'claude-opus-5-5', 'claude-opus-6'
    ]
  }
};
```
  <template v-slot:caption>
    modules/@apostrophecms/ai-adapter-bedrock/index.js
  </template>
</AposCodeBlock>

Listing a model the vendor adapter doesn't know has no effect. For a model that new, describe it in the entry's `models` instead. It's sent with the profile prefix all the same.

## Models and effort

::: info
Model lineups move with provider releases. These are what this version declares, not a permanent contract. For the live answer in a running project, call [`apos.ai.modelCatalog()`](/reference/modules/ai.md#modelcatalog).
:::

### `bedrock-anthropic` and `bedrock-openai`

Each one takes the vendor adapter's models, narrowed to the ones in `anthropicModels` or `openaiModels`, with the same metadata, and the vendor adapter's effort rows. Model ids keep the vendor's names in configuration and in results: `claude-sonnet-5-5`, not `us.anthropic.claude-sonnet-5-5`.

Default effort rows as shipped:

| Level | `bedrock-anthropic` | `bedrock-openai` |
|---|---|---|
| `low` | `claude-haiku-5-5`, reasoning `medium` | `gpt-6-luna` |
| `medium` | `claude-sonnet-5-5`, reasoning `medium` | `gpt-6.1-sol` |
| `high` | `claude-opus-5-5`, reasoning `high` | `gpt-6.1-sol`, reasoning `high` |

The site stops at startup if one of these rows names a model that isn't in the served list, for example after you remove a model from `anthropicModels`. Override that row in the entry's `effort`.

For PDFs, `bedrock-anthropic` applies Bedrock's own limits for Claude: 100 pages and 20 MB per document.

### `bedrock-openai-compatible`

It has no models and no effort rows of its own. Declare the models in the entry, by their Bedrock ids, which are sent as given, and give it effort rows:

<AposCodeBlock>

```javascript
providers: {
  mistral: {
    adapter: 'bedrock-openai-compatible',
    region: 'us-east-1',
    models: {
      'mistral.mistral-large-3-675b-instruct': {
        label: 'Mistral Large 3',
        maxOutputTokens: 32000
      }
    },
    effort: {
      low: { model: 'mistral.mistral-large-3-675b-instruct' },
      medium: { model: 'mistral.mistral-large-3-675b-instruct' },
      high: { model: 'mistral.mistral-large-3-675b-instruct' }
    }
  }
}
```
  <template v-slot:caption>
    app.js
  </template>
</AposCodeBlock>

### Several entries for one adapter

To use two regions or profiles, or a proxy beside the direct endpoint, give each one an entry of its own and name the adapter with `adapter`:

```javascript
providers: {
  'bedrock-anthropic': {
    region: 'us-east-1',
    profile: 'us'
  },
  'bedrock-eu': {
    adapter: 'bedrock-anthropic',
    region: 'eu-west-1',
    profile: 'eu',
    effort: {
      medium: { model: 'claude-sonnet-5-5', reasoning: 'medium' }
    }
  }
}
```

An entry named differently from its adapter is [aliased](/reference/modules/ai-adapter-openai-compatible.md#a-new-provider-with-no-code-at-all): it keeps the served models, but gets none of the adapter's effort rows, so give it its own when it's the default provider.

## Errors

Errors are normalized like the other adapters'. Each one carries Bedrock's request id, from the `x-amzn-requestid` header, for AWS support. A request too long for the model is recognized in Bedrock's own wording and in the vendor's, and reported as [`aiContextOverflow`](/reference/modules/ai.md#error-codes).
