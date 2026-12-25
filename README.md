# LandingRabbit Skills

AI skills for formatting landing page copy into [LandingRabbit](https://landingrabbit.com)-ready markdown.

## What's included

| Component                | Description                                                                          |
| ------------------------ | ------------------------------------------------------------------------------------ |
| `landingrabbit` (skill)  | Main entry point — guides you through creating, editing, or managing pages           |
| `page-format` (skill)    | Converts landing page copy into structured markdown that LandingRabbit can parse     |
| `help` (command)         | Lists all available skills and MCP tools with connection status                      |
| LandingRabbit MCP server | Connects to the LandingRabbit API via OAuth so Claude can manage pages, templates, styles, custom layouts, the site navigation and footer, forms, the site's llms.txt, what LandingRabbit knows about your brand, tags, categories, and collections directly, and read site analytics |

### Supported section types

| Section        | Use for                                                |
| -------------- | ------------------------------------------------------ |
| `hero`         | Opening value proposition and primary CTA              |
| `trustedBy`    | Social proof logos and credibility                     |
| `steps`        | Process flows, pain points, checklists, metrics        |
| `tabs`         | Clickable tabs, one content card per tab               |
| `collection`   | Feature/benefit/service blocks with repeatable items   |
| `testimonials` | Customer proof quotes                                  |
| `pricing`      | Plan comparison tables                                 |
| `comparison`   | Before/after or contrasting list groups                |
| `faq`          | Question-and-answer pairs                              |
| `cta`          | Focused conversion sections                            |
| `custom`       | Free-form mixed content (about us, narratives, embeds) |
| `feed`         | Dynamic post lists from a workspace collection          |
| `mediaGrid`    | Photo or video tiles with short text and a button      |

### Content fields

Sections use markdown-native structure:

- Eyebrow: `[eyebrow]: ...`
- Icon (collection `boxes-icons`): `[icon]: ...`
- Smallprint: `[smallprint]: ...`
- Small print row: `[smallprint-row]` … `[/smallprint-row]`, one item per line, each with an optional `:icon:` at its start
- Titles: `#`, `##`, `###`
- Body: plain markdown paragraphs
- CTAs: `[Label](url)` — one per line
- Images: `![Alt](url)`
- Embeds: fenced `html` blocks
- Styled bullets: `✅`, `✓`, `☑`, `❌`, `✗`, `⭐`, `→`, `➡️`, `-`, `*`, `•`, or `:icon:` prefixes
- Nested boxes/testimonials: `[boxes]` in hero, cta, and any collection item, `[testimonial]` where supported
- Lists in custom sections: `[faq]`, `[boxes]`, `[testimonials]`, and `[steps]` blocks
- Lead paragraph in custom sections: `[lead]` … `[/lead]`, or `[lead]: ...` for one line
- Bottom CTAs: `[bottomCtas]` or `[bottomCta]` for feed

### Layout options

Most sections support a `suggestedLayout` directive:

```
hero          → horizontal, horizontal-reversed, vertical; mediaVisibility; imageFit; style
steps         → stepDecoration; mediaVisibility; mediaPosition; imageFit; stepIcon; style
tabs          → top, left, right; cardStyle; mediaSide; tabContentMode; autoplay; autoplayProgress; imageFit; style
collection    → alternate, boxes, boxes-text, boxes-icons; sectionHeaderPosition; dividers; imageFit; style
testimonials  → carousel, grid; carouselAutoplay; sectionHeaderPosition; imageFit; style
comparison    → boxes-text, boxes, boxes-icons; imageFit
cta           → default, embed; mediaVisibility; imageFit; style
custom        → left, middle; style
pricing       → pricingSwitch; style
faq           → sectionHeaderPosition; style
trustedBy     → logosScroll; logosScrollSpeed; style
feed          → boxes, boxes-text, alternate; collection; itemCount; showDescription; showTimestamp; readMoreText
mediaGrid     → media-grid, media-mosaic, media-carousel, media-expand; textVisibility; autoplay; logosScroll; logosScrollSpeed; sectionHeaderPosition; style
```

## Install

### Claude Code (CLI)

Run these in your terminal:

```bash
claude plugin marketplace add LandingRabbit/landingrabbit-skills
```

```bash
claude plugin install landingrabbit@landingrabbit
```

To update, pull the latest marketplace version first:

```bash
claude plugin marketplace update landingrabbit
```

If the marketplace update pulled a newer version, update the installed plugin too:

```bash
claude plugin update landingrabbit@landingrabbit
```

**Tip:** To enable auto-updates, open `/plugin` inside a Claude session, go to **Marketplaces**, select **landingrabbit**, and choose **Enable auto-update**.

### Claude for Desktop

Run these inside a Claude session:

```text
/plugin marketplace add LandingRabbit/landingrabbit-skills
```

```text
/plugin install landingrabbit@landingrabbit
```

### Local path

If you already have this repository locally, you can add it from a local path instead of the GitHub source.

**CLI:**

```bash
claude plugin marketplace add /path/to/landingrabbit-skills
```

```bash
claude plugin install landingrabbit@landingrabbit
```

**Desktop:**

```text
/plugin marketplace add /path/to/landingrabbit-skills
```

```text
/plugin install landingrabbit@landingrabbit
```

### Connect the MCP server

The plugin includes an MCP server that connects to the LandingRabbit API. On first use, Claude will open an OAuth flow in your browser so you can authorize access to your LandingRabbit account.

To verify the connection, run `/mcp` inside Claude and check that the `landingrabbit` server appears.

### Get started

Run `/landingrabbit` inside Claude to get started.

## Uninstall

### Claude Code (CLI)

```bash
claude plugin uninstall landingrabbit@landingrabbit
```

```bash
claude plugin marketplace remove landingrabbit
```

### Claude for Desktop

```text
/plugin uninstall
```

Select `landingrabbit` from the list, then remove the marketplace source:

```text
/plugin marketplace remove landingrabbit
```

## Usage

Run `/landingrabbit:landingrabbit` to get started. It checks your MCP connection and walks you through what you can do.

If you do not have a LandingRabbit workspace yet, you can set up your website in the chat. When you authorize the MCP server, choose **Create website**, then tell Claude "Build my new website with LandingRabbit." Claude confirms your business details, agrees the logo and visual direction with you, plans the homepage, and shows you an image of it. Claude creates the workspace only after you approve that image. Claude then drafts the homepage and compares each part with the approved image.

With the MCP server connected, Claude can create a new page from your ideas, notes, or a meeting transcript. Claude can also convert finished copy into a page, and it can read the LandingRabbit page format guide over MCP, so copy drafted in chat imports without loss. Claude treats finished copy as an article or a landing page, and it asks you when the copy could be either. Finished copy can have up to 70,000 characters. Claude adds longer copy to the page in parts.

Each new page gets a name in the LandingRabbit page list, which visitors do not see. Claude can give the name, or LandingRabbit names the page after its meta title. A new page for the site's homepage gets the name "Homepage" and the site root as its suggested address. Any other new page also gets a suggested address, and Claude can use it when it publishes the page for the first time. Claude can also rename a page, and a rename does not change a live page.

Claude can also inspect workspace pages, look up a specific page by slug, update SEO metadata, read a page's current sections, edit existing page content, manage tags and categories, list and create collections such as a blog, manage page images (upload, search, and place), turn an image slot into a gallery of images and videos with an optional auto-loop, give a slot a separate image for phones, put a background image or video behind a section or the footer, and find icons from the built-in icon library directly from chat. On publish, Claude can place a page in a collection, move it to the site root or to a new address, or republish the homepage. When a live page moves, its old address redirects to the new one. Before a page's first publish, Claude asks whether search engines should find the page. Claude can also set the social image shown when a page is shared, import images and videos from public links, and hand you a one-time upload link for files attached in chat. Documents attached in chat, such as PDF, Word, Excel, or PowerPoint files, go through a separate one-time upload link, so a button or link on a page can offer them. Pages without their own social image use the site's default social image when you set one in Site settings. Claude can also give a page's card in collection lists and Feed sections a title and description that differ from the page's own. In a custom section, Claude can put an image at the end of a paragraph or list item, replace an image inside the text, or remove it.

Claude can search what your pages say: every mention of a word or phrase, or every section about a topic, across published pages, drafts, navigation, and footer. It can then fix the exact fields it found and publish without overwriting newer work. Claude can also list, create, and delete the redirects of your live site, for example after a site migration. After you confirm, a redirect can also replace a published collection, and the pages of that collection stay as drafts.

Claude can also edit the site navigation and footer: links, dropdown groups, buttons, footer link groups and text, small print, social links, and logos. Claude can make the navigation hide while visitors scroll, add a second logo for dark pages, and give one page its own navigation look. Claude reads the navigation or footer before each change, so a change that someone saved after that read is never lost. The live site shows the change after Claude publishes any page on the site. Claude can also read and change the colors, fonts, and spacing of the navigation and footer.

Claude can list, create, and edit your forms: fields, looks, and what visitors see after they send the form. Claude puts a form on a page as an embed, and every submission reaches the Forms inbox in LandingRabbit. A saved form change also reaches the published pages that show the form, after an automatic rebuild. Claude asks you before it turns on email notifications or adds an address.

Claude can also read, replace, or remove your site's llms.txt: a public plain-text file that tells AI tools such as ChatGPT and Claude what your site is about and which pages matter. The live site serves it at /llms.txt, and each language site has its own file. Claude reads the file before each change, so a change that someone saved after that read is never lost.

Claude can read and change what LandingRabbit knows about your brand: the tone of voice, the value proposition, and the saved materials. LandingRabbit's AI uses the tone of voice and the value proposition when it writes new copy, and existing pages keep their text. Claude can also read them, and the saved materials that fit the task, when it writes page copy itself. Claude reads the current text before each change, so a change that someone saved after that read is never lost. Claude can add a note to saved materials, and it deletes a saved material only after you confirm it by name.

In a site whose languages are separate workspaces, Claude can link the same page or collection across the language workspaces that your connection covers. Search engines then find every language version. When structured data is on in the site settings, Claude can add your own schema.org markup to a page. Every page gets default markup from the site. Your markup can add fields to it or change them, such as the LinkedIn profile of an article's author or the organization's address. Your field replaces the default field of the same name on that page, and Claude tells you which default fields you replaced. Claude can also choose whether the pages of a collection get the article, blog post, news article, or web page type.

When you move a blog from another platform, such as WordPress, Ghost, or Webflow, Claude can import the posts you exported. Each post becomes a draft or a published page. Imported posts are hidden from search engines unless you choose otherwise. Its items keep their source order: headings, lists, tables, images, embeds, code blocks, eyebrows, bylines, button rows, logos, and highlighted boxes. A post can also hold `[faq]`, `[boxes]`, `[testimonials]`, and `[steps]` blocks in the page format, and each block becomes one list. Claude uploads each image once and saves its alt text as the image description in the media library. That alt text replaces the description that the same image already has.

For content review, Claude can export every page to a CSV file, or send a meeting transcript for content-gap analysis. The analysis runs in the background and its recommendations appear on the Meetings page in LandingRabbit.

Claude can also work through the cards on the Meetings page: list open cards, ask you the card's question, send your answer for a check against your published pages, record which page you create or update for a card, and dismiss a card on request.

In a workspace with Ask AI, Claude can also work through the Content Gaps cards under Ask AI: questions that visitors asked the Ask AI chat and that your website does not fully answer. Claude can list the cards with the visitors' own words, ask you a card's question and send your answer for a check, record which page answers a card, and dismiss a card on request. When you publish that page, LandingRabbit checks it and closes the card if the page answers the question.

Claude can also list the search keywords your workspace could rank for, grouped into topics with page ideas, and turn a chosen idea into the brief for a new page. This needs confirmed competitors under Brand in LandingRabbit.

Workspace owners can ask Claude about site traffic, with the same numbers as the Analytics tab: visitors, visits, page views, bounce rate, visit duration, sources, pages, countries, devices, and goals. Claude can filter these numbers and compare a period with the period before it. Claude can also show the cards from the Insights panel, which tell what to fix or keep on each page, and make the changes you agree to.

When a section should look better but the exact change is not decided yet, Claude can open the section as it renders, draft a few design options, show you each option as desktop and mobile images, and apply the one you pick. Nothing is written to the page until you choose.

Claude reads a section's style values and sets the exact values it needs. Claude can change the look of one card, or of one small card inside a card, and it can change a look on the whole website, such as every button or every heading. Claude can also use any font from Google Fonts. A Style is shared, so a change to it reaches every section that uses it. When you want only one section changed, Claude asks whether to change every section that uses the Style or to give this section its own Style. A style change shows at once in the editor and in previews, and visitors see it after the next publish of any page.

Claude can also list a page's versions and edit one specific version instead of the default edit target.

Claude can also manage section style templates through MCP: plan how to recreate a described or pictured design with stock section layouts, inspect the active template/brand/base layers for a layout, create or update section templates, mark a template as the default for its layout, delete a template on explicit request, and update brand styles for an entire section group. When one section cannot hold a design, Claude can plan two sections, one above the other, and build them after you agree.

When a section needs a layout that isn't available out of the box, Claude can build a fully custom section design through MCP: start from a placeholder-based starter layout, save or update the custom layout for a section, and revert back to standard rendering — all while keeping chosen parts of the section editable in the editor.

In some multi-locale workspaces, Claude may ask you to detach inherited styles before applying locale-specific brand style changes.

One MCP connection can cover several workspaces. You choose them when you authorize the connection, and Claude asks which workspace to use before it acts.

Agencies can authorize the MCP server for **My brands** instead of a workspace. That connection offers two tools: list your brands, and edit a brand's design, including colors, fonts, buttons, spacing, section layouts, and custom section Styles. A brand-wide change shows as a preview on the brand page and is saved after you approve it.

To format existing copy into LandingRabbit-ready markdown, use `/landingrabbit:page-format`. Give it your landing page copy — headlines, descriptions, CTAs, testimonials, pricing, FAQ, tabs, feed sections, media grids, article content, etc. — and it returns a single markdown document ready to import. The skill preserves your content and tone.

Run `/landingrabbit:help` to see all available skills and MCP tools.

## License

[MIT](LICENSE)
