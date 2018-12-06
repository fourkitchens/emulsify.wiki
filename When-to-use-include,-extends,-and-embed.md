## Using Components in Templates

Because Drupal 8 leverages Twig, we have multiple ways of passing components into templates, namely [`include`](https://twig.symfony.com/doc/2.x/tags/include.html), [`extends`](https://twig.symfony.com/doc/2.x/tags/extends.html) and [`embed`](https://twig.symfony.com/doc/2.x/tags/embed.html). Below we'll walk through usage of each. First we'll walk through include and embed using Emulsify's link component as an example.

```
{% set link_base_class = link_base_class|default('link') %}

<a
  {{ bem(link_base_class, (link_modifiers), link_blockname) }}
  {% for attribute,value in link_attributes %}
    {{ attribute }}="{{ value }}"
  {% endfor %}
  href="{{ link_url }}"
>
  {% block link_content %}
    {{ link_content }}
  {% endblock %}
</a>
```

### Twig Include `{% include "@atoms/path/to/file.twig" %}`

[`Include`](https://twig.symfony.com/doc/2.x/tags/include.html) is the simplest form of requiring one template in another. It allows you to pass the content of one template into another, replacing variables. See below for an example of including a link within a template.

```
{% include "@atoms/01-links/link/link.twig" with {
  link_content: "Click here to go to fourkitchens.com",
  link_url: "https://www.fourkitchens.com",
} %}
```

This will output: `<a class="link" href="https://www.fourkitchens.com">Click here to go to fourkitchens.com</a>`

See `templates/content/page-title.html.twig` for an example of `include` in Emulsify.

### Twig Embed `{% embed "@atoms/path/to/file.twig" %}{% endembed %}`

[`Embed`](https://twig.symfony.com/doc/2.x/tags/embed.html) is the most robust Twig statement for including content from another template. It allows you to include the content from another template, pass variables to that template, and replace Twig Blocks inside the embed statement. See below for an example using our link component:

```
{% embed "@atoms/01-links/link/link.twig" with {
  link_blockname: "image",
  link_url: "http://google.com",
} %}
  {% block link_content %}
    {% include "@atoms/04-images/00-image/_image.twig" with {
      "img_src": "http://placeimg.com/1200/800/tech",
    } %}
  {% endblock %}
{% endembed %}
```

This will output: 

```
<a class="image__link" href="http://google.com">
  <img class="img" src="http://placeimg.com/1200/800/tech">
</a>
```

As you can see `embed` gives us a lot of possibilities. We can include the link component, change variables within it and also replace Twig blocks within that. 

See `templates/content/node--article--teaser.html.twig` for an example of `embed` in Emulsify.

### Twig Extends `{% extends "@atoms/path/to/file.twig" %}`

Like `embed`, [`Extends`](https://twig.symfony.com/doc/2.x/tags/extends.html) allows you to include the contents of another template and replace Twig blocks. However, you cannot replace variables within the template you're including using `extends`. You also cannot have markup outside of your Twig blocks in a template that extends another whereas with `embed` you can have both.

See `components/_patterns/05-pages/_page.twig` for an example of `extends` in Emulsify.