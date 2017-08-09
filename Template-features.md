This is an accounting of variation among template formats and languages for each lowest common denominator feature.

Feature | [Nunjucks] | [Jinja] | [Django] | [Liquid] | [Mustache] | [ERB]
:------ | :--------- | :------ | :------- | :------- | :--------- | :----
**Variables** |
symbol | `{{ x }}` | _same_ | _same_ | _same_ | `{{{x}}}`<sup><a href="#mustache-variables">1</a></sup> | `<%= x %>`
nested | `{{ x.y[0] }}` | _same_ | _same_ | _same_ | `{{{x.y[0]}}}`<sup><a href="#mustache-variables">1</a></sup> | `<%= x.y[0] %>`
**Logic** |
if | `{% if x %}` | _same_ | _same_ | _same_ | `{{#x}}` | `<% if x %>`
elseif | `{% elsif y %}` | `{% elif y %}` | _same_ | `{% elif y %}` | `{{^x}}{{#y}}{{/y}}{{/x}}` | `<% elsif y %>`
else | `{% else %}` | _same_ | _same_ | _same_ | `{{^x}}{{/x}}` | `<% else %>` 
/if | `{% endif %}` | _same_ | _same_ | _same_ | `{{/x}}` | `<% end %>`
unless | `{% unless x %}` | _same_ | `{% if not x %}` | _same_ | `{{^x}}` | `<% unless x %>`
/unless | `{% endunless %}` | _same_ | `{% endif %}` | _same_ | `{{/x}}`  | `<% end %>`
**Partials** |
include | `{% include 'x.html' %}` | _same_ | _same_ | `{% include x.html %}` | `{{> x}}` | ❓❓❓

### Notes
1. <a name="mustache-variables" href="https://mustache.github.io/mustache.5.html#Variables">Mustache variables</a> in the `{{x}}` form are **HTML-escaped**, as opposed to `{{{x}}}`.

[Nunjucks]: https://mozilla.github.io/nunjucks/
[Django]: https://docs.djangoproject.com/en/1.10/ref/templates/language/
[Jinja]: http://jinja.pocoo.org/docs/dev/templates/
[ERB]: https://docs.puppet.com/puppet/latest/reference/lang_template_erb.html
[EJS]: http://www.embeddedjs.com/
[Liquid]: https://shopify.github.io/liquid/
[Mustache]: https://mustache.github.io/
[PHP]: http://php.net/