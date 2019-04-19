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

##dd