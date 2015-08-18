##Layoout
By default, there are two layouts of the template there one column layout and two column layout. To use the layout, we can extend as follows:
###One Column Layout
```
{% extends "RofilTemplateMasterBundle:Theme:one-column.html.twig" %}
{% block "content" %}
    ...
    // The content goes here

{% endblock %}
```
###Two Column Layout
```
{% extends "RofilTemplateMasterBundle:Theme:two-column.html.twig" %}
{% block "content" %}
    ...
    // The content goes here

{% endblock %}

{% block "sidebar" %}
    ...
    // The Sidebar goes here

{% endblock %}
```