# miso-schema Claude Skill

`miso-schema` is a **Claude Code skill** that reads your Miso project and generates pre-filled `*-schema.yml` files in `_config/` — so your structured data contains real values from day one instead of placeholder text.

---

## Installation

```bash
mkdir -p ~/.claude/skills/miso-schema && \
  curl -sL https://raw.githubusercontent.com/funky-monkey/static-site-miso/main/skills/miso-schema/SKILL.md \
  -o ~/.claude/skills/miso-schema/SKILL.md
```

---

## Usage

Run it from any Miso project directory in Claude Code:

> "Set up structured data for this Miso project"
> "Generate the schema files for my site"
> "Add JSON-LD to my Miso site"

Claude will read your `_config/site.yaml`, inspect your collections, and write the right schema files with your actual site title, URLs, and other values already filled in.

---

## What it does

### 1. Reads your project

- `_config/site.yaml` — extracts title, base_url, description, author, social links, logo
- `_config/menu.yaml` — checks whether a primary nav exists (needed for BreadcrumbList)
- Collection names — determines which content types you have (blog, docs, etc.)
- Sample content files — looks for frontmatter fields like `author`, `price`, `rating`
- Existing `*-schema.yml` files — never overwrites unless you ask

### 2. Decides which schemas to generate

| Condition | Schema generated |
| --- | --- |
| Always | `website-schema.yml`, `webpage-schema.yml` |
| `menu.yaml` has a primary nav | `breadcrumblist-schema.yml` |
| Site has a logo, org name, or social links | `organization-schema.yml` |
| Site has a `blog`, `news`, or `posts` collection | `article-schema.yml` |
| Site is a SaaS/plugin/app, or has pricing data | `software-application-schema.yml` |

Claude tells you which schemas it's going to generate and why, then asks for confirmation before writing anything.

### 3. Fills values from real data

Fields that can be derived automatically:

- Site name, URL, description — from `site.title`, `site.base_url`, `site.description`
- Author — from `site.seo.author`
- Social profiles — from `site.seo.twitter.site` and any `social_*` fields
- Collection names — from the `collections:` block
- Per-page dynamic fields — left as Twig expressions (`{{ page.title }}`, `{{ page.date }}`, etc.) that resolve at build time

Fields it cannot derive are written as `FILL_IN` with a note in the summary.

### 4. Summary

After writing, Claude reports:
- Which files were created
- Which fields were filled from real data vs. need manual completion
- Whether `{% for schema in schemas %}...{% endfor %}` is already in your `base.twig.html`

---

## The schema files

### website-schema.yml

Establishes your site's identity in Google. Every site should have this.

```yaml
vars:
  name: "My Site"
  url: "https://example.com"

schema:
  "@context": "https://schema.org"
  "@type": "WebSite"
  name: "{{ vars.name }}"
  url: "{{ vars.url }}"
```

If your site has client-side search (via `--search`), Claude also adds a `potentialAction` block that enables Google's Sitelinks Searchbox.

### webpage-schema.yml

Per-page metadata. The Twig expressions resolve automatically at build time — no manual updates needed.

```yaml
schema:
  "@context": "https://schema.org"
  "@type": "WebPage"
  name: "{{ page.title ?? site.title }}"
  description: "{{ page.meta_description ?? site.description }}"
  url: "{{ site.base_url }}{{ page.permalink }}"
```

### organization-schema.yml

Company identity — influences Google's Knowledge Panel and brand recognition in search.

```yaml
vars:
  name: "My Company"
  url: "https://example.com"
  logo: "https://example.com/img/logo.png"
  social_twitter: "https://twitter.com/mycompany"

schema:
  "@context": "https://schema.org"
  "@type": "Organization"
  ...
```

### breadcrumblist-schema.yml

The `itemListElement` array is **auto-generated** from `_config/menu.yaml` — you don't write it manually. Just set `base_url` and activate the file.

### article-schema.yml

Applied only to your blog (or named) collection. Author, headline, and dates come from page frontmatter at build time.

### software-application-schema.yml

Shows your product's pricing and ratings directly in Google SERPs. Note: omit `aggregateRating` if you don't have real rating data — fake ratings violate Google's guidelines.

---

## Activating schemas in your template

Add this to the `<head>` of `base.twig.html` once — Miso handles the rest:

```twig
{% for schema in schemas %}
<script type="application/ld+json">{{ schema|raw }}</script>
{% endfor %}
```

The skill checks whether this is already present before reminding you.

---

## Testing your structured data

After building, validate with:

- [Google Rich Results Test](https://search.google.com/test/rich-results)
- [Schema.org Validator](https://validator.schema.org/)
