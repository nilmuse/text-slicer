# text-slicer

Split plain text into word and grapheme `<span>` elements for animation and styling.

[![npm](https://img.shields.io/npm/v/text-slicer.svg?colorB=brightgreen)](https://www.npmjs.com/package/text-slicer)
[![NPM Downloads](https://img.shields.io/npm/dm/text-slicer.svg?style=flat)](https://www.npmjs.com/package/text-slicer)

[Demo](https://codepen.io/ux-ui/full/vYMoGoG)

## Installation

```bash
npm install text-slicer
```

## Quick start

In a browser app with a bundler, add this element to the page:

```html
<p class="text-slicer">Hello world</p>
```

Once the element is in the DOM, run this TypeScript code, for example in your app's entry module:

```ts
import { TextSlicer } from 'text-slicer';

const textSlicer = new TextSlicer({
  container: '.text-slicer',
  splitMode: 'both',
  cssVariables: true,
});

textSlicer.init();
```

This creates `.ts-word` wrappers containing `.ts-char` spans. The `cssVariables` option adds indexes for CSS effects, such as the animation in [Styling](#styling). TextSlicer does not include a stylesheet.

Before removing or replacing the element, call `textSlicer.destroy()` to restore its plain text and clean up.

## API

```ts
import { TextSlicer, CLASSNAMES } from 'text-slicer';
```

- `TextSlicer` — the main class.
- `CLASSNAMES` — class map for `word`, `char`, and `whitespace`.
- Types: `SplitMode`, `TextSlicerOptions`, `TextSlicerMetrics`, `TextSlicerCallbacks`.

Constructor: `new TextSlicer(options?, callbacks?)`.

### Options

| Option | Type | Default | Description |
|:--|:--|:--:|:--|
| `container` | `HTMLElement \| string` | `undefined` | Target element or selector. Each instance resolves and manages a single element at construction time. If no element is found, rendering methods do nothing. |
| `splitMode` | `'words' \| 'chars' \| 'both'` | `'both'` | Split into words, graphemes, or both. |
| `cssVariables` | `boolean` | `false` | Sets `--word-index` / `--char-index` on generated spans and `--word-total` / `--char-total` on the container. |
| `dataAttributes` | `boolean` | `false` | Adds `data-word` and `data-char` attributes. |
| `keepWhitespaceNodes` | `boolean` | `true` | When `false`, whitespace stays visible as text nodes instead of `.ts-whitespace` spans in character-based modes. |
| `containerHeightVar` | `boolean` | `false` | Sets `--container-height` from `ResizeObserver` measurements when available. |
| `locale` | `string \| string[]` | `undefined` | Locale passed to `Intl.Segmenter`. If omitted, the runtime's default locale is used. |

### Callbacks

| Callback | Arguments | Description |
|:--|:--|:--|
| `onAfterRender` | `TextSlicerMetrics` | Called after rendering with `wordTotal`, `charTotal`, and `renderedAt`. |

`charTotal` counts non-whitespace grapheme clusters (code points when using the fallback), not UTF-16 code units. In `chars` and `both` modes it matches rendered `.ts-char` spans. In `words` mode, metrics are still calculated from the original plain text, even though no character spans are created.

Pass callbacks as the constructor's second argument. To log render metrics and add data attributes, replace the Quick start initialization with:

```ts
const textSlicer = new TextSlicer(
  { container: '.text-slicer', dataAttributes: true },
  { onAfterRender: (metrics) => console.log(metrics) },
);

textSlicer.init();
```

### Methods

| Method | Description |
|:--|:--|
| `init()` | Render the current text and mark the instance as mounted. |
| `reinit(newText?, options?)` | Re-render, optionally replacing the plain text or updating options. The container cannot be changed. |
| `clear()` | Remove rendered children and restore library-owned accessibility attributes. Use `destroy()` for full cleanup. |
| `split()` | Render the current text again. |
| `destroy()` | Disconnect observers, restore library-owned styles and attributes, remove generated spans, and put the original plain text back. |
| `updateOptions(options)` | Update options and re-render if the instance is mounted. The container cannot be changed; `undefined` option values keep the current setting. |
| `lockHeight()` | Lock the container height to its measured value if it is greater than zero. |
| `unlockHeight()` | Restore the previous inline `height`. |
| `metrics` | Read metrics computed from the stored plain text. `renderedAt` is the timestamp when the metrics are read. |

## Splitting behavior

With `Intl.Segmenter` available:

- `words`: word-like segments become `.ts-word`; punctuation stays visible but is not counted as a word.
- `chars`: non-whitespace grapheme clusters become `.ts-char`.
- `both`: word-like segments become `.ts-word`, and every non-whitespace grapheme, including punctuation, becomes `.ts-char`.

Word-like segments come from `Intl.Segmenter` with `granularity: 'word'`. Whitespace stays visible as `.ts-whitespace` spans, or as plain text nodes when `keepWhitespaceNodes: false` is used in character-based modes.

## Accessibility

Generated spans are marked `aria-hidden="true"`.

If the container has neither `aria-label` nor `aria-labelledby`, TextSlicer adds a managed `aria-label` containing the original plain text and restores the attribute's previous state on cleanup.

TextSlicer leaves an existing `aria-label` or `aria-labelledby` alone. Keep your custom accessible label in sync when calling `reinit()` with new text.

## Multiple elements

To split text in several matching elements, replace the single-instance setup from Quick start with the code below. Use the same import and run the code after the elements are in the DOM:

```ts
const textSlicers = Array.from(
  document.querySelectorAll<HTMLElement>('.text-slicer'),
  (container) => {
    const slicer = new TextSlicer({ container });
    slicer.init();
    return slicer;
  },
);

function destroyTextSlicers() {
  textSlicers.forEach((slicer) => slicer.destroy());
}
```

Call `destroyTextSlicers()` before replacing the section or cleaning up the page during navigation.

## Framework integration

Call `init()` only after the element is in the browser DOM. Call `destroy()` before unmounting or replacing the element.

### React and Next.js

In Next.js, use a client component:

```tsx
'use client';

import { useEffect, useRef } from 'react';
import { TextSlicer } from 'text-slicer';

export function AnimatedHeading() {
  const ref = useRef<HTMLHeadingElement>(null);

  useEffect(() => {
    if (!ref.current) return;

    const slicer = new TextSlicer({
      container: ref.current,
      splitMode: 'chars',
      cssVariables: true,
    });

    slicer.init();
    return () => slicer.destroy();
  }, []);

  return <h2 ref={ref}>Hello world</h2>;
}
```

### Vue

```vue
<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue';
import { TextSlicer } from 'text-slicer';

const el = ref<HTMLHeadingElement | null>(null);
let slicer: TextSlicer | undefined;

onMounted(() => {
  if (!el.value) return;
  slicer = new TextSlicer({ container: el.value });
  slicer.init();
});

onBeforeUnmount(() => slicer?.destroy());
</script>

<template>
  <h2 ref="el">Hello world</h2>
</template>
```

### Svelte

```svelte
<script lang="ts">
import { onMount } from 'svelte';
import { TextSlicer } from 'text-slicer';

let node: HTMLHeadingElement;

onMount(() => {
  const slicer = new TextSlicer({ container: node });
  slicer.init();

  return () => slicer.destroy();
});
</script>

<h2 bind:this={node}>Hello world</h2>
```

## Styling

Exported `CLASSNAMES`:

- `ts-word` — word wrapper.
- `ts-char` — character span.
- `ts-whitespace` — whitespace span.

When `cssVariables: true`, `--word-total` and `--char-total` are set on the container. `--word-index` is set on `.ts-word` spans, and `--char-index` is set on non-whitespace `.ts-char` spans.

`--container-height` is based on `ResizeObserver` measurements when `containerHeightVar: true` and the platform API is available.

With the Quick start options (`cssVariables: true` and `splitMode: 'both'`), add this CSS to stagger the character reveal:

```css
.ts-char {
  display: inline-block;
  opacity: 0;
  transform: translateY(0.5em);
  animation: char-in 0.4s ease forwards;
  animation-delay: calc(var(--char-index) * 40ms);
}

@keyframes char-in {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

## Limitations and browser support

- Plain text only: nested markup is not preserved. `destroy()` restores `textContent`, not the original child nodes. After `reinit(newText)`, cleanup restores that new text.
- Best suited to short headings, labels, and other text to be animated. Long text can create a lot of DOM nodes.
- `split()` and a mounted `updateOptions()` rebuild the generated content.
- Create the instance after its element is in the DOM. In SSR frameworks, initialize it after mount in the browser.

`Intl.Segmenter` is required for correct word and grapheme splitting. Without it, TextSlicer splits words at whitespace, leaving punctuation attached to tokens, and splits characters into Unicode code points. This can produce incorrect word boundaries and split emoji sequences or other multi-code-point grapheme clusters.

`containerHeightVar` is a no-op when `ResizeObserver` is unavailable.

## License

[MIT](./LICENSE)
