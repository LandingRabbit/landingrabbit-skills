---
name: landingrabbit
description: Use when a user wants to create, edit, or manage landing pages with LandingRabbit. This is the main entry point for LandingRabbit interactions.
---

# LandingRabbit

## Step 1 — Check MCP connection

Check if LandingRabbit MCP tools are available (tool names starting with `mcp__plugin_landingrabbit_landingrabbit__`). Do not mention tool name prefixes or internal details to the user.

**If tools are available:** Briefly confirm the connection is ready. Move on.

**If tools are NOT available:** Tell the user the MCP server is not connected. Ask them to run `/mcp` and authorize `landingrabbit`. Mention they can still use `/landingrabbit:page-format` to format copy without the MCP connection. Do NOT show the options list below — stop here.

## Step 2 — Ask what the user wants to do

Only show this if the MCP connection is available. If only `list_brands` and `edit_brand_design` are available, the account authorized **My brands** instead of a workspace: offer to list their brands and edit a brand's design instead of the options below. If the MCP server says that the connection has no workspace yet, offer to set up a new website in the chat instead of the options below. Start with `start_new_workspace_setup` and follow its next task.

Present the options as a short list:

1. **Create a new page** — describe your page idea, share notes or a meeting transcript, or paste existing copy
2. **Edit an existing page** — change content, images, images inside text lines, galleries, phone images, section backgrounds, icons, styles, the look of one card, templates, custom section layouts, site navigation and footer, forms, the site's llms.txt for AI tools, the brand's tone of voice, value proposition, and saved materials, SEO metadata, structured data, language versions, social image, card text in collection lists, tags, categories, collections, redirects, page name, page address, links to uploaded documents, publish status, preview design options for a section, or recreate a section from a reference design
3. **Review your site content** — search what your pages say about a topic, export all pages to a CSV file, send a meeting transcript and work through the Meetings cards it produces, work through the Ask AI questions from website visitors that your pages do not answer, check site traffic and what to fix on each page (workspace owners only), or explore search keyword opportunities and page ideas
4. **Format copy for import** — use `/landingrabbit:page-format` to structure copy into LandingRabbit-ready markdown
5. **See all available tools** — run `/landingrabbit:help`

Wait for the user to choose before proceeding. Do not start any workflow automatically.

If a tool answers that the connection covers several workspaces, ask the user which workspace to use. Then use that workspace for every call in this work.
