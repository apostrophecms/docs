---
description: "Why teams choose ApostropheCMS: open source code you own, one language from end to end, less code to write, Astro or JSX on the frontend, a choice of databases, AI built in, and many sites from one platform."
---
# Why ApostropheCMS?

## **Overview**

We developed Apostrophe because we found ourselves repeating the same tasks, making the same changes, and expressing the same complaints whenever we started a project with another framework or CMS.

So what are the advantages of Apostrophe, and how do they make CMS development more efficient and effective? We'll answer those questions here.

## **One programming language: no context switching**

Apostrophe is written entirely in JavaScript. Server-side, Apostrophe is powered by the Node.js runtime environment. Unless you choose to use Apostrophe as a headless CMS, the editor and administration experience is delivered by the popular Vue.js framework. No switching between languages means less mental work for the developer.

### **JavaScript is ubiquitous**

The developer communities for JavaScript and Node.js are huge, which means there is a large amount of expertise and resources available to speed development. Current versions of Node.js and ApostropheCMS provide access to modern JavaScript features like ECMAScript Modules (ESM), enabling cleaner and more maintainable code. Good examples include [async/await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function), the [spread syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax), and the [const](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const) and [let](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let) keywords. For more, watch [ES6 and Beyond: writing better code with Modern JavaScript.](https://www.youtube.com/watch?v=Y1egnF8db34)

### **Vue.js: JavaScript in the UI**

Vue.js is a popular, performant, and versatile framework for building reactive web user interfaces. It builds components on top of standard HTML, CSS, and JavaScript, allowing developers to create dynamic and interactive interface components with ease.

It boasts a large and active community of developers, contributing to a rich ecosystem of libraries and tools. This community-driven approach ensures that there are plenty of resources available, from tutorials to plugins, to support both new and experienced developers. Vue's flexibility and community support make it an excellent choice within Apostrophe's architecture.

Apostrophe's built-in asset build, which uses [Vite](/guide/vite.md) in the starter kits, allows developers to utilize the latest JavaScript features and CSS preprocessors, aligning with Apostrophe's emphasis on modern, efficient development. By using Vue, Apostrophe offers a unified, JavaScript-centric development environment, furthering the goal of "no context switching" and enabling developers to focus on what matters most: building great web experiences.

### **JavaScript in the database layer**

Apostrophe takes this goal of "no context switching" all the way to the database layer. The ApostropheCMS database query and update APIs provide a query language directly based on JavaScript objects, inherently protecting against code injection attacks by ensuring values cannot be passed without appropriate escaping. This also means the developer doesn't have to switch mental gears between two languages when making a database query.

Apostrophe's own built-in query builder uses chainable methods, similar to ORMs (Object-Relational Mappers) you may have used, to build queries while automatically taking care of fundamentals like choosing the right type of document and enforcing permissions. And if you choose to use MongoDB as your database, the door is open to including [MongoDB queries](https://docs.mongodb.com/manual/tutorial/query-documents/) to filter data as you see fit. For those who prefer SQLite or PostgreSQL, a [compatible API layer is provided](./using-sqlite-and-postgres.md) covering all of the functionality needed for the CMS. Write code once, run on any of the three supported databases.

## **Your choice of frontend**

Apostrophe gives you two ways to build the frontend. The official [Astro integration](https://apostrophecms.com/solutions/astro-cms) allows Astro to render your pages from content it fetches from Apostrophe, and your content team still edits directly on the page. Inside Astro you can use React, Vue, Svelte or another UI framework. For standalone projects, where Apostrophe renders pages itself, [JSX templates](/guide/jsx-templates.md) are recommended, with no React and no separate frontend project needed. Apostrophe's [REST API](/guide/headless-cms.md) can also serve the same content to mobile apps and any other frontend.

## **Open source: you own your code and content**

ApostropheCMS is open source under the MIT license. You run it on your own servers or with the [host of your choice](/guide/hosting.md), your content lives in a database you control, and your content types are defined in code in your own repository.

## **Performance**

Because ApostropheCMS is written in JavaScript on both the front and the back end, it can leverage Node.js, which is powered by the same open-source "v8" runtime that powers Chrome. Due to browser competition, the performance of v8 is far superior to that of PHP.

The way ApostropheCMS stores content helps too. A page is saved as a single document, with its areas and widgets nested inside it, so loading the page doesn't mean piecing it together from many database tables. MongoDB was designed for this kind of structured document, and ApostropheCMS stores content the same way in PostgreSQL and SQLite, using their built-in JSON support. See [Choosing a database](/guide/choosing-a-database.md) for help picking one.

ApostropheCMS also holds up under load. When many visitors request the same content at the same time, Apostrophe [computes it only once](/guide/caching.md) and sends the result to all of them. With Astro, you can also [publish your site as a static build](/tutorials/astro/static-builds-with-apostrophecms-astro.md).

## **DRY (Don't Repeat Yourself)**

In some frameworks, CMS work requires a lot of boilerplate code and repetition. ApostropheCMS is designed to avoid repetition.

### **Pieces: reusable content for your site**

When you want to create a new content type, you can use Apostrophe's object-oriented features to extend our `@apostrophecms/piece-type` module to create a new "piece type" module with all the functionality of the base module but still independently customizable. This is perfect for content types like blog posts or products. Creation of a new module immediately gives you a user interface for managing content, a database layer to store and access said content, and the option of also extending our `@apostrophecms/piece-page-type` module to present the content to your site's audience. All of these features automatically draw on the same schema, avoiding code repetition.

### **Widgets: editable content on the page**

Similarly, Apostrophe offers a widget-type "base class module" that can be extended to create smaller units of editable content with custom functionality without copy-and-paste, hard-to-maintain code generators or boilerplate. Apostrophe's **areas** allow the user to create and manage a series of widgets through a friendly interface. As a developer, all you have to do is define the fields your widget needs, a template or Astro component to render it, and optionally a JavaScript "player" to add interactive features. Apostrophe manages all of this functionality for you and gives you clear guidance on where to put the code.

## **Flexible schemas**

Apostrophe's [schemas](/guide/content-schema.md) provide a way to define the fields that make up your content types in a single place. Schema field types include the usual choices, like strings, integers, floats, and booleans, but also array fields which can have their own schemas, and relationships that connect documents. Schemas work the same way on all three supported databases.

## **Smart media handling**

We understand that content creators often struggle to manage media on CMS sites. This can lead to real problems when images of the wrong size or type are inserted into the design.

This is why Apostrophe has built-in features to scale images to a set of suitable sizes, crop images, enforce aspect ratios, and pick "focal points" for better responsive results. Apostrophe also includes a helper function to generate srcset attributes for the best responsive outcome. See [Working with images and media files](/guide/media.md).

## **Scalability**

Not all CMSes are designed to scale up smoothly for the largest audiences. While Apostrophe starts out configured for simple development and production environments, Apostrophe's [uploadfs](https://github.com/apostrophecms/uploadfs?tab=readme-ov-file#readme) module already includes support for storing media with Amazon Web Services, Azure, or Google Cloud Storage. With the addition of a [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/) or PostgreSQL managed database, Apostrophe becomes "stateless," allowing you to load-balance as many instances as you need for a high-traffic site.

## **Better for your content creators**

All the features in the world won't help if content creation is an unpleasant process. Apostrophe's user interface provides an intuitive way to edit content right on the page. Throughout Apostrophe, care has been taken to keep the interface clear and friendly for the editor. Editors can build layouts with the [layout widget](/guide/core-widgets.md#layout-widget), adjust [styles](/guide/widget-styles.md) within limits the developer sets, [preview pages](/guide/breakpoint-preview.md) at phone and tablet sizes, and use [version history](/guide/document-versions.md) to see and restore earlier versions.

## **Built for working with AI**

Apostrophe's [AI engine](/reference/modules/ai.md) is built into core. It gives features one API that works with Anthropic, OpenAI, Google Gemini, Amazon Bedrock or any OpenAI-compatible service, so which AI service answers is a configuration choice, not a code change. AI stays off until you configure it. Apostrophe's starter kits also include `AGENTS.md`, `CLAUDE.md` and `ARCHITECTURE.md` files that help AI coding tools understand your project. See [Using AI coding tools](/guide/using-ai-effectively.md).

## **Many sites from one platform**

[Apostrophe Assembly](https://apostrophecms.com/product/assembly) adds multisite and multitenant management, so SaaS companies and agencies can build and manage hundreds of websites from one platform with shared components.

## **Extensibility**

ApostropheCMS is designed to be extended. Any Apostrophe module or group of modules can be publicly or privately published for reuse as an npm module, like [`@apostrophecms/form`](https://www.npmjs.com/package/@apostrophecms/form) or [`@apostrophecms/blog`](https://www.npmjs.com/package/@apostrophecms/blog).

In addition, Apostrophe's `improve` feature allows us to ship "improvements" to core functions without code duplication and maintenance problems. This takes object-oriented programming and inheritance a step further than most frameworks. The [`@apostrophecms/piece-type-exporter`](https://github.com/apostrophecms/piece-type-exporter) npm module is a good example, adding the ability to export CSV and Excel files from any "piece-type" (content type).

## **A rich library of optional modules**

Taking advantage of its extensibility, Apostrophe maintains an official library of optional npm modules. You can [learn more about our official npm modules here](https://apostrophecms.com/extensions).

## **Approvals, localization, and internationalization**

Apostrophe provides an [approval flow](/guide/permissions-and-workflow.md) for content, as well as [localization and internationalization](/guide/localization/overview.md) capabilities (l10n and i18n) right out of the box. Any document can be translated into multiple languages, with no performance impact on the rest of the site.