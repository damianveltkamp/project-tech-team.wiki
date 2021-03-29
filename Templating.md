## Nunjucks

### Data tonen

Wanneer je een variable wilt renderen kan je dat op de volgende manier doen.

Voorbeeld:

```njk
<h1>{{ title }}</h1>
```

### Loops

Wanneer je stukken html wilt renderen voor elk item in een array kan je dat doen met een for loop.
Voorbeeld:

```njk
{% for item in items %}
  {{ item.title }}
{% endfor %}
```

### Macro

Wanneer je een stuk code wilt opdelen in een apart component en hier data aan wilt meegeven kan je dat doen door het
maken van een macro. In onderstaande macro wordt de meegegeven data in het data object opgeslagen.
Voorbeeld maken macro:

```njk
{% macro macroName(data) %}
<section>
  <h2>{{data.title}}</h2>
  <p>{{data.description}}</p>
</section>
{% endmacro %}
```

Voorbeeld aanspreken macro

```njk
{% from "overview-card.html" import overviewCard %}

{{ overviewCard({
  titles: 'item1',
  description: 'super tof'
}) }}
```

### If statements

Wanneer je conditioneel html wilt renderen kan je dat doen met if statements.

Voorbeeld:

```njk
{% if variable %}
  Render this when true
{% else %}
  Render this when false
{% endif %}
```

### Include

Wanneer je blokken html wilt inladen, bijvoorbeeld een standaard footer en header kan je dat op de volgende manier doen.

Voorbeeld:

```njk
{% include 'header.html' %}
<main>
  Content hier
</main>
{% include 'header.html' %}
```
