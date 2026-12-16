---
extends: '@apostrophecms/doc-type'
---

# `@apostrophecms/piece-type`

<AposRefExtends :module="$frontmatter.extends" />

This module is the foundation for all [piece types](/guide/pieces.md) in Apostrophe. It is not typically configured or referenced in project code directly since each piece type should be managed independently in most cases. For example, the options documented below would be configured on a custom piece type, e.g., `article`, rather this piece type base module.

The only reason to configure this module directly would be to apply the changes to *every* piece type, including those in Apostrophe core (e.g., `@apostrophecms/user`).

## Options

|  Property | Type | Description |
|---|---|---|
| [`autopublish`](#autopublish) | Boolean | Set to `true` to publish all saved edits immediately. |
| [`cache`](#cache) | Object | Provides control over cache headers for the REST API. |
| [`label`](#label) | String | The human-readable label for the doc type. |
| [`localized`](#localized) | Boolean | Set to `false` to exclude the doc type in the locale system. |
| [`perPage`](#perpage) | Integer | The number of pieces to include in a set of `GET` request results. |
| [`pluralLabel`](#plurallabel) | String | The plural readable label for the piece type. |
| [`publicApiMaxPerPage`](#publicapimaxperpage) | Integer | The largest `perPage` value accepted by public REST API requests. Defaults to `100`. |
| [`publicApiProjection`](#publicapiprojection) | Object | Piece fields to make available via a public REST API route. |
| [`quickCreate`](#quickcreate) | Boolean | Set to `true` to add the piece type to the quick create menu. |
| [`searchable`](#searchable) | Boolean | Set to `false` to remove the piece type from search results. |
| `showCreate` | Boolean | Set to `false` to disable UI related to creating new pieces of that type. |
| `showArchive` | Boolean | Set to `false` to disable UI related to archiving pieces of that type. |
| `showDiscardDraft` | Boolean | Set to `false` to disable UI related to discarding draft pieces of that type. |
| `showDismissSubmission` | Boolean | Set to `false` to disable UI related to dismissing draft submissions for pieces of that type. |
| `singleton` | Boolean | Ensures no one can create a new piece of that type. You should use `singletonAuto: true` in almost all cases. |
| `singletonAuto` | Boolean | Auto-creates and ensures there is only one and only one document of this type (per locale). |
| [`sort`](#sort) | Object | The value for a piece type's default sort order query builder. |
| [`versions`](#versions) | Boolean | Set to `false` to turn off version history for this type, or `true` to turn it on for a type that would not otherwise have it. |

### `autopublish`

Set `autopublish` to `true` to automatically publish any changes saved to docs of this type. There is then effectively no draft mode for this doc type, but there will be draft document versions in the database.

The core image and file modules use this option, for example. It eliminates the need for users to think about the distinction between draft and published content while preserving the possibility of translation for different locales.

#### Example

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    autopublish: true
  },
  // ...
}
```
<template v-slot:caption>
modules/article-category/index.js
</template>
</AposCodeBlock>

### `cache`

`cache` can be set to an object with an `api` subproperty, and a `maxAge` subproperty within that, determining the cache lifetime in seconds. If enabled, Apostrophe will send a `Cache-Control` header with the specified maximum age. The actual caching is provided by the browser, or by an intermediate CDN or reverse proxy.

Note that Apostrophe already provides "cache on demand" by default, to improve performance when simultaneous `GET` requests arrive for the same piece. Unlike "cache on demand," setting the `cache` option introduces the possibility that some visitors will see older content, up to the specified lifetime.

If a user is logged in, or `req.session` has content, Apostrophe always disables caching. However such a user could encounter a previously cached document from before logging in. Apostrophe contains logic to mitigate this in the editing experience.

#### Example

```javascript
  cache: {
    api: {
      // Specified in seconds
      maxAge: 3000
    }
  }
```

### `label`

`label` should be set to a text string to be used in user interface elements related to this doc type. This includes buttons to open piece manager modals.

If not set, Apostrophe will convert the module name to a readable label by splitting the `name` property on dashes and underscores, then capitalizing the first letter of each word.

#### Example

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    label: 'Featured Article'
  },
  // ...
}
```
<template v-slot:caption>
modules/feature/index.js
</template>
</AposCodeBlock>

### `localized`

Defaults to `true`. If set to `false`, this doc type will _not_ be included in the locale system. This means there will be only one version of each doc, regardless of whether multiple locales (e.g., for languages or regions) are active. There is no distinction between draft and published, including in the database.

The "users" piece type disables localization in this way. It can also be useful for piece types that are synchronized from another system that has no notion of locales and no distinction between "draft" and "published" content.

#### Example

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    localized: false
  },
  // ...
}
```
<template v-slot:caption>
modules/administrative-category/index.js
</template>
</AposCodeBlock>

### `perPage`

In piece types, the `perPage` option, expressed as an integer, sets the number of pieces that will be returned in each "page" [during `GET` requests](/reference/api/pieces.md#get-api-v1-piece-name) that don't specify an `_id`. It also controls how many are displayed in the manager modal user interface. This value defaults to 10.

#### Example

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    perPage: 20 // REST `GET` requests will return 20 pieces per page.
  },
  // ...
}
```
<template v-slot:caption>
modules/article/index.js
</template>
</AposCodeBlock>

### `pluralLabel`

Similar to `label` for all doc types, the `pluralLabel` option sets the string the user interface will use to describe a piece type in plural contexts.

If no `pluralLabel` value is provided, Apostrophe will append the `label` (whether set manually or generated [as described](#label)), with "s", as is typical for English words. **Even in English this is often not correct, so `pluralLabel` should usually be defined explicitly.**

#### Example

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    label: 'Goose',
    pluralLabel: 'Geese'
  },
  // ...
}
```
<template v-slot:caption>
modules/goose/index.js
</template>
</AposCodeBlock>

### `publicApiProjection`

By default, the built-in Apostrophe REST APIs are not accessible without proper [authentication](/reference/api/authentication.md). You can set an exception to this for `GET` requests to return specific document properties with the `publicApiProjection` option.

This should be set to an object containing individual field name keys set to `1` for their values. Those fields names included in the `publicApiProjection` object will be returned when the `GET` API requests are made without authentication.

#### Example

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    publicApiProjection: {
      title: 1,
      authorName: 1,
      _url: 1 // 👈 Dynamic properties are allowed
    }
  },
  // ...
}
```
<template v-slot:caption>
modules/article/index.js
</template>
</AposCodeBlock>

Unauthenticated [`GET /api/v1/article`](/reference/api/pieces.md#get-api-v1-piece-name) requests would return each piece with only the `title`, `authorName`, and `_url` properties.

### `publicApiMaxPerPage`

Requests that are limited to the [`publicApiProjection`](#publicapiprojection), such as `GET` requests made without authentication, may ask for at most this many pieces per page. A larger `perPage` value is reduced to this one. Defaults to `100`. Requests with full REST API access, such as those made by users who can edit the piece type or with an API key or bearer token, are not limited by this option.

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    publicApiProjection: {
      title: 1,
      _url: 1
    },
    publicApiMaxPerPage: 50
  }
}
```
<template v-slot:caption>
modules/article/index.js
</template>
</AposCodeBlock>

### `quickCreate`

Setting `quickCreate: true` on a piece adds that piece type to the admin bar "quick create" menu. The Apostrophe admin bar user interface includes the quick create menu button to add new pieces without first opening their respective manager modals.

#### Example

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    quickCreate: true
  },
  // ...
}
```
<template v-slot:caption>
modules/article/index.js
</template>
</AposCodeBlock>

### `searchable`

<!-- TODO: link to documentation of Apostrophe search when available. -->
Setting `searchable: false` on a piece type will exclude that piece type from the results in Apostrophe's built-in search.

#### Example

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    searchable: false
  },
  // ...
}
```
<template v-slot:caption>
modules/article/index.js
</template>
</AposCodeBlock>

### `singleton`

If set to `true`, the UI is adjusted to hide any means to create a second instance of this type, and the REST API backend prevents this as well.
Set automatically for you if you set `singletonAuto: true`. We strongly recommend using `singletonAuto: true` instead, unless you need to
handle insertion of the initial piece in a way that `singletonAuto` cannot accommodate.

### `singletonAuto`

If set to `true`, ApostropheCMS will automatically insert one and only one instance of this type if missing at startup. If `localized` is not `false`, there
will be one and only one instance per locale and mode (one `draft` and one `published` instance per locale).

The user will not be permitted to insert a create instance of this type, and the REST API backend prevents this as well. When the piece is inserted
for the first time `self.newInstance()` is invoked in the usual way. Useful for types like `@apostrophecms/global` and `@apostrophecms/style`.

### `sort`

The `sort` option for a doc type defines a sorting order for requests to the database for that type. The option is set to an object containing field name keys with `1` as a property value for ascending order and `-1` for descending order.

The default sort for all doc types is `{ updatedAt: -1 }`, meaning it returns documents based on the `updatedAt` property (the date and time of the last update) in descending order. The `sort` object can have multiple keys for more specific sorting.

#### Example

This `sort` setting will return articles first based on a custom `priority` field in ascending order, then by the core `updatedAt` property in descending order.

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    sort: {
      priority: 1,
      updatedAt: -1
    }
  },
  fields: {
    add: {
      priority: {
        type: 'integer',
        min: 1,
        max: 5
      },
      // ...
    }
  }
  // ...
}
```
<template v-slot:caption>
modules/article/index.js
</template>
</AposCodeBlock>

### `versions`

Controls whether documents of this type have a [version history](/guide/document-versions.md). By default, piece types have versions unless they set `autopublish: true` or `localized: false`. Set `versions: true` to record versions for such a type anyway, or `versions: false` to turn them off.

A localized type published by hand keeps Undo Publish with `versions: false`: its two most recent publication points are still recorded. Page types accept the same option. See [Which document types have versions](/guide/document-versions.md#which-document-types-have-versions) for the full rules.

#### Example

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    versions: false
  }
  // ...
};
```
<template v-slot:caption>
modules/newsletter-signup/index.js
</template>
</AposCodeBlock>

## Related documentation

- [Pieces guide](/guide/pieces.md)
- [Pieces REST API](/reference/api/pieces.md)

## Featured methods

The following methods belong to this module and may be useful in project-level code. See the [source code](https://github.com/apostrophecms/apostrophe/blob/main/packages/apostrophe/modules/%40apostrophecms/piece-type/index.js) for all methods that belong to this module.
<!-- Some are used within the module and would just create noise here. -->

This module is meant as a base class for more specific content modules. As such, the methods should be used from those content modules, not directly from this one.

### `async find(req, criteria, builders)`

The `find()` method initiates a database query. Learn more about initiating queries [in the database query guide](/guide/database-queries.md#initiating-the-database-query). This method takes three arguments:

| Property | Type | Description |
| -------- | -------- | ----------- |
| `req` | Object | The associated request object. Using a provided `req` object is important for maintaining user role permissions. |
| `criteria` | Object | A [MongoDB criteria object](https://docs.mongodb.com/manual/tutorial/query-documents/). It is often as simple as properties that match schema field names assigned to the desired value. |
| `builders` | Object | The builders object is converted to matching [query builders](/reference/query-builders.md). |

### `getManagerApiProjection(req)`

The `getManagerApiProjection()` method defines which fields are returned when pieces are loaded in the manager modal, improving performance by reducing the amount of data transferred. By default, when `managerApiProjection` is not configured, this method returns `null`, which means all fields will be fetched. This default behavior ensures all data is available, but can be less efficient.

Setting `managerApiProjection: true` in your module's options causes the method to only include the essential fields and visible columns, which can improve performance when working with thousands of pieces. Alternatively, you can provide an object with specific field projections (e.g., `{ customField: 1, authorReference: 1 }`). When you provide an object, those fields will be returned in addition to the essential fields, which is a convenient way to include extra fields without having to extend the method.

Essential fields are always included in the projection, even if not specified in your custom projection. These essential fields are:

```javascript
{
  _id: 1,
  _url: 1,
  aposDocId: 1,
  aposLocale: 1,
  aposMode: 1,
  docPermissions: 1,
  slug: 1,
  title: 1,
  type: 1,
  visibility: 1
}
```

These fields provide document identifiers, permissions, and metadata required for the manager interface to function properly. When columns are configured for the manager view, their field names are automatically added to the projection, with any "draft:" or "published:" prefixes properly handled.

**Example: Configuring the Projection in Options**

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  options: {
    // Only return essential fields and columns
    managerApiProjection: true,

    // Or specify additional fields to include
    // managerApiProjection: {
    //   customField: 1,
    //   authorReference: 1
    // }
  }
  // ...
}
```

When extending this method, remember to use the `_super` parameter to call the original method and build upon its results. Check if the original projection is `null` before attempting to add fields, as `null` indicates that all fields should be fetched.

**Example: Extending the Projection**

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  extendMethods(self) {
    return {
      getManagerApiProjection(_super, req) {
        // Get the original projection using _super
        const projection = _super(req);

        // If projection is null, it means "fetch everything"
        if (projection === null) {
          return null;
        }

        // Add your custom fields to the projection
        projection.customField = 1;
        projection.authorReference = 1;

        return projection;
      }
    };
  }
  // ...
}
```

**When to Use Options vs. Extending the Method**

Configuring `managerApiProjection` in your options is simpler and sufficient for most use cases when you just need to add specific fields. You should use the `extendMethods` approach when you need more complex logic, such as:

1. When your projection needs to be dynamic based on the request
2. When you need to perform conditional logic to determine which fields to include
3. When you need to access other module methods or services to decide on the projection
4. When you're building upon a module that might already have extended this method

### `async insert(req, piece, options)`

The `insert()` method is used to add a new piece in server-side code. See the [guide for inserting documents in code](/guide/database-insert-update.md#inserting-a-new-piece) for more on this.

| Property | Type | Description |
| -------- | -------- | ----------- |
| `req` | Object | The associated request object. Using a provided `req` object is important for maintaining user role permissions. |
| `piece` | Object | The piece document object. |
| `options` | Object | An options object. Setting `permissions: false` will bypass all permission checks. |

### `async update(req, piece, options)`

The `update()` is used to update data for an existing piece. Note that the second argument must be a *complete piece object* to replace the existing one. You will typically use [`find()`](#async-find-req-criteria-builders) to get the existing document object, alter that, then pass it into this method. See the [guide for updating pages in code](/guide/database-insert-update.md#updating-content-documents) for more on this.

| Property | Type | Description |
| -------- | -------- | ----------- |
| `req` | Object | The associated request object. Using a provided `req` object is important for maintaining user role permissions. |
| `piece` | Object | The document object that will *replace* the existing database document. |
| `options` | Object | An options object. Setting `permissions: false` will bypass all permission checks. |

### `async applyPatches(req, piece, patches, options)`

The `applyPatches()` method applies patches to a piece in memory, as the [`PATCH` REST API route](/reference/api/pieces.md#patch-api-v1-piece-name-id) does, without saving it. Use it to check whether a patch would be accepted, or to see the piece it would produce. Call [`update()`](#async-update-req-piece-options) afterward to save the result.

The patches are applied in order. Afterward, fields the patches do not name are validated too if their `if`, `requiredIf` or dynamic `choices` depend on a field the patches changed. The method throws the same errors the `PATCH` route would, and leaves `piece` as the route would save it.

| Property | Type | Description |
| -------- | -------- | ----------- |
| `req` | Object | The associated request object. Using a provided `req` object is important for maintaining user role permissions. |
| `piece` | Object | The piece document object. It is modified in place. |
| `patches` | Array | An array of patch objects, in the format of a `PATCH` request body. Pass a single patch as an array of one. |
| `options` | Object | An options object. Setting `fetchRelationships: false` skips the check that related documents exist, for trusted code that handles missing documents itself. |

### `getBrowserData(req)`

Piece type modules' implementation of [`getBrowserData`](module.md#getbrowserdata-req). This establishes the data that is used in the browser (including by the user interface). If adjusting this **remember to [*extend* this method](/reference/module-api/module-overview.md#extendmethods-self) rather than overwriting it** to avoid breaking the UI.

## Module tasks

### `generate`

Full command: `node app [piece-type name]:generate --total=[integer]`

This task is used to generate sample documents for a given piece type. This can be helpful during project development to quickly create test content. The task will generate 10 items if the `--total` argument is *not* included. If `--total` is included with a number argument, it will generate that number of items.

For example, `node app article:generate --total=2000` will generate 2,000 documents for an `article` piece type.
