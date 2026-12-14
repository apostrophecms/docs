---
title: "Content field schemas in ApostropheCMS"
---

# Content field schemas

The content **field schema** is another key concept in Apostrophe. The "schema" simply refers to the fields for a particular content type. In addition to setting fields for the user interface, it supports data validation.

Our blog post module's schema might look something like this:

<AposCodeBlock>

  ```javascript
  export default {
    extend: '@apostrophecms/piece-type',
    // 👇 The field schema
    fields: {
      add: {
        authorName: {
          label: 'Author name',
          type: 'string'
        },
        body: {
          label: 'Blog post body',
          // The `area` field type supports dynamic content widgets. It is
          // covered in the "Areas and widgets" guide section.
          type: 'area',
          options: {
            widgets: {
              '@apostrophecms/rich-text': {}
            }
          }
        }
      },
      group: {
        blogFields: {
          label: 'Blog fields',
          fields: [ 'authorName', 'body' ]
        }
      }
    }
  };
  ```
  <template v-slot:caption>
  modules/blog-post/index.js
  </template>

</AposCodeBlock>
Content schemas are configured in the `fields` setting. In this case, `fields` has two subsections: `add`, where fields are added to the schema, and `group`, which organizes the fields for the user interface.

Each property in the `add` object is a field you are including in the schema. Each property in `group` is a section of the interface, set to an array of fields to include in that section.

See the reference documentation on [the `fields` setting](/reference/module-api/module-overview.md#fields) and [individual field types](/reference/field-types/index.md) for more information.

## Using existing field groups

Fields that a piece type inherits will likely already be in field groups. This includes the default fields `title`, `slug`, and `visibility`. You can add new fields into these groups and rearrange them if needed. There are a few things to keep in mind as you do.

### It's fairly simple to see what the existing groups are

 Working with inherited fields and field groups can be difficult when you don't know what they are. You can make it easier by logging them in your terminal from the module's [initialization function](/reference/module-api/module-overview.md#initialization-function).

<AposCodeBlock>

  ```javascript
  export default {
    extend: '@apostrophecms/piece-type',
    init (self) {
      console.log(self.fieldsGroups);

      // Output:
      // {
      //   basics: { label: 'Basics', fields: [ 'title' ] },
      //   utility: { fields: [ 'slug', 'visibility' ] }
      // }
    }
  };
  ```
  <template v-slot:caption>
    modules/product/index.js
  </template>

</AposCodeBlock>
The `init` function runs once on start up and has access to the module as an argument. By the time it runs, the field groups have been compiled into an object named `fieldsGroups`. If you haven't added any fields yet you can log this to see what you are working with.

::: info
You would see an `archived` field in the log output with this addition. The interface does not show that as a normal field, but it is registered as one to support editing via the REST API.
:::

### Reusing an inherited group's name will ungroup its original fields

For example, `title` is in the default "Basics" group. If you add a `basics` group in your field configuration and do not include `title` in its `fields` array, it will no longer be in any group. Fields that are not part of any group will appear in an "Ungrouped" tab in the interface.

As in the example above, you could include `title` with the "Basics" group along with new fields.

<AposCodeBlock>

``` js
export default {
  // ...
  fields: {
    add: {
      // ...
    },
    group: {
      basics: {
        label: 'Basics',
        fields: [ 'title', 'price', 'description', 'image' ]
      }
    }
  }
};
```
<template v-slot:caption>
  modules/product/index.js
</template>

</AposCodeBlock>

### You don't need a `basics` group

There is nothing special about "Basics." It is a default group name, but if you place all of the fields from that group (or any inherited group) in a new one the group will no longer appear in the UI.

`utility` _is_ a special group. It places fields in the right column of the content editor interface. By default, it includes "meta" fields, such as the slug and visibility fields. You are allowed to add fields to that group and move existing fields.

![The utility field group](/images/fields-utility-highlight.jpg)

## Limiting who can see or edit a field

A top-level field of a piece type or page type can be limited to certain users with the `editPermission` and `viewPermission` properties. Each takes an object with an `action` and a `type`: the name of a permission and the name of the module it belongs to, as checked by `apos.permission.can()`. These can be built-in permissions such as `edit` and `publish`, or custom permissions defined with the [Advanced Permission extension](/tutorials/setting-up-the-advanced-permission-pro-extension.md).

<AposCodeBlock>

```javascript
export default {
  extend: '@apostrophecms/piece-type',
  fields: {
    add: {
      internalNotes: {
        type: 'string',
        textarea: true,
        label: 'Internal notes',
        // Only users who can publish products see this field
        viewPermission: {
          action: 'publish',
          type: 'product'
        },
        // Only admins may change it
        editPermission: {
          action: 'edit',
          type: '@apostrophecms/user'
        }
      }
    }
  }
};
```
<template v-slot:caption>
  modules/product/index.js
</template>

</AposCodeBlock>

`{ action: 'edit', type: '@apostrophecms/user' }` is a convenient way to limit a field to admins, since only admins may edit users by default.

### `editPermission`

Only users with this permission may change the field. Changes to it from anyone else are ignored, whether they come from the editor, the REST APIs or an import, and the rest of the document is still saved. A user without this permission sees the field in the editor as read-only if they have its `viewPermission`, and does not see it at all if the field has a `viewPermission` they lack or has no `viewPermission`.

### `viewPermission`

Users without this permission do not see the field in the editor, and do not receive it in REST API responses, including in related documents and in widgets rendered for the API. They also cannot filter, sort or count documents by it with query parameters, which would otherwise reveal its value indirectly. Fields with a `viewPermission` are not included in the search index.

If a field has a `viewPermission` but no `editPermission`, users who may view it may also edit it.

::: warning
These permissions apply to the editing interface and the REST APIs. They do not hide the field from templates: a page template that outputs the field displays it to every visitor who can see the page.
:::
