---
name: help
description: List all LandingRabbit skills and MCP tools with connection status
---

# LandingRabbit Help

## Step 1 — Check MCP connection

Check if LandingRabbit MCP tools are available (tool names starting with `mcp__plugin_landingrabbit_landingrabbit__`). Do not mention tool name prefixes or internal details to the user.

**If tools are available:** Tell the user the MCP server is connected and ready.

**If tools are NOT available:** Tell the user the MCP server is not connected. Ask them to run `/mcp` and authorize `landingrabbit`.

## Step 2 — Show tables

Output the skills table exactly as shown below:

```
┌───────────────────────────────────────┬────────────────────────────────────────────┐
│ Command                               │ Description                                │
├───────────────────────────────────────┼────────────────────────────────────────────┤
│ /landingrabbit:landingrabbit          │ Get started — create, edit, manage pages   │
│ /landingrabbit:page-format            │ Format copy into LandingRabbit-ready md    │
│ /landingrabbit:help                   │ This reference screen                      │
└───────────────────────────────────────┴────────────────────────────────────────────┘
```

If MCP tools are available, also output this table:

```
┌───────────────────────────────────────┬────────────────────────────────────────────┐
│ Tool                                  │ Description                                │
├───────────────────────────────────────┼────────────────────────────────────────────┤
│ create_page                           │ Create a new page from ideas or materials  │
│ create_page_from_content              │ Convert existing copy to a page            │
│ get_page_format_guide                 │ Read the markdown format for page imports  │
│ migrate_blog_content                  │ Import blog posts into LandingRabbit       │
│ replace_links                         │ Bulk replace URLs across pages             │
│ list_workspace_pages                  │ List all published and drafts              │
│ search_page_content                   │ Find what your pages say about a topic     │
│ export_pages_csv                      │ Export all pages to a CSV file             │
│ send_meeting_transcripts              │ Find content gaps from meeting transcripts │
│ meeting_gaps                          │ List open cards on the Meetings page       │
│ answer_meeting_gap                    │ Answer a Meetings card question            │
│ start_meeting_gap_action              │ Record the page that answers a card        │
│ dismiss_meeting_gap                   │ Dismiss a Meetings card for good           │
│ list_visitor_question_gaps            │ List what visitors ask that pages miss     │
│ answer_visitor_question_gap           │ Answer an Ask AI visitor question card     │
│ link_page_to_visitor_question_gap     │ Record which page answers a visitor card   │
│ dismiss_visitor_question_gap          │ Dismiss a visitor question card for good   │
│ content_gaps                          │ Find winnable search topics and page ideas │
│ site_analytics                        │ Read site traffic and visitor numbers      │
│ page_insights                         │ See what to fix on pages, based on traffic │
│ update_page_metadata                  │ Rename pages, batch update SEO metadata    │
│ manage_tags                           │ List, create, or delete workspace tags     │
│ manage_categories                     │ List, create, or delete categories         │
│ manage_collections                    │ List or create collections, such as a blog │
│ manage_redirects                      │ List, create, or delete site redirects     │
│ edit_navigation_footer                │ Edit the site navigation and footer        │
│ manage_forms                          │ List, create, or edit workspace forms      │
│ manage_llms_txt                       │ Edit the site's llms.txt for AI tools      │
│ manage_brand_knowledge                │ Edit brand tone, value proposition, notes  │
│ get_page_content                      │ Read a page's sections before editing      │
│ edit_page_content                     │ Edit sections and page content             │
│ edit_page_styles                      │ Edit visual styles and layouts             │
│ design_section                        │ Preview design options for a section       │
│ manage_templates                      │ Plan designs, manage templates and styles  │
│ custom_design                         │ Design a custom section layout             │
│ set_page_publish_state                │ Publish, unpublish, or move a page         │
│ edit_page_images                      │ Upload, search, and place images           │
│ upload_documents                      │ Add documents that pages can link to       │
│ search_icons                          │ Find icons for section content             │
│ orchestrator_chat                     │ Choose the right tool for page edits       │
│ start_new_workspace_setup             │ Start or resume a new website in chat      │
│ design_new_website                    │ Plan the design of a new website           │
│ inspect_brand_website                 │ Check the look of up to three websites     │
│ create_new_workspace                  │ Create a workspace from an approved design │
│ update_new_workspace_business_profile │ Correct the new site's business details    │
│ record_homepage_design                │ Save the agreed logo and design direction  │
│ get_page_structure_guide              │ Read tested homepage structures            │
│ record_homepage_plan                  │ Save the agreed homepage section plan      │
│ get_section_writing_guide             │ Read how to write one section's copy       │
│ record_workspace_design_review        │ Record a design check of a layout or part  │
└───────────────────────────────────────┴────────────────────────────────────────────┘
```

Only workspace owners get answers from `site_analytics` and `page_insights`.

On a connection authorized with **Create website**, only `start_new_workspace_setup`, `design_new_website`, and `create_new_workspace` run until Claude creates the workspace.

If only `list_brands` and `edit_brand_design` are available, the account authorized **My brands** instead of a workspace. Skip the tool table and tell the user this connection can list their brands and edit a brand's design.

If MCP tools are NOT available, show instead:

```
MCP Tools — not connected. Run /mcp and authorize landingrabbit.
```

Output the tables verbatim inside fenced code blocks. Do not reformat, reorder, or regenerate them.
