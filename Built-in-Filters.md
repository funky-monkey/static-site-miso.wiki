# Built-in Filters

Miso registers 20 Twig filters automatically on every build. They cover the patterns that come up on almost every static site — no extra packages or config needed.

---

## String filters

### `slugify`

Convert a string to a URL-safe slug.

```twig
{{ "Hello World!" | slugify }}
{# hello-world #}
```

Lowercases, removes non-alphanumeric characters, collapses whitespace and hyphens.

---

### `truncate_words`

Trim a string to N words, appending an ellipsis if truncated. Strips HTML before counting.

```twig
{{ post.content | truncate_words(25) }}
{{ post.content | truncate_words(25, " [read more]") }}
```

| Argument | Default | Description |
| --- | --- | --- |
| `words` | `20` | Maximum number of words to keep |
| `ellipsis` | `'…'` | String to append when truncated |

---

### `strip_html`

Remove all HTML tags, leaving plain text.

```twig
{{ post.content | strip_html }}
```

Often chained before `truncate_words` or `reading_time`:

```twig
{{ post.content | strip_html | truncate_words(30) }}
```

---

### `widont`

Replace the last space in a string with `&nbsp;` to prevent a typographic widow (a single word sitting alone on the last line of a heading or paragraph).

```twig
<h1>{{ page.title | widont }}</h1>
```

`"The quick brown fox"` → `"The quick brown&nbsp;fox"`

---

### `titlecase`

Convert a string to Title Case. Common minor words (`a`, `an`, `the`, `and`, `but`, `or`, `for`, `nor`, `on`, `at`, `to`, `by`, `in`, `of`, `up`, `as`) are kept lowercase unless they are the first or last word.

```twig
{{ "the art of war" | titlecase }}
{# The Art of War #}
```

---

### `encode_email`

HTML-entity-encode every character of an email address to deter scrapers. Renders correctly in all browsers.

```twig
<a href="mailto:{{ "hello@example.com" | encode_email }}">Email us</a>
```

`hello@example.com` → `&#104;&#101;&#108;&#108;&#111;&#64;&#101;&#120;&#97;&#109;&#112;&#108;&#101;&#46;&#99;&#111;&#109;`

---

## Content filters

### `reading_time`

Estimate reading time based on words per minute. Returns a human-readable string.

```twig
{{ post.content | reading_time }}
{# 4 min read #}

{{ post.content | reading_time(150) }}
{# slower reader — 5 min read #}
```

| Argument | Default | Description |
| --- | --- | --- |
| `wpm` | `200` | Words per minute reading speed |

Minimum returned value is `"1 min read"`.

---

### `excerpt`

Extract the first N sentences from a block of content. Strips all HTML tags before extracting.

```twig
{{ post.content | excerpt }}        {# first sentence #}
{{ post.content | excerpt(2) }}     {# first two sentences #}
```

| Argument | Default | Description |
| --- | --- | --- |
| `sentences` | `1` | Number of sentences to extract |

---

### `markdown`

Render an inline Markdown string to HTML. Most useful for frontmatter fields that contain lightweight Markdown (bold, links, inline code).

```twig
{# In frontmatter: description: "Built on **league/commonmark**" #}
{{ page.description | markdown }}
{# <p>Built on <strong>league/commonmark</strong></p> #}
```

---

## Date filters

### `date_format`

Format a date value. Accepts **strftime-style `%` codes** (familiar from Jekyll/Liquid) as well as standard **PHP `date()` format characters** — both work in the same format string.

```twig
{{ post.date | date_format("%B %d, %Y") }}   {# March 30, 2026 #}
{{ post.date | date_format("F j, Y") }}       {# March 30, 2026 #}
{{ post.date | date_format("%Y-%m-%d") }}     {# 2026-03-30 #}
```

| strftime code | PHP equivalent | Output example |
| --- | --- | --- |
| `%Y` | `Y` | `2026` |
| `%y` | `y` | `26` |
| `%m` | `m` | `03` |
| `%d` | `d` | `30` |
| `%B` | `F` | `March` |
| `%b` | `M` | `Mar` |
| `%A` | `l` | `Monday` |
| `%a` | `D` | `Mon` |
| `%H` | `H` | `14` (24h) |
| `%I` | `h` | `02` (12h) |
| `%M` | `i` | `05` (minutes) |
| `%S` | `s` | `09` (seconds) |
| `%p` | `A` | `PM` |

Input can be a `DateTime` object, a date string, or a Unix timestamp.

---

### `ago`

Return a human-readable relative time string.

```twig
{{ post.date | ago }}
```

Outputs `"just now"`, `"3 minutes ago"`, `"2 hours ago"`, `"5 days ago"`, `"3 weeks ago"`, `"2 months ago"`, `"1 year ago"`.

---

## URL filters

### `relative_url`

Prepend `site.base_url` (from `_config/site.yaml`) to a root-relative path. Already-absolute URLs are returned unchanged.

```twig
{{ "/about/" | relative_url }}
{# https://example.com/about/ #}
```

---

### `absolute_url`

Alias of `relative_url` — ensures a fully qualified `https://` URL. Useful when building Open Graph or sitemap links.

```twig
<meta property="og:url" content="{{ page.url | absolute_url }}">
```

---

### `cache_bust`

Append a `?v=<hash>` query string derived from the file's contents on disk. The hash changes whenever the file changes, busting browser caches automatically.

```twig
<link rel="stylesheet" href="{{ "/css/main.css" | cache_bust }}">
{# /css/main.css?v=a3f92c1b #}

<script src="{{ "/js/app.js" | cache_bust }}"></script>
{# /js/app.js?v=d4e8f001 #}
```

If the file doesn't exist at build time the original path is returned unchanged.

---

## Number filters

### `number_format`

Format a number with thousands separators and optional decimal places.

```twig
{{ 14999 | number_format }}          {# 14,999 #}
{{ 1234567.5 | number_format(2) }}   {# 1,234,567.50 #}
```

| Argument | Default | Description |
| --- | --- | --- |
| `decimals` | `0` | Decimal places |
| `dec` | `'.'` | Decimal point character |
| `sep` | `','` | Thousands separator character |

---

### `pluralize`

Choose the correct singular or plural form based on a count, with the count prepended.

```twig
{{ total | pluralize("post") }}          {# "1 post" or "3 posts" #}
{{ count | pluralize("reply", "replies") }}   {# "1 reply" or "4 replies" #}
```

| Argument | Default | Description |
| --- | --- | --- |
| `singular` | _(required)_ | Singular form |
| `plural` | `singular + 's'` | Plural form (omit for regular nouns) |

---

## Collection filters

These filters operate on arrays of pages or items (e.g. `collections.blog`) and are designed to be chained.

### `where`

Keep only items where a frontmatter field matches a value.

```twig
{% for post in collections.blog | where("category", "news") %}
```

Uses loose comparison (`==`) so string `"1"` matches integer `1`.

---

### `sort_by`

Sort items by a frontmatter field.

```twig
{# Newest first #}
{% for post in collections.blog | sort_by("date", "desc") %}

{# Alphabetical #}
{% for item in collections.docs | sort_by("title") %}
```

| Argument | Default | Description |
| --- | --- | --- |
| `field` | _(required)_ | Frontmatter key to sort by |
| `direction` | `'asc'` | `'asc'` or `'desc'` |

---

### `limit`

Return only the first N items.

```twig
{% for post in collections.blog | limit(3) %}
```

---

### `group_by`

Return an associative array keyed by the value of a frontmatter field.

```twig
{% for category, posts in collections.blog | group_by("category") %}
  <h2>{{ category | titlecase }}</h2>
  {% for post in posts %}
    <a href="/blog/{{ post.slug }}/">{{ post.title }}</a>
  {% endfor %}
{% endfor %}
```

---

## Chaining example

Filters can be chained freely. This pattern — filter, sort, limit — is the most common:

```twig
{% for post in collections.blog
    | where("featured", true)
    | sort_by("date", "desc")
    | limit(4)
%}
  <article>
    <h3>{{ post.title | widont }}</h3>
    <p>{{ post.date | date_format("%B %d, %Y") }} · {{ post.content | reading_time }}</p>
    <p>{{ post.content | strip_html | truncate_words(20) }}</p>
  </article>
{% endfor %}
```
