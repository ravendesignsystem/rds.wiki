Documenting the docs.

## Permalinks for blocks and component docs

Use the include below to guarantee links to a block or component's documentation never break.

### Linking to component docs

Easily include links to a component's documentation page with the following snippet:

```twig
{%include "link" with {'component': 'Badge'} %}
```

The above snippet will compile to:

```html
<a href="/docs/dev/components/badge/">Badge</a>
```

**Note:** you should use title case for two word component names and include spaces for both blocks and components. For example: 

```twig
{%include "link" with {'component': 'Menu Popup'} %}
```

### Linking to block docs

Easily include links to a block's documentation page with the following snippet:

```twig
{%include "link" with {'block': 'Banner'} %}
```

The above snippet will compile to:

```html
<a href="/docs/dev/blocks/header/banner/">Banner block</a>
```

**Note**: the include use the `site.url` variable for the root so your links will work in prod and dev.

#### Example:

The markdown below, with the twig include:

```twig
View the full documentation for the {%include "link" with {'block': 'Banner'}%}
```

..turns into:

View the full documentation for the [Banner Block](/docs/dev/blocks/header/banner/).

---

**Note** the word `Block` gets appended to the end.


**IMPORTANT not all blocks will work just yet**! The include file doesn't have all the blocks yet. If you find one that does not work, you can add it to the file `link.twig` found in `src/layouts`.