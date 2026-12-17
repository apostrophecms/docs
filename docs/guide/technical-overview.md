---
title: "ApostropheCMS technical overview"
description: "The core technologies behind ApostropheCMS (Node.js, Express, a choice of databases, Vue.js, Vite, built-in AI, Astro, and JSX or Nunjucks templates) and the layout of a typical project."
---
# Technical overview

## The core tech

In brief, the main technologies behind Apostrophe are:

- [Node.js](https://nodejs.org): **Popular server-side JavaScript runtime.** We originally chose Node.js to achieve a fully-JavaScript development experience for developers. It has continued to improve over time, delivering high performance and powerful features we can use.
- [Express](https://npmjs.org/package/express): **Un-opinionated Node.js web framework.** Express is the most widely used web framework for Node.js. Because it is simple, un-opinionated, and well-known, it was straightforward to extend it to suit Apostrophe's needs.
- **Database: [SQLite](https://www.sqlite.org), [PostgreSQL](https://www.postgresql.org) or [MongoDB](https://www.mongodb.com).** The `db-connect` layer provides a fluent JavaScript-based API across all three supported databases. SQLite is ideal for evaluating ApostropheCMS or running smaller sites with zero setup, while PostgreSQL is just as capable at scale and a great choice for a fully open-source stack. Choose MongoDB primarily if you need MongoDB-specific query features beyond what `db-connect` covers. See [Choosing a Database](/guide/choosing-a-database.md) for more detail.
- [Vue.js](https://vuejs.org): **The admin interface.** Editors use the same Vue-based interface whether the site is built with Astro or with JSX templates, and developers can [customize it with their own Vue components](/guide/custom-ui.md).
- [Vite](https://vite.dev): **Build tool for frontend assets and the admin interface.** The starter kits use the [`@apostrophecms/vite`](/guide/vite.md) module. Projects that don't install it use the [webpack build](/guide/webpack.md) instead.
- [AI engine](/reference/modules/ai.md): **Built into core.** One API works with Anthropic, OpenAI, Google Gemini, Amazon Bedrock or any OpenAI-compatible service, so the AI provider is a configuration choice, not a code change. AI is off until you configure a provider.
- [Astro](/guide/astro-essentials-overview.md): Astro renders your pages from content it fetches from Apostrophe, and you still get the in-context visual editing experience that content teams prefer. Inside Astro you can use React, Vue, Svelte or another UI framework, and you can [publish the site as a static build](/tutorials/astro/static-builds-with-apostrophecms-astro.md).
- [JSX](/guide/jsx-templates.md): **Recommended template language for page, widget, and component templates in standalone projects.** JSX is real JavaScript with inline markup, so it brings modern editor support, real control flow, and accurate error reporting — with no separate front-end project required. Existing projects can convert to it incrementally, template by template, since a JSX template can extend or include a [Nunjucks](/guide/nunjucks-templates.md) one. Nunjucks — a richly featured template language with a syntax nearly identical to Twig, Jinja, and other Django-inspired templating languages — remains fully supported for projects that use it.

## Directory structure

There are a few directories and top-level files that are especially important in Apostrophe projects. Here is a rough overview of the files and folders you will see in the official starter kits.

### Standalone projects

These come from the standalone [Essentials starter kit](/guide/apostrophe-standalone-essentials-overview.md):

| Folder/File | What is it? |
| ------ | ------ |
| `app.js` | The heart of the application. This is where you tell Apostrophe what modules are in your project and set a few top-level parameters. |
| `/modules` | All project-level [modules](/reference/glossary.md#module) and configuration for installed modules. |
| `/public` | Public, static files (not managed through the CMS). Apostrophe will generate specific directories inside, but you can also use it as needed.  |
| `/views` | Template files that do not belong to any one module. Apostrophe looks for site wrapper templates here, including `layout.jsx` (or `layout.html` in a Nunjucks project). |
| `AGENTS.md` | A brief for AI coding tools such as Claude Code, Codex and Cursor: the project's architecture, commands and conventions. `CLAUDE.md` loads the same brief for Claude Code. |
| `ARCHITECTURE.md` | A quick reference to the project's patterns and conventions, for developers and AI coding tools. |

::: tip
Core module configuration is all done in a subdirectory of `modules`: `modules/@apostrophecms`. This keeps core modules organized together and out of the way, following [the npm scoping pattern](https://docs.npmjs.com/about-scopes).
:::

### Astro projects

An [Astro project](/guide/astro-essentials-overview.md) is split into two folders, each its own project:

| Folder/File | What is it? |
| ------ | ------ |
| `/backend` | The ApostropheCMS project. It has the same layout as a standalone project (`app.js`, `/modules` and so on), and it owns every content type, widget definition and the editing interface. |
| `/frontend` | The Astro project. It renders pages and never defines or stores content. |
| `/frontend/src/pages/[...slug].astro` | One route that handles every URL on the site by fetching the page's content from the backend. |
| `/frontend/src/templates` | Astro components for each page type, listed in `index.js`. |
| `/frontend/src/widgets` | Astro components for each widget, listed in `index.js`. |
| `/frontend/src/components` | Shared Astro components. |
