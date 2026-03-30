# miso-convert Claude Skill

`miso-convert` is a **Claude Code skill** that converts any existing static HTML website into a Miso project automatically. It guides Claude through a systematic, phase-by-phase conversion — analysing HTML files, extracting templates, converting content to Markdown, and wiring up collections.

---

## Installation

Install with a single command:

```bash
mkdir -p ~/.claude/skills/miso-convert && \
  curl -sL https://raw.githubusercontent.com/funky-monkey/static-site-miso/main/skills/miso-convert/SKILL.md \
  -o ~/.claude/skills/miso-convert/SKILL.md
```

The skill file lives at `skills/miso-convert/SKILL.md` in this repo. You can customise it for your own conventions.

---

## Usage

Once installed, trigger it in any Claude Code session:

> "Convert the HTML site at `path/to/source/` into a Miso project at `path/to/dest/`"

Claude will ask a few quick questions about your tech stack (CSS framework, JS approach, naming conventions) — once, at the start — then work through the full conversion.

---

## What it does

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

---

## Template selection guide

The skill chooses the right template for each page automatically, but here's the rule it follows:

| Page type | Template | Content style |
| --- | --- | --- |
| Simple prose (blog post, doc, article) | `page.twig.html` | Plain Markdown |
| Rich layout (hero + grids + sections + cards) | `full-page.twig.html` | Raw HTML in the `.md` file |
| Collection list | dedicated list template | Twig loop over `collections.*` |
| Collection item | dedicated item template | Frontmatter + Markdown/HTML body |

**Quick rule:** if `<main>` contains multiple `<section>` tags each with their own `<div class="container">`, use `full-page.twig.html`.

---

## Known gotcha — `<textarea>` in Markdown

GFM's `DisallowedRawHtmlExtension` escapes `<textarea>` tags when they appear inline (e.g. immediately after a `<label>` with no blank line). The fix is to always put a blank line before any `<textarea>` in your `.md` content files:

```html
<label class="form-label" for="msg">Message</label>

<textarea id="msg" name="msg" class="form-textarea"></textarea>
```

The skill applies this rule automatically during Phase 5.
