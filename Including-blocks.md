# Including blocks from .md pages

## textimg block

```
{%include 'inc' with {'macro': 'textimg', 
    'color': 'grey',
    'title': 'Raven Design System',
    'img': { 
        'url': 'https://via.placeholder.com/640x480', 
        'alt': 'Search engine'
    },
    'content': '<p>RDS, Carleton University\’s design system, is a living digital organism uniting campus wide teams around a common visual language. <a href="#">Learn more…</a></p>'
    } %}
```

**Note:** the content var should be written in HTML.