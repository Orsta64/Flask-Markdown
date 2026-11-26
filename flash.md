# Flash Messages in Jinja

Flash messages are bits of text that "flash" when prompted to by the system. If you fail or successfully login. etc.

### Importing Flash

1. Import flash by doing `from flask import flask,flash` if you have other things like render_template just add the comma and then flash
    * a session is needed for flash messages to work i.e the secret key is needed

2. You then need to create the flash message `flash("Invalid username or password!", "error")`

3. Add the css:
```CSS
.alert {
    padding: 12px 20px;
    margin: 10px 0;
    border-radius: 5px;
}

.alert-success {
    background-color: #d4edda;
    color: #155724;
}

.alert-error {
    background-color: #f8d7da;
    color: #721c24;
}

.alert-warning {
    background-color: #fff3cd;
    color: #856404;
}

.alert-info {
    background-color: #d1ecf1;
    color: #0c5460;
}
```
bare in mind you need to add the html and name it alert like this:
```HTML
<div class="alert alert-success">
    Login successful!
</div>
```