# Migrating to Miso

This page covers migrating an existing site to Miso from Jekyll (Liquid templates) or Hugo (Go templates), plus a full Liquid → Twig syntax reference.

---

## Liquid → Twig Quick Guide

Twig and Liquid share the same delimiter style (`{{ }}` for output, `{% %}` for logic), so most templates feel familiar. The main differences are filter syntax and a handful of tag names.

| Liquid | Twig |
| --- | --- |
| `{{ page.title }}` | `{{ page.title }}` — identical |
| `{{ page.date \| date: "%B %d, %Y" }}` | `{{ page.date \| date_format("%B %d, %Y") }}` — use Miso's `date_format` filter; strftime `%` codes work |
| `{% if page.draft %}...{% endif %}` | `{% if page.draft %}...{% endif %}` — identical |
| `{% assign foo = "bar" %}` | `{% set foo = 'bar' %}` |
| `{% capture foo %}...{% endcapture %}` | `{% set foo %}...{% endset %}` |
| `{% include 'header.html' foo='bar' %}` | `{% include "partials/header.twig.html" with { foo: 'bar' } %}` — omit `with` if no variables |
| `{{ site.time \| date: "%Y" }}` | `{{ "now" \| date("Y") }}` |
| `{{ forloop.index }}` inside `{% for %}` | `{{ loop.index }}` — also `loop.first`, `loop.last`, `loop.length` |
| `{{ content }}` in layouts | `{{ content\|raw }}` — Twig escapes HTML by default; `\|raw` is required |
| `page.title`, `page.slug`, `site.title` | Same names in Twig; site-level data under `site.*` |
| `{% unless condition %}` | `{% if not condition %}` |
| `{{ var \| default: "fallback" }}` | `{{ var \| default("fallback") }}` |
| `{{ var \| upcase }}` | `{{ var \| upper }}` |
| `{{ var \| downcase }}` | `{{ var \| lower }}` |
| `{{ var \| strip_html }}` | `{{ var \| strip_html }}` — built-in Miso filter |
| `{{ var \| truncatewords: 20 }}` | `{{ var \| truncate_words(20) }}` — built-in Miso filter |
| `{{ var \| slugify }}` | `{{ var \| slugify }}` — built-in Miso filter |

> Twig uses `{% ... %}` for statements and `{{ ... }}` for output — consistent with Liquid's delimiter style, so most templates are straightforward to port.

---

## Migrating a Jekyll Theme

1. Copy your Liquid layouts and partials into `templates/` and rename them to `.twig.html`.
   - `_layouts/default.html` → `templates/base.twig.html`
   - `_includes/header.html` → `templates/partials/header.twig.html`

2. Translate Liquid syntax to Twig using the table above. The most common changes:
   - `{% assign %}` → `{% set %}`
   - `{% include 'file.html' %}` → `{% include "partials/file.twig.html" %}`
   - `{{ content }}` → `{{ content|raw }}`

3. Move `_sass`, `assets`, or theme CSS into `css/` (or another directory listed under `paths.assets` in `_config/site.yaml`).

4. Update asset paths from relative to root-relative: `href="css/main.css"` → `href="/css/main.css"`.

5. Move content from `_posts/` into `content/blog/`. Jekyll's `YYYY-MM-DD-slug.md` filenames are supported — Miso infers the date and slug automatically.

6. Replace `_config.yml` with `_config/site.yaml`. Map the common fields:

   | Jekyll `_config.yml` | Miso `_config/site.yaml` |
   | --- | --- |
   | `title: My Site` | `site.title: "My Site"` |
   | `description: ...` | `site.description: "..."` |
   | `url: https://example.com` | `site.base_url: "https://example.com"` |
   | `permalink: /:year/:month/:day/:slug/` | `collections.blog.permalink: "/{slug}/"` |
   | `paginate: 5` | `collections.blog.pagination.per_page: 5` |

7. Run `miso build` and `miso run` iteratively to verify output.

---

## Migrating a Hugo Theme

1. **Inventory** the theme's `layouts/`, `assets/` (or `static/`), shortcodes, and partials. Note menu definitions (usually in `config.toml`) and content types.

2. **Copy layouts** into `templates/` and convert Go template syntax to Twig:

   | Hugo | Twig |
   | --- | --- |
   | `{{ .Title }}` | `{{ page.title }}` |
   | `{{ .Content }}` | `{{ content\|raw }}` |
   | `{{ .Params.foo }}` | `{{ page.foo }}` |
   | `{{ .Site.Title }}` | `{{ site.title }}` |
   | `{{ partial "header.html" . }}` | `{% include "partials/header.twig.html" %}` |
   | `{{ .Paginator.PageNumber }}` | `{{ pagination.page }}` |
   | `{{ range .Pages }}` | `{% for post in documents %}` |

   Use `.twig.html` filenames to match Miso's convention.

3. **Copy assets** from Hugo's `static/` or the output of its asset pipeline into `css/` or other asset directories listed in `_config/site.yaml`.

4. **Translate menu definitions** from `config.toml` into `_config/menu.yaml`. Miso's `menus.primary` renderer handles nested menus automatically.

5. **Replace shortcodes** with Twig includes or custom filters. Hugo-specific Markdown shortcodes need manual conversion — see [Writing a Plugin](Writing-a-Plugin) for adding custom Twig filters.

6. Run `miso build` and `miso run` iteratively to confirm pages match the original Hugo output.

---

## Using the miso-convert Claude skill

For a fully guided, automated conversion, use the **miso-convert** Claude Code skill. It analyses your HTML source, extracts templates, converts content to Markdown, and wires up collections — all in one session.

See the [miso-convert Skill](miso-convert-Skill) wiki page for details.
