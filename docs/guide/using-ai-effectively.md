---
title: "Using AI coding tools with ApostropheCMS"
---

# Using AI Coding Tools Effectively in ApostropheCMS Development

AI coding tools have a working knowledge of ApostropheCMS. The framework is well-documented, open source, and has a public GitHub history. This is enough that tools like Claude, ChatGPT, Copilot, Codex, or Cursor can often explain core concepts, describe how the module system works, or outline the difference between pieces and widgets without much help.

Where things get harder is project-specific context. An AI tool has no awareness of your module structure, your schema conventions, which widgets your project uses, or whether your project is using ESM or CommonJS. It also has less training depth on ApostropheCMS than it does on higher-traffic tools and frameworks, which means it can get the specifics subtly wrong, like the exact property name for a relationship field, the right namespace for a core module, or how your project renders templates.

These are not always obvious errors. They are the kind that produce code that looks right until you have spent an hour wondering why a custom option is not being set correctly, why a relationship only includes some of the fields you expected, or why a generated widget does not appear where it should.

This guide covers how to close that gap by giving AI tools the context they need to be useful for day-to-day ApostropheCMS development.

## Choose the right tool for the job

There are two broad categories of AI coding tools, and they behave very differently for code assistance.

**In-project agentic tools** (Claude Code, Codex, Cursor, etc.) run directly inside your project directory. They can read, write, and edit your actual files — creating new modules in the right location, modifying existing schemas without overwriting surrounding code, and running project commands to verify output. Because they work with your real codebase rather than a copied snippet, they stay in sync with changes you make and can handle multi-file tasks. This is the workflow we recommend for ApostropheCMS development.

The tradeoff is that in-project tools can act on more than you intended. They may modify files you did not expect, chain multiple actions together, or make reasonable-looking changes based on the wrong assumption. Plan mode and a human review step at the git boundary address most of this, and both are covered below.

**Chat interfaces** (Claude.ai, ChatGPT, etc.) start each conversation without awareness of your project. By default, every session starts cold. Most chat interfaces let you upload files or create persistent projects where you can attach your source tree, documentation, or selected project files, and if you work this way you should take advantage of those features. But that context will always be out of date unless you keep feeding it more, which is the problem in-project agentic tools were invented to solve.

**Recommendation:** Use an in-project agentic tool as your primary workflow for both planning and implementation. Claude Code’s plan mode (covered below) lets the tool read your full project and propose changes before touching any files, so the architecture and planning work that once called for a chat interface is now better served inside the project itself, where the tool can actually read the code it is reasoning about. Keep human review at the git boundary: inspect the diff, run the project’s checks, and commit the work yourself.

Unless something prevents you from sharing your full project with an agentic tool, it will nearly always give you better results. Reach for a chat interface when something does stop you: a client or employer policy that keeps AI tools out of the codebase, code you are not permitted to share, or early open-ended thinking you want to do away from the project entirely.

::: tip
For serious AI-accelerated development, a paid account is worth it. Free-tier models are typically limited to the chat interface and are more likely to produce shallow, incomplete, or incorrect answers for framework-specific work. A Pro account in the $20/month range gives you access to more capable models and the in-project tools covered in this guide.
:::

## Give AI tools persistent project context

The most effective way to improve AI output across your interactions — in chat or in-project tools — is to define your project context once rather than re-explaining it in every session. Most AI coding tools support some form of project-level instructions for exactly this purpose.

**Claude Code** commonly uses `CLAUDE.md` for project instructions. **Codex** uses `AGENTS.md`. **Cursor** supports persistent rules through Project Rules, Team Rules, User Rules, and `AGENTS.md`, with project rules typically stored in `.cursor/rules/`. Chat interfaces typically support persistent project instructions. Whatever tool you use, the idea is the same: describe your project once so each AI interaction can inherit that context automatically.

For an ApostropheCMS project, useful things to include are:

- Project baselines, such as the ApostropheCMS major version, module syntax style, package manager, and expected Node.js version
- Template language in use, such as Nunjucks, JSX, or both
- Key module naming conventions and folder structure
- Project-specific patterns, such as shared field groups, widget naming, reusable helpers, or migration conventions
- Common development, linting, and test commands
- Any routes, APIs, or integration points the AI tool should handle carefully
- A link to the ApostropheCMS documentation (https://apostrophecms.com/docs/)
- Links to relevant internal docs or architecture notes

If your project uses ApostropheCMS's [built-in AI assistant](/guide/ai-assistant.md) or [MCP server](/guide/mcp-server.md), say so in the instruction file too: where the site's guidance lives, and that custom AI tools write content through the harness. The `AGENTS.md` in the [public demo project](https://github.com/apostrophecms/public-demo-multisite/blob/main/AGENTS.md) has a section you can copy.

A developer working with the agent, for example, can then ask "create a new piece type for events" without specifying all of the above because the project instruction file has already told the tool how the project is organized.

You do not have to write all of this before you start. An agentic tool picks up much of it from the project itself, so a practical approach is to begin working right away and add to your instruction file only where the tool guessed wrong. That saves your effort up front and avoids spending tokens restating context the tool could have inferred.

This is especially important in ApostropheCMS because two projects can organize the same feature differently. One project might define shared schema fields in helper files, another might keep all fields in the module, and another might use JSX templates instead of Nunjucks. More capable models will often inspect nearby modules automatically before generating code, but making it explicit in your project instructions ensures consistent behavior across tools and model tiers.

For new projects, start with the ApostropheCMS CLI whenever possible (`npm create apostrophe@latest`), unless you are forking or building from a preexisting project of your own. The CLI can create both traditional ApostropheCMS projects and Astro-based projects from official starter kits, giving you a structure that matches the documentation and examples. For Astro projects, this is especially helpful because the generated project already includes the expected frontend/backend split, Astro integration setup, template and widget mappings, and visual editing patterns. That helps both developers and AI tools find the right files, follow expected conventions, and avoid inventing project structure.

::: tip
The ApostropheCMS docs themselves are a useful starting point for what to include. Linking to the [ApostropheCMS docs homepage](https://apostrophecms.com/docs/) as well as any relevant guide pages in your context file gives AI tools a reliable reference for Apostrophe-specific patterns.
:::

## Add ApostropheCMS skills for AI guidance and branding

The [AI assistant](/guide/ai-assistant.md) and the [MCP server](/guide/mcp-server.md) work only as well as what your project tells them. A skill is a file of instructions that an AI coding tool reads when a task calls for it. We provide two skills that teach your tool to do this setup well:

- **`apostrophe-ai-guidance`** writes or reviews your project's AI guidance: the `guidance` option of `@apostrophecms/harness`, and `aiWhen` and `aiHow` on your types and fields. It writes only what the model can't learn from your schema, such as the order of the areas in a template and the labels editors use for stored values, so the guidance stays short.
- **`apostrophe-branding`** applies a brand and design system. It checks that Global Styles carry your design tokens and that widgets, CSS and templates follow them. It then brands the site from a tokens file, a style guide or a brand document, and shows you every change before it writes.

Each skill recommends the other, and both work from your code. With the site's MCP server connected, they also check their work as the model sees it. Both skills handle standard, Astro and multisite projects.

Download each skill into its own folder under `.agents/skills/` in your project:

| Skill | Download | Save as |
| --- | --- | --- |
| AI guidance | [SKILL.md](/docs/skills/apostrophe-ai-guidance/SKILL.md){download="SKILL.md"} | `.agents/skills/apostrophe-ai-guidance/SKILL.md` |
| Branding | [SKILL.md](/docs/skills/apostrophe-branding/SKILL.md){download="SKILL.md"} | `.agents/skills/apostrophe-branding/SKILL.md` |

Or from the project root:

```sh
mkdir -p .agents/skills/apostrophe-ai-guidance .agents/skills/apostrophe-branding
curl -o .agents/skills/apostrophe-ai-guidance/SKILL.md https://apostrophecms.com/docs/skills/apostrophe-ai-guidance/SKILL.md
curl -o .agents/skills/apostrophe-branding/SKILL.md https://apostrophecms.com/docs/skills/apostrophe-branding/SKILL.md
```

Then point to them from your project instruction file, so every tool finds them whatever folders it reads skills from:

<AposCodeBlock>

```markdown
## Skills

- Before writing or reviewing AI guidance (`guidance`, `aiWhen`, `aiHow`), read `.agents/skills/apostrophe-ai-guidance/SKILL.md`.
- Before branding the site, or changing Global Styles or widget styles, read `.agents/skills/apostrophe-branding/SKILL.md`.
```
  <template v-slot:caption>
    AGENTS.md
  </template>
</AposCodeBlock>

Then ask your tool for the task, for example "Write the AI guidance for this project" or "Check whether the site follows our style guide." For branding, have the tokens file or style guide ready if you have one.

## Working effectively with in-project tools

In-project tools like Claude Code, Codex, and Cursor are most useful when you treat them as tools that can work across a project, not just code generators. Instead of asking for an isolated function or snippet, you can ask them to inspect the existing project, identify the files involved, follow nearby conventions, make coordinated changes, and run checks against the result.

### Use plan mode before making changes

For anything beyond a small edit, start in plan mode. Claude Code will read the relevant files and propose exactly what it intends to change — without touching anything on disk — so you can review and adjust the plan before any edits happen.

```bash
claude --permission-mode plan
```

You can also press `Shift+Tab` mid-session to toggle into plan mode at any point. Once you approve the plan, the tool proceeds with the edits. This is especially valuable for tasks that span multiple files, like adding a new piece type with a matching template and widget registration, where an unchecked assumption early in the process can cause problems throughout.

See [Plan mode](https://code.claude.com/docs/en/common-workflows#plan-before-editing) in the Claude Code docs for details on approving and editing the plan.

### Let the AI read before it writes

Before asking for a new module, ask the AI to read an existing one first. This grounds its output in your actual project conventions rather than its training data defaults.

> Read modules/article/index.js, then create a new piece type for case studies at
> modules/case-study/index.js. It should follow the same patterns and include fields
> for title, client (string), summary (string, required), and a body area.

The AI tool can then replicate your field groupings, your ESM or CommonJS style, and any project-specific conventions it finds in the file.

### Ask it to modify existing files, not just create new ones

One of the main advantages of in-project tools over chat is that they can edit a specific section of an existing file without you having to copy and paste anything. Example prompt:

> Add a `_featuredImage` relationship field to the article module's schema, using the project's existing image field pattern. Put it in the basics group, update the group definition if needed, and make sure the article template renders the image using the same helper or component pattern used elsewhere in the project.

The tool can inspect the project, locate the likely module and template files, and propose a targeted change — including updating the field group if needed.

### Verify generated code in context

Ask the AI to check its work against related files. If it generates a new widget, ask it to also verify that the widget is registered in `app.js` and that the template file is in the right location, such as `modules/[widget-name]/views/widget.html` for a widget with Nunjucks templates.

> After creating the widget, check that it's registered in the modules configuration
> in app.js and that a basic widget.html template exists at the correct path.

You can also ask the tool to run the same verification commands you would run yourself, such as linting, tests, or a local build.

Example prompt:

> After making the change, run the project's lint and test commands. If either fails, explain the failure and propose the smallest fix.

### Check the inheritance chain when something does not work

If generated code does not behave as expected, ask the AI to reason about what the parent module provides. Unexpected behavior is often a conflict between a custom field name, a project convention, and something inherited from a base module.

> What fields and options does @apostrophecms/piece-type provide automatically?
> Is there anything in my article module's schema that could conflict with those?

This can help identify issues that look like syntax errors but are actually module-system or schema-design problems.

### Watch for common ApostropheCMS failure modes

AI-generated code can look plausible while still being wrong for ApostropheCMS or for your specific project. When reviewing output, watch for issues like:

- using older ApostropheCMS v2.x patterns
- confusing piece types, page types, and widgets
- forgetting to register a new module in the app.js
- placing widget templates in the wrong location
- inventing schema field options that are not part of the ApostropheCMS schema API
- projecting a relationship field without including the related fields needed for rendering
- generating Nunjucks examples for a JSX project, or JSX examples for a Nunjucks project
- treating ApostropheCMS like a generic Express app instead of using its module system

These are good reasons to keep the ApostropheCMS docs, project-specific conventions, and nearby working examples in the tool's context. With an in-project agentic tool, the project itself is always present and the actual files and conventions provide ongoing context that a chat session has to reconstruct each time.

### Ask the AI to verify framework details against the docs

Your project instruction file should point AI tools to the ApostropheCMS docs as the source of truth for framework-specific patterns. However, that does not guarantee the tool will check the docs before every change. Agents often pattern-match against nearby files instead, which only show the patterns already in use in your project, not the full set of options the framework supports. They may also fall back on their own training data, which can be out of date for recently added options, modules, or changed defaults.

For changes that depend on a specific ApostropheCMS API, option, module name, integration behavior, or anything released or changed recently, ask the tool to check the docs first and tell you which page it used before making the change.

Example prompt:

> Check the ApostropheCMS docs for the available toolbar options for the `@apostrophecms/rich-text` widget. Before making the change, provide a link to the docs page you used. Then update the body area in `modules/article/index.js` to use a standard toolbar set that matches the current docs.

### Debug visually with Playwright

Claude Code and similar tools can go beyond reading and editing files — they can also install packages and interact with a running site. One effective pattern for debugging is to have the tool install the [Playwright](https://playwright.dev/) browser automation library and use it to inspect the site directly: navigating pages, logging in as a user, triggering actions, and observing the results. This is particularly useful for issues that only appear in the browser or require authenticated state to reproduce, where reading the code alone won't reveal the problem.

## Use the Astro integration docs for headless frontend work

When an ApostropheCMS project uses Astro as the frontend, the best reference for AI tools is usually the `@apostrophecms/apostrophe-astro` integration documentation, not the REST API spec.

The integration is designed so ApostropheCMS manages content, URLs, editing, media, permissions, and page data, while Astro handles frontend rendering. In a typical Astro integration project, you do not manually fetch each content type from the REST API for normal page rendering. Instead, the catch-all Astro route uses `aposPageFetch(Astro.request)` to retrieve the current page data, then `AposLayout`, `AposTemplate`, and `AposArea` render the mapped Astro components.

That distinction matters when prompting AI tools. In practice an agentic tool working inside an existing project usually follows the patterns it finds there, but a tool that treats the project as a generic headless frontend may generate unnecessary API calls, duplicate routing logic, or bypass the visual editing integration. For most page, template, widget, and layout work, ask it to follow the Astro integration patterns instead.

For Astro integration projects, launch your agentic tool from the monorepo root rather than from inside either subdirectory. With both the ApostropheCMS backend and Astro frontend visible from the start, the tool picks up a significant amount of project context before you give it any specific guidance.

Example prompt:

> Read the @apostrophecms/apostrophe-astro setup in the frontend project. Then update
> the article show template using the existing AposTemplate, AposArea, and widget
> mapping patterns. Do not add direct REST API calls unless the existing project
> already uses them for this feature.

Useful integration-specific files to point the AI toward include:

- the Astro `astro.config.mjs` file where the Apostrophe integration is configured
- the catch-all `src/pages/[...slug].astro` route that calls `aposPageFetch`
- the `templatesMapping` file, often `src/templates/index.js`
- the `widgetsMapping` file, often `src/widgets/index.js`
- Astro page components in `src/templates`
- Astro widget components in `src/widgets`
- any `onBeforeWidgetRender` hook used for edit-mode widget rendering
- the `src/pages/api/apos-external-front/render-area.astro` bridge, if the project supports rendered area previews

The OpenAPI spec is still useful for custom API work, integrations, SDK generation, or frontend features that intentionally call REST endpoints. It just should not be the default reference for normal Astro-rendered page and widget work.

## Be explicit about headless Astro project boundaries

Many ApostropheCMS projects use ApostropheCMS with Astro handling the frontend. In these projects, ApostropheCMS still provides the Admin UI, content model, permissions, media library, page tree, URL-aware page data, and visual editing experience, while Astro handles frontend rendering through mapped templates and widgets.

These projects are best organized as a monorepo with separate backend and frontend apps. That split is important context for AI tools. Without it, the tool may try to solve a frontend problem in the ApostropheCMS backend, add routing to the wrong app, generate Nunjucks templates for a project that renders pages in Astro, or add direct API requests where the integration already provides the page data.

For headless Astro projects, include details like these in your project instructions:

- which directory contains the ApostropheCMS backend
- which directory contains the Astro frontend
- which commands start the backend, the frontend, or both together
- any project convention that departs from the standard integration patterns

Example project instruction:

> This project uses ApostropheCMS with Astro as the frontend.
> The backend app is in `backend`. The Astro frontend is in `frontend`.
> ApostropheCMS provides the Admin UI, content schema, page tree, media library,
> URL-aware page data, and visual editing. Astro owns frontend rendering through
> templates, widgets, layouts, and components. Follow the existing
> @apostrophecms/apostrophe-astro patterns, including aposPageFetch,
> AposTemplate, AposArea, templatesMapping, and widgetsMapping. Do not add
> Nunjucks templates or direct REST API calls unless the task specifically asks
> for them.

This helps the AI tool make changes on the correct side of the project. A schema change belongs in the ApostropheCMS backend. A page layout change likely belongs in Astro. A visual editing issue may require checking both sides: the ApostropheCMS module configuration and the Astro integration code.

When asking for implementation work, name the boundary directly:

Example prompt:

> Update the article card display in the Astro frontend. Do not change the
> ApostropheCMS article schema unless the card requires content that editors
> cannot currently manage. Explain any backend schema changes before making them.

For monorepo projects, you can also ask the tool to inspect both apps before writing code:

Example prompt:

> Read the article piece type in the backend folder and the article listing route in
> frontend folder. Then update the Astro article cards to display the existing
> featured image field using the project's current ApostropheCMS-Astro pattern.

## Review AI output like code from a new contributor

Treat AI-generated changes the same way you would treat code from a new contributor who is familiar with JavaScript but not necessarily familiar with your project.

Before accepting a change, check that:

- the diff is limited to the files you expected
- generated code follows the existing module, schema, and template conventions
- fields, options, and module names match the ApostropheCMS docs
- any new module is registered correctly
- related templates, helpers, or frontend components were updated only where needed
- linting, tests, or build checks pass when available

A common pattern is to decline permission when Claude Code or similar tools ask to run git commands on their own. Keeping that step for yourself creates a natural review point: running `git diff` before committing gives you a clear view of everything that changed across the project, which is often the fastest way to catch an unexpected modification before it lands in version control.

AI tools are most useful when they help you move faster through work you still understand. If you cannot explain the change, ask the tool to walk through it before you accept it.
