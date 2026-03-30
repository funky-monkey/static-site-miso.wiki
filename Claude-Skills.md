# Claude Skills

Miso ships two Claude Code skills that automate common workflows. Install them with a single `curl` command and trigger them by describing what you want in plain English.

---

- [miso-convert](#miso-convert) — Convert an existing HTML website into a Miso project
- [miso-schema](#miso-schema) — Generate pre-filled Schema.org JSON-LD config files

---

## miso-convert

`miso-convert` converts any existing static HTML website into a Miso project automatically. It guides Claude through a systematic, phase-by-phase conversion — analysing HTML files, extracting templates, converting content to Markdown, and wiring up collections.

### Installation

```bash
mkdir -p ~/.claude/skills/miso-convert && \
  curl -sL https://raw.githubusercontent.com/funky-monkey/static-site-miso/main/skills/miso-convert/SKILL.md \
  -o ~/.claude/skills/miso-convert/SKILL.md
```

### Usage

```
"Convert the HTML site at path/to/source/ into a Miso project at path/to/dest/"
```

Claude will ask a few quick questions about your tech stack (CSS framework, JS approach, naming conventions) — once, at the start — then work through the full conversion.

### What it does

The skill walks through 8 phases:

| Phase | What happens |
| --- | --- |
| **0 — Tech stack** | Asks about CSS framework, JS approach, and naming conventions once. Stores answers and applies them consistently. |
| **1 — Inventory** | Lists all `.html` files; classifies each as prose or rich layout; identifies collections. |
| **2 — Plan** | Produces a mapping of templates, content files, and collections for your approval before writing anything. |
| **3 — Base template** | Extracts the shared `<head>`, nav, and footer into `base.twig.html`. Fixes asset paths and nav links. |
| **4 — Page templates** | Creates `.twig.html` templates for each unique page type — `full-page.twig.html` for rich layouts, `page.twig.html` for prose, dedicated templates for collections. |
| **5 — Content** | Converts each page body into a `.md` file with YAML frontmatter. Pastes raw HTML for rich layout pages; converts to Markdown for prose pages. |
| **6 — Assets** | Copies `css/`, `js/`, `img/` verbatim to the destination. |
| **7 — Config** | Generates `_config/site.yaml` with site metadata and collection definitions. |
| **8 — Summary** | Reports what was created, collections defined, and any manual fixes needed. |

### Template selection guide

| Page type | Template | Content style |
| --- | --- | --- |
| Simple prose (blog post, doc, article) | `page.twig.html` | Plain Markdown |
| Rich layout (hero + grids + sections + cards) | `full-page.twig.html` | Raw HTML in the `.md` file |
| Collection list | dedicated list template | Twig loop over `collections.*` |
| Collection item | dedicated item template | Frontmatter + Markdown/HTML body |

**Quick rule:** if `<main>` contains multiple `<section>` tags each with their own `<div class="container">`, use `full-page.twig.html`.

### Known gotcha — `<textarea>` in Markdown

GFM's `DisallowedRawHtmlExtension` escapes `<textarea>` tags when they appear inline (e.g. immediately after a `<label>` with no blank line). Always put a blank line before any `<textarea>` in `.md` content files:

```html
<label class="form-label" for="msg">Message</label>

<textarea id="msg" name="msg" class="form-textarea"></textarea>
```

The skill applies this rule automatically during Phase 5.

---

## miso-schema

`miso-schema` reads your Miso project and generates pre-filled `*-schema.yml` files in `_config/` — so your structured data contains real values from day one instead of placeholder text.

### Installation

```bash
mkdir -p ~/.claude/skills/miso-schema && \
  curl -sL https://raw.githubusercontent.com/funky-monkey/static-site-miso/main/skills/miso-schema/SKILL.md \
  -o ~/.claude/skills/miso-schema/SKILL.md
```

### Usage

```
"Set up structured data for this Miso project"
"Generate the schema files for my site"
"Add JSON-LD to my Miso site"
```

Claude will read your `_config/site.yaml`, inspect your collections, and write the right schema files with your actual site title, URLs, and other values already filled in.

### What it does

**1. Reads your project**

- `_config/site.yaml` — extracts title, base_url, description, author, social links, logo
- `_config/menu.yaml` — checks whether a primary nav exists (needed for BreadcrumbList)
- Collection names — determines which content types you have (blog, docs, etc.)
- Sample content files — looks for frontmatter fields like `author`, `price`, `rating`
- Existing `*-schema.yml` files — never overwrites unless you ask

**2. Decides which schemas to generate**

| Condition | Schema generated |
| --- | --- |
| Always | `website-schema.yml`, `webpage-schema.yml` |
| `menu.yaml` has a primary nav | `breadcrumblist-schema.yml` |
| Site has a logo, org name, or social links | `organization-schema.yml` |
| Site has a `blog`, `news`, or `posts` collection | `article-schema.yml` |
| Site is a SaaS/plugin/app, or has pricing data | `software-application-schema.yml` |

Claude tells you which schemas it's going to generate and why, then asks for confirmation before writing anything.

**3. Fills values from real data**

- Site name, URL, description — from `site.title`, `site.base_url`, `site.description`
- Author — from `site.seo.author`
- Social profiles — from `site.seo.twitter.site` and any `social_*` fields
- Collection names — from the `collections:` block
- Per-page dynamic fields — left as Twig expressions (`{{ page.title }}`, `{{ page.date }}`, etc.) that resolve at build time
- Fields it cannot derive are written as `FILL_IN` with a note in the summary

### The schema files

| File | What it does |
| --- | --- |
| `website-schema.yml` | Establishes site identity in Google. Every site should have this. |
| `webpage-schema.yml` | Per-page title/description/URL — Twig expressions resolve at build time, no manual updates needed. |
| `organization-schema.yml` | Company identity — influences Google's Knowledge Panel. |
| `breadcrumblist-schema.yml` | `itemListElement` is auto-generated from `_config/menu.yaml` — just set `base_url` and activate. |
| `article-schema.yml` | Applied to your blog collection only. Author, headline, and dates come from frontmatter. |
| `software-application-schema.yml` | Shows pricing and ratings in SERPs. Omit `aggregateRating` if you have no real data — fake ratings violate Google's guidelines. |

### Activating schemas in your template

Add this to the `<head>` of `base.twig.html` once:

```twig
{% for schema in schemas %}
<script type="application/ld+json">{{ schema|raw }}</script>
{% endfor %}
```

The skill checks whether this is already present before reminding you.

### Testing

- [Google Rich Results Test](https://search.google.com/test/rich-results)
- [Schema.org Validator](https://validator.schema.org/)
