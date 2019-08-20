## Linking to blocks and components docs

### Linking to component docs

Easily include links to a component's documentation page with the following snippet:

```twig
{%include "link" with {'component': 'Badge'} %}
```

The above snippet will compile to:

```html
<a href="/docs/dev/components/badge/">Badge</a>
```

**Note:** for now do not include spaces. 

```twig
{%include "link" with {'component': 'MenuPopup'} %}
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

#### Example:

The markdown below with the twig include:

```markdown
For more information, view the full documentation for the{%include "link" with {'block': 'Banner'} %}
```

..turns into:

For more information, view the full documentation for the [Banner Block](/docs/dev/blocks/header/banner/).