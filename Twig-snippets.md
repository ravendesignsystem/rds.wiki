## Old way to include blocks

```// in twig block
{% if 'open' in content %}
<div class="u-block u-block--s">
    <div class="b-content">
{% endif %}

//in md file
{%include "login/login" with {'content': 'closeopen'}%}
```

## Not the preferred way to include a macro in an MD file

```{% set settings = {color: 'black'} %}
{% set fields = {
    title: 'Raven Design System',
    img: {
            alt: "",
            url: ""
    },
    content: '<p>RDS, Carleton University\’s design system, is a living digital organism uniting campus wide teams around a common visual language. 
              <a href="#">Learn more…</a></p>'
    } 
%}
{% set docs = {modifier: 'b-docs-textimg'} %}
{{ hero.textimg(settings, fields, docs) }}
```

Data

```twig
{% from "textimg/textimg.twig" import textimg %}
{{ textimg (
    {
        blockColor: "grey"
    },
    {
        heading: "Raven Design System",
        img: {
                alt: "Provide good alt text.",
                url: "https://via.placeholder.com/640x480"
        },
        content: "<p>RDS, Carleton University’s design system, is a living digital organism uniting campus wide teams around a common visual language. more…</p>
                    <p>RDS, Carleton University’s design system, is a living digital organism uniting campus wide teams around a common visual language. more…</p>"
    },
    {
        content: content
    }
) }}
```