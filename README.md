# astro-font-multi-preload

Minimal reproduction for an `<Font>` head-ordering bug in Astro 6.3.2.

## The bug

With ≥2 fonts configured, `<Font>` emits `<style>` and `<link rel="preload">`
per font, producing `style, preload, style, preload` in `<head>`. capo.js
classifies this as an ordering violation (`SYNC_STYLES` bucket 7 elements
appearing after `PRELOAD` bucket 8 elements). With one font, the order is
capo-compliant; with multiple fonts, it isn't.

## Reproduce

```bash
pnpm install
pnpm build
cat dist/index.html | grep -oE '(<style>@font-face[^<]*|<link rel="preload"[^>]*>)' | head
```

## Expected output

All `<style>` blocks grouped before all `<link rel="preload">`:

```html
<style>/* @font-face Inter */</style>
<style>/* @font-face Roboto */</style>
<link rel="preload" as="font" href="...inter..." crossorigin />
<link rel="preload" as="font" href="...roboto..." crossorigin />
```

## Actual output

`<style>` and `<link rel="preload">` interleaved per font:

```html
<style>/* @font-face Inter */</style>
<link rel="preload" as="font" href="...inter..." crossorigin />
<style>/* @font-face Roboto */</style>
<link rel="preload" as="font" href="...roboto..." crossorigin />
```

## Linked issue

https://github.com/withastro/astro/issues/16733

## Versions

```
Astro                    v6.3.2
Vite                     v7.3.3
Node                     v24.15.0
System                   Linux (x64)
Package Manager          pnpm v10.33.2
Output                   static
Adapter                  none
Integrations             none
```
