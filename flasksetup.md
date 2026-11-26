# How to setup Flask 

**All the hyperlinks: **[Python](SettingUpVSCode.md), [HTML](html.md), [CSS](css.md)


### Starting Your IDE:
1. Open VSCode from the start menu
    * do this by pressing the windows key and searching for VSCode


2. Make a folder for your project by going into file explorer, then go into your one drive and create a folder called whatever you want to call it. "create new folder"

3. Once created go into VSCode and click the file button, select your file from the popup.

3. Right click the folder in VSCode and select "create new file". Name this file `app.py`
    * this will be your file from which you start the web server from using flask
##
### Importing Flask:
1. Inside of the terminal you want to do `pip install flask`.

2. After it has confirmed the installation, At the top of `app.py`
you want to import flask by using `from flask import flask` and then importing views by doing `from views import views`.

3. You now want to acctually start the `app.py` process. put `app = Flask(__name__)` and `app.secret_key = 'AA223A'`. Then you want to setup the blueprints for the views file by doing `app.register_blueprint(views, url_prefix='/')`. And finally you want to initalise the `app.py` file by doing `if __name__ == '__main__':
    app.run(debug=True, port=6200)`. Make sure you have an indent after the colon. The end result should look like this:
 ```python
    from flask import Flask
from views import views

app = Flask(__name__)
app.secret_key = 'AA223A'

app.register_blueprint(views, url_prefix='/')

if __name__ == '__main__':
    app.run(debug=True, port=6200)
```


4. That is your `app.py` done for now.
##

### Setting Up Your `views.py` File

1. You need to create another python file called `views.py`
    *Do this the same way you created the `app.py` file.
2. Go into your `views.py` file and import the same packages as before `from flask import Flask, render_template,session, Blueprint, redirect, url_for, request`


3. After importing these you will need to create your first route for the webpage. We are going to call this route home. You also need to use this line of code to establish the blueprints you will use `views = Blueprint('views', __name__)`

4. Start by creating some space between the imports and you new line (4-5 lines). Then type `@views.route('/')` This establishes the webpage.

5. Now we need to define it and make it a template so we can put information on it. we do this by putting `def home():` below your previous line. then below this line we put `return render_template('index.html')`

6. This is the first route that will act as your homepage your `views.py` file should now look like this:
```python
from flask import Flask, render_template, session

views = Blueprint('views', __name__)

@views.route('/')
def home():
    return render_template('index.html', username=session['username'])
```
##

## This is the basic start to your webpage. Anything further goes into more detail about further creating and advancing features of your website.

[Start Your HTML Before Continuing Further](html.md)
[Setting up Jinja in your project](Jinja.md)