# Writing a Plugin

Miso's plugin system lets you add custom Twig filters, functions, and tests to any project without touching the core. The API is a single PHP file that returns a Twig extension instance.

---

## How it works

On every build, Miso scans `_plugins/` in your project root and `require`s any `*.php` file it finds. If the file returns an instance of `Twig\Extension\ExtensionInterface`, it is registered with the Twig environment before rendering begins.

That's it — no config keys, no class discovery, no registration step. Drop a file in, save, rebuild.

---

## Your first plugin

Create `_plugins/my-filters.php` in your project:

```php
<?php

declare(strict_types=1);

use Twig\Extension\AbstractExtension;
use Twig\TwigFilter;

return new class extends AbstractExtension {
    public function getFilters(): array
    {
        return [
            new TwigFilter('shout', fn(string $v) => strtoupper($v) . '!!!'),
        ];
    }
};
```

Use it in any template:

```twig
{{ page.title | shout }}
{# HELLO WORLD!!! #}
```

---

## Adding functions

Use `getFunctions()` to register Twig functions (called as `{{ my_func(arg) }}` rather than piped with `|`):

```php
use Twig\TwigFunction;

public function getFunctions(): array
{
    return [
        new TwigFunction('icon', function(string $name): string {
            return '<svg class="icon icon-' . $name . '"><use href="/icons.svg#' . $name . '"/></svg>';
        }, ['is_safe' => ['html']]),
    ];
}
```

```twig
{{ icon("arrow-right") }}
```

---

## Marking output as safe HTML

By default Twig escapes all output. If your filter or function returns HTML, declare it safe:

```php
new TwigFilter('badge', function(string $label) {
    return '<span class="badge">' . htmlspecialchars($label) . '</span>';
}, ['is_safe' => ['html']])
```

Without `['is_safe' => ['html']]` the angle brackets would be escaped as `&lt;span&gt;`.

---

## Injecting config or services

If your filter needs access to something from the environment (the project root, a config value, an external API), inject it via the anonymous class constructor:

```php
<?php

declare(strict_types=1);

use Twig\Extension\AbstractExtension;
use Twig\TwigFilter;

$apiKey = getenv('MAPS_API_KEY') ?: '';

return new class($apiKey) extends AbstractExtension {
    public function __construct(private readonly string $apiKey) {}

    public function getFilters(): array
    {
        return [
            new TwigFilter('map_url', function(string $address): string {
                return 'https://maps.googleapis.com/maps/api/staticmap?center='
                    . urlencode($address)
                    . '&key=' . $this->apiKey;
            }),
        ];
    }
};
```

---

## Organising multiple plugins

Each file is one extension. Split by concern if it helps:

```
_plugins/
  date-helpers.php      # date_format overrides, locale-aware filters
  image-helpers.php     # srcset builder, lazy-load wrapper
  commerce.php          # price formatting, currency conversion
```

All files in `_plugins/` are loaded — there's no need to register or list them anywhere.

---

## Watch mode

`miso run --watch` monitors `_plugins/` for changes alongside `content/`, `templates/`, and `css/`. Saving a plugin file triggers a full rebuild immediately.

---

## Twig extension reference

The full Twig extension API (filters, functions, tests, operators, token parsers) is documented at:
https://twig.symfony.com/doc/3.x/advanced.html
