# Setting Up Jinja For Your Project

### The Base File
1. When setting up Jinja its good practice to have a Base file to have everything in one place. You can inherit code from this file like favicons and logo's. 
2. create a directory called Templates and add a file called `base.html`. Set it up as a normal HTML file by using the `!` and enter method.
3. In the `<head>` section between the `<title>` tags put `{% block title %}` and `{% endblock%}`. 
4. Between the `<body>` tags put `{% block content %}` and `{% endblock %}`
5. It should look like the following code:
```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{%block title%}Document{%endblock%}</title>
</head>
<body>

<h1>Welcome To My Webpage</h1>


    {%block content%} 
<!-- Put content here that you want to spread across different pages -->
    {%endblock%}
</body>
</html>

```
Any content you want spread across different pages you need to put inside of the blocks otherwise it wont appear.

### Index and other files
For creating other HTML files and linking them to the `base.html` file. You want to normally make a HTML file but create it blank with nothing inside. Follow the steps to Inherit from the `base.html` file.

1. At the top of your HTML file add:
```HTML
{% extends "base.html" %} <!--inheriting from base.html -->
{% block title %}The Home page{% endblock%}

{% block content %}

{%endblock%}
```
This allows you to inherit all the information from your `base.html` file. If you dont want anything from your `base.html` file. Then skip this.
If you want your own title for the page you still need to add `<title>` tags and `<h1>` tags etc

### How to import python into your HTML files
For importing python into your HTML files. You can add the `{%  %}` syntax.
For example if you want to add a for loop you would do:
```python 
  {% for i in best_movies %} #starting the for loop
    <li>{{i}}</li> 
    {% endfor %} #ending the for loop
```
The `<li>` is for puttng the content in a list.
This also goes for If statements and while loops. And you need to close them with the `<___end>` tags

if you want to import a variable into python. You need to first have a variable like `name = oliver`. you Then use the `{{}}` syntax to import it into a HTML file and display it. This would look like:
```html
<p> Hello {{name}}! <p> <!-- make sure name is defined somewhere else -->
```
this would show on the page as `"Hello Oliver"`
[Python](SettingUpVSCode.md), [HTML](html.md), [CSS](css.md) 