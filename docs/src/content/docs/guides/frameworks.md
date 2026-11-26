---
title: 'Framework integrations'
titleAccent: 'integrations'
description: Use @samline/scroll-spy in React, Vue, Svelte, Astro, Shopify and WordPress, and keep it working with client-side navigation and page swaps.
locale: en
sidebar:
  group: guides
  order: 4
---

`scrollSpy` returns an object with `destroy()`, so it fits every framework's mount and unmount hooks. Call `refresh()` when the headings change.

## React

```jsx
import { scrollSpy } from '@samline/scroll-spy'
import { useEffect, useRef, useState } from 'react'

export function Toc({ headings }) {
  const nav = useRef(null)
  const [active, setActive] = useState(null)
  useEffect(() => {
    const spy = scrollSpy(nav.current, { onChange: ({ id }) => setActive(id) })
    return spy.destroy
  }, [headings])
  return (
    <nav ref={nav} aria-label="On this page">
      {headings.map(h => (
        <a key={h.id} href={`#${h.id}`}>
          {h.text}
        </a>
      ))}
    </nav>
  )
}
```

`aria-current` is set on the links directly; keep `active` in state only when something else needs it.

## Vue

```vue
<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import { scrollSpy } from '@samline/scroll-spy'

const nav = ref()
let spy
onMounted(() => (spy = scrollSpy(nav.value)))
onBeforeUnmount(() => spy?.destroy())
</script>
```

## Svelte

```svelte
<script>
  import { scrollSpy } from '@samline/scroll-spy'

  const spy = node => ({ destroy: scrollSpy(node).destroy })
</script>

<nav use:spy aria-label="On this page">…</nav>
```

## Astro, page swaps and AJAX

Mark the navigation with `data-scroll-spy` and call `autoScrollSpy()` once. It watches the document, so navigations added by Swup, Astro view transitions or AJAX are picked up and removed ones are released. The CDN script does the same.

```astro
<nav data-scroll-spy aria-label="On this page">
  {headings.map(h => (
    <a href={`#${h.slug}`}>{h.text}</a>
  ))}
</nav>

<script>
  import { autoScrollSpy } from '@samline/scroll-spy'

  autoScrollSpy()
</script>
```

Server rendering is safe: on the server `scrollSpy` returns an inert object, and the links work as plain anchors until the script runs.

## Shopify

Load the pinned classic script once from theme assets. Copy the `dist/browser/scroll-spy.global.js` to `assets/scroll-spy.global.js` from the matching published release (`@samline/scroll-spy@1.0.1`), then include it once in `layout/theme.liquid` before `</body>`:

```liquid
{{ 'scroll-spy.global.js' | asset_url | script_tag }}
```

Mark up any section with the `data-scroll-spy*` attributes; the script defines `window.ScrollSpy`. A deferred `<script src="{{ 'scroll-spy.global.js' | asset_url }}" defer></script>` works the same.

```liquid
<nav data-scroll-spy aria-label="On this page">
  <a href="#shipping">Shipping</a>
  <a href="#returns">Returns</a>
</nav>
```

The script starts `autoScrollSpy()` on load and keeps watching the document, so a navigation inside a section the theme editor adds is tracked and one in a section it removes is released: you do not need `shopify:section:load` or `shopify:section:unload` handlers. To start it with your own options, load the script with a raw tag that has `data-manual` (`script_tag` cannot add attributes) and call `ScrollSpy.auto(options)`; `ScrollSpy.controller.destroy()` releases everything it started:

```liquid
<script src="{{ 'scroll-spy.global.js' | asset_url }}" data-manual defer></script>
```

See [Shopify's section events](https://shopify.dev/docs/storefronts/themes/best-practices/editor/integrate-sections-and-blocks).

## WordPress

Enqueue the pinned script from your theme or plugin, copied from the matching published release (`@samline/scroll-spy@1.0.1`), in the `wp_enqueue_scripts` hook. The `strategy` argument needs WordPress 6.3 or later.

```php
add_action('wp_enqueue_scripts', function () {
  wp_enqueue_script('scroll-spy', plugins_url('assets/scroll-spy.global.js', __FILE__), [], '1.0.1', [
    'in_footer' => true,
    'strategy' => 'defer',
  ]);
});
```

The script watches every `[data-scroll-spy]` navigation on load and as navigations are added, so the markup can live in a block, a template or a shortcode output. To use your own options, add `data-manual` to the script tag with the `script_loader_tag` filter and call `ScrollSpy.auto(options)`:

```php
add_filter('script_loader_tag', fn($tag, $handle) => $handle === 'scroll-spy' ? str_replace(' src=', ' data-manual src=', $tag) : $tag, 10, 2);
```

See [wp_enqueue_script](https://developer.wordpress.org/reference/functions/wp_enqueue_script/).
