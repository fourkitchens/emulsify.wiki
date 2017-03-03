Some people were asking about whether we supported adding data attributes. At the moment we don't.

We have the logic in for BEM style class names, but that doesn't allow them to add something like `target="_blank"` or `foo="bar"` or for the _**very**_ rare occasion we need to add an id `id="jump-link-destination"`.

It's actually pretty easy to get it to work so that we can create them on the fly just like class names, and will soon be added to the link component (if not already). But here's the code that you can use to add it to any code you want.

## The Code
`{% for attribute,value in pattern_attributes %}{{ attribute }}="{{ value }}"{% endfor %}`

## Usage
And here's how we use it in the link pattern:
`<a class="link{% for modifier in link_modifiers %} link--{{ modifier }}{% endfor %}{% if link_blockname %} {{ link_blockname }}__link{% endif %}" {% for attribute,value in link_attributes %}{{ attribute }}="{{ value }}"{% endfor %} href="{{ link_url }}">{% block link_content %}{{ link_content }}{% endblock %}</a>`

And then in the yml file:
```
link_url:
  https://www.fourkitchens.com
link_content:
  Four Kitchens
link_attributes:
  test:
    awesome
  id:
    element-id
  target:
    _blank

```

And that outputs a link like this:
```
<a class="link" test="awesome" id="element-id" target="_blank" href="https://www.fourkitchens.com">Four Kitchens</a>
```