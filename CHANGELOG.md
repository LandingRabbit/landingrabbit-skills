# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.17.0] - 2026-12-25

### Added

- Help command MCP tool table now includes `manage_brand_knowledge`
- README now documents the brand's tone of voice, value proposition, and saved materials, and the names and suggested addresses of new pages

### Changed

- Help command now says that `update_page_metadata` can rename pages
- Main `landingrabbit` skill now mentions the brand's tone of voice, value proposition, and saved materials, and page names, in its edit option
- README MCP server summary now names what LandingRabbit knows about your brand

## [2.16.0] - 2026-12-23

### Added

- Help command MCP tool table now includes `manage_llms_txt`
- Page format skill now documents `[smallprint-row]` rows of small print items with icons
- README now documents the site's llms.txt, small print rows, exact style values, website-wide looks, Google Fonts, and navigation and footer looks

### Changed

- Main `landingrabbit` skill now mentions the site's llms.txt in its edit option
- README now explains that page structured data can replace default fields, and that Claude asks before a style change only when you want one section changed
- README MCP server summary now names the site's llms.txt

## [2.15.0] - 2026-12-17

### Added

- Help command MCP tool table now includes `manage_forms`, the Ask AI visitor question tools (`list_visitor_question_gaps`, `answer_visitor_question_gap`, `link_page_to_visitor_question_gap`, `dismiss_visitor_question_gap`), and the new website setup tools (`start_new_workspace_setup`, `design_new_website`, `create_new_workspace`, `update_new_workspace_business_profile`, `inspect_brand_website`, `record_homepage_design`, `get_page_structure_guide`, `record_homepage_plan`, `get_section_writing_guide`, `record_workspace_design_review`)
- Help command now notes that a **Create website** connection runs only the three setup tools until the workspace exists
- Main `landingrabbit` skill now offers new website setup in the chat when the connection has no workspace
- README now documents new website setup in the chat, forms, and Ask AI visitor question cards

### Changed

- Help command tables now have a wider first column, so the longest tool names fit
- Main `landingrabbit` skill now mentions forms and Ask AI visitor questions in its workflows
- README MCP server summary now names forms

## [2.14.0] - 2026-12-14

### Added

- Help command MCP tool table now includes `edit_navigation_footer`
- Page format skill now documents the `[lead]` paragraph item in custom sections
- README now documents navigation and footer editing, images inside text lines, the look of one card and the question before a shared Style changes, lead paragraphs in custom sections, and your own structured data fields on the generated markup

### Changed

- Main `landingrabbit` skill now mentions images inside text lines, the look of one card, and the site navigation and footer in its workflows
- README MCP server summary now names the site navigation and footer
- README now lists the blog post and news article types for collection pages

## [2.13.0] - 2026-12-10

### Added

- Help command MCP tool table now includes `site_analytics` and `page_insights`, with a note that only workspace owners get answers from them
- README now documents site analytics and page insights, links between language workspaces, structured data, the search engine choice before a first publish, and blog imports hidden from search engines

### Changed

- Main `landingrabbit` skill now mentions site traffic, page insights, structured data, and language versions in its workflows
- README MCP server summary now mentions site analytics

## [2.12.0] - 2026-12-04

### Added

- Help command MCP tool table now includes `manage_collections`
- Page format skill now documents `[faq]`, `[boxes]`, `[testimonials]`, and `[steps]` lists in custom sections
- README now documents creating collections, page card text in collection lists and Feed sections, lists in custom sections and blog imports, the article or landing page choice and the 70,000-character limit for finished copy, and two-section design plans

### Changed

- Main `landingrabbit` skill now mentions page card text in collection lists
- README MCP server summary now names collections

## [2.11.1] - 2026-11-30

### Added

- README now documents blog imports from other platforms: posts import item by item in source order, including eyebrows, bylines, button rows, logos, and highlighted boxes, and image alt text becomes the image description in the media library
- README now explains that pages without their own social image use the site's default social image

## [2.11.0] - 2026-11-29

### Added

- Help command MCP tool table now includes `search_page_content`, `manage_redirects`, and `upload_documents`
- Main `landingrabbit` skill now tells Claude to ask which workspace to use when a connection covers several workspaces
- Page format skill now documents `mediaGrid` sections with `media-grid`, `media-mosaic`, `media-carousel`, and `media-expand` layouts
- Page format skill now documents nested `[boxes]` cards in every collection layout, phone images, and whole-phrase icon matching
- README now documents media grid sections, page content search, redirects, phone images, section background images and videos, social images, homepage publishing, and media imports from links or chat files
- README now documents document uploads for page links, page address changes that leave a redirect, collections replaced by a redirect, and connections that cover several workspaces

### Changed

- Main `landingrabbit` skill now mentions page content search, phone images, section backgrounds, social images, redirects, page addresses, and uploaded documents in its workflows
- Help command MCP tool table now describes `set_page_publish_state` as publish, unpublish, or move a page

## [2.10.0] - 2026-10-22

### Added

- Help command MCP tool table now includes `design_section`
- README now documents previewing design options for a section, image and video galleries with auto-loop, and editing a specific page version via MCP

### Changed

- Main `landingrabbit` skill now mentions galleries and previewing design options in page-editing workflows

## [2.9.0] - 2026-10-12

### Added

- Help command MCP tool table now includes `get_page_content`, `meeting_gaps`, `answer_meeting_gap`, `start_meeting_gap_action`, and `dismiss_meeting_gap`
- Help command and main `landingrabbit` skill now explain agency brand connections, which offer only `list_brands` and `edit_brand_design`
- README now documents working through Meetings cards, reading a page's sections before editing, and agency brand design editing via MCP

### Changed

- Main `landingrabbit` skill now mentions Meetings cards in the content review option

## [2.8.0] - 2026-09-21

### Added

- Help command MCP tool table now includes `content_gaps`
- README now documents search keyword opportunities and page ideas via MCP

### Changed

- Main `landingrabbit` skill now mentions search keyword opportunities in the content review option

## [2.7.0] - 2026-09-07

### Added

- Help command MCP tool table now includes `get_page_format_guide`, `export_pages_csv`, and `send_meeting_transcripts`
- Page format skill now documents `tabs` sections with `top`, `left`, and `right` layouts, split cards, and autoplay options
- Page format skill now documents that a pricing line with several periods becomes one option per period
- README now documents tabs sections, page creation from ideas or transcripts, the page format guide over MCP, collection placement on publish, CSV export, and meeting transcript content-gap analysis

### Changed

- Help command MCP tool table renames `create_landing_page` to `create_page`, which now generates any page type from ideas and materials in one call
- Main `landingrabbit` skill now offers content review (CSV export and meeting transcripts) and mentions collections in page-editing workflows

### Removed

- Help command MCP tool table drops `plan_your_landing_page`, `create_detailed_plan`, and `generate_landing_page`; `create_page` replaces the three-step flow

## [2.6.0] - 2026-07-20

### Added

- Help command MCP tool table now includes `search_icons`
- README now documents planning reference designs against stock section layouts and finding icons from the built-in icon library via MCP

### Changed

- Help command MCP tool table renames `template` to `manage_templates`, which now also plans whether a described or pictured design is achievable with stock layouts
- Main `landingrabbit` skill now mentions icons and recreating sections from reference designs in page-editing workflows

## [2.5.0] - 2026-06-28

### Added

- Help command MCP tool table now includes `custom_design`
- README now documents building fully custom section layouts via MCP

### Changed

- Main `landingrabbit` skill now mentions custom section layouts in page-editing workflows

## [2.4.0] - 2026-06-18

### Added

- Help command MCP tool table now includes `manage_tags` and `manage_categories`
- Page format skill now documents `feed` sections for dynamic collection post lists
- Page format skill now documents current LandingRabbit layout directives, including saved styles, media visibility, image fit, section header positions, pricing switches, carousel autoplay, logo scrolling, and feed configuration
- Page format skill now supports nested `[boxes]` and `[testimonial]` blocks where LandingRabbit imports them
- Page format skill now documents richer bullet/icon markers, bottom CTAs, testimonial media/logos, and article-style custom content
- README now documents feed sections, expanded formatting directives, and tag/category management via MCP

### Changed

- Main `landingrabbit` skill now mentions tag and category management in page-editing workflows

## [2.3.1] - 2026-03-26

### Changed

- Rewrote MCP tool descriptions in help command to use task-oriented language

## [2.3.0] - 2026-03-26

### Added

- Help command MCP tool table now includes `edit_page_images`
- README now documents image management workflows (upload, search, and placement)

### Changed

- Main `landingrabbit` skill now mentions image editing when guiding users through page-editing workflows

## [2.2.0] - 2026-03-12

### Added

- Help command MCP tool table now includes `template`
- README now documents MCP template management workflows, including template inspection, default template management, delete-on-explicit-request guidance, and section-group brand style updates
- README now adds multi-locale guidance for locale-specific brand style changes

### Changed

- Main `landingrabbit` skill now mentions template editing when guiding users through page-management workflows

## [2.1.0] - 2026-03-10

### Changed

- Help command MCP tool table now includes `update_page_metadata`
- Main `landingrabbit` skill now mentions SEO metadata editing for existing pages
- Help and README wording updated to reflect page metadata inspection and SEO metadata editing via MCP

## [2.0.0] - 2026-02-27

### Breaking

- **Plugin renamed** from `landingrabbit-skills` to `landingrabbit` — existing installs must uninstall and reinstall with `landingrabbit@landingrabbit`
- **Skill renamed** from `landingrabbit-page-format` to `page-format` — invoked as `/landingrabbit:page-format`
- **Codex support removed** — `.codex/INSTALL.md` deleted, all Codex references removed

### Added

- `/landingrabbit:landingrabbit` skill — main entry point that checks MCP connection and guides users through available workflows
- `/landingrabbit:help` command — lists all skills and MCP tools with connection status in ASCII tables
- Claude for Desktop install instructions alongside Claude Code CLI
- MCP connection verification section in README
- Uninstall instructions for both Claude Code CLI and Claude for Desktop
- Auto-update tip for marketplace sources

### Changed

- Install instructions split into separate code blocks to prevent copy-paste errors
- MCP check in `page-format` skill now suggests `/mcp` directly instead of redirecting to help
- README rewritten with separate sections for CLI, Desktop, and local path installs

## [1.2.0] - 2026-02-26

### Added

- MCP server integration connecting to the LandingRabbit API (`api.landingrabbit.com`)
- `plugin.json` manifest with MCP server configuration and plugin metadata
- README section documenting MCP server setup and OAuth flow

### Changed

- Moved plugin metadata (author, license, version) from `marketplace.json` into `plugin.json`
- Simplified `marketplace.json` plugin entry to rely on auto-discovery

## [1.1.0] - 2026-02-18

### Added

- `[icon]: ...` field for `collection` + `boxes-icons` items
- `comparison` section guidance for "goodbye / hello" contrasting copy patterns
- Rule: use `stepDecoration: none` when step items already have emoji markers
- Rule: `---` separators only between sections, never inside content blocks
- Rule: keep URLs only inside markdown links, not as standalone lines

### Changed

- `boxes-icons` layout uses dedicated `[icon]` field instead of embedding emoji in eyebrow
- Clarified `steps` vs `comparison` selection for opposing list groups
- Comparison bullet lines use plain text; LandingRabbit renders icons automatically

## [1.0.0] - 2026-02-16

### Added

- A skill for creating a page structure and copy that map cleanly to LandingRabbit-supported sections and content items.

---

[unreleased]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.17.0...HEAD
[2.17.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.16.0...v2.17.0
[2.16.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.15.0...v2.16.0
[2.15.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.14.0...v2.15.0
[2.14.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.13.0...v2.14.0
[2.13.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.12.0...v2.13.0
[2.12.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.11.1...v2.12.0
[2.11.1]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.11.0...v2.11.1
[2.11.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.10.0...v2.11.0
[2.10.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.9.0...v2.10.0
[2.9.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.8.0...v2.9.0
[2.8.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.7.0...v2.8.0
[2.7.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.6.0...v2.7.0
[2.6.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.5.0...v2.6.0
[2.5.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.4.0...v2.5.0
[2.4.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.3.1...v2.4.0
[2.3.1]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v1.2.0...v2.0.0
[1.2.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/landingrabbit/landingrabbit-skills/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/landingrabbit/landingrabbit-skills/releases/tag/v1.0.0
