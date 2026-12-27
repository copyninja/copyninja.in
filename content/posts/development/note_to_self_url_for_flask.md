---
title: "Note to Self: How to use url_for in Flask application"
date: "2014-05-02T11:50:00+05:30"
slug: "using-url-for-in-flask"
categories: ["development"]
tags: ["python", "programming", "flask", "webapp", "notetoself"]
author: "copyninja"
summary: "Just a note to self on how to use url_for in Flask application and jinja2 template system."
---

<span class="title-ref">url_for</span> is normally used to avoid hard coding of URL in Flask based webapps. I've been using it in SILPA [port](https://github.com/Project-SILPA/Silpa-Flask) written using Flask by. But this was written long back and written as POC to show for Santhosh author of SILPA app which even managed to go into production :-). Recently I started organizing the code and started using <span class="title-ref">flask.Blueprint</span> which was previously written using <span class="title-ref">flask.views.MethodView</span> class and here I started facing problem with old templates. I'm just gonna explain what is the difference when using url_for with <span class="title-ref">MethodView</span> and <span class="title-ref">Blueprint</span>.

Lets have some sample code for <span class="title-ref">MethodView</span> first, this code is from <span class="title-ref">Flask</span> documentation.

``` python
from flask.views import MethodView

class UserAPI(MethodView):

   def get(self):
       users = User.query.all()
           ...

   def post(self):
       user = User.from_form_data(request.form)
           ...

app.add_url_rule('/users/', view_func=UserAPI.as_view('users'))
```

Here we have a view which is derived from <span class="title-ref">MethodView</span> which has logic on how to handle the requests. We use <span class="title-ref">add_url_rule</span> to register rule to handle <span class="title-ref">/users/</span> url end point and we pass the class as view function which is done by <span class="title-ref">as_view</span> class method and we can refer this method in our Jinja2 templates using name <span class="title-ref">users</span>. So a statement like

``` python
url_for('users')
```

in our templates will be converted to <span class="title-ref">/users/</span> URL when page is rendered to client by Flask.

Now when I replaced the <span class="title-ref">MethodView</span> in favor of <span class="title-ref">Blueprint</span> I started getting up <span class="title-ref">werkzeug.routing.BuildError</span> thrown on my face and I had no clue why!. Yeah I know I'm bad at reading documentation but even after reading documentation I was still thinking that

``` python
url_for('/')
```

should return me a proper URL and I was wondering why its failing. Finally after re-reading documentation for <span class="title-ref">url_for</span> it was becoming clear to me, <span class="title-ref">url_for</span> definition looks like below

``` python
flask.url_for(endpoint, **values)
```

Here <span class="title-ref">endpoint</span> is actually a function which is supposed to be serving the URL and <span class="title-ref">\*\*values</span> is the arguments for this function. The URL in question should be defined in python code using decorator. In my case following is the new function serving the web pages for SILPA.

``` python
bp = Blueprint('frontend', __name__)


@bp.route(_BASE_URL, defaults={'page': 'index.html'})
@bp.route(_BASE_URL + '<page>')
def serve_pages(page):
   if page == "index.html":
      return render_template('index.html', title='SILPA',
                               main_page=_BASE_URL,
                               modules=_modulename_to_display)
   elif page == "License":
      return render_template('license.html', title='SILPA License',
                                main_page=_BASE_URL,
                                modules=_modulename_to_display)
   elif page == "Credits":
           return render_template('credits.html', title='Credits',
                                main_page=_BASE_URL,
                                modules=_modulename_to_display)
   elif page == "Contact":
           return render_template('contact.html', title='Contact SILPA Team',
                                main_page=_BASE_URL,
                                modules=_modulename_to_display)
   else:
           # modules requested!.
           if page in _display_module_map:
               return render_template(_display_module_map[page] + '.html',
                                    title=page, main_page=_BASE_URL,
                                    modules=_modulename_to_display)
       else:
           # Did we encounter something which is not registered by us?
       return abort(404)
```

You can ignore function code but just note the decorators, here I'm registering the function <span class="title-ref">serve_pages</span> with <span class="title-ref">page</span> as argument for URL patterns <span class="title-ref">/</span> and <span class="title-ref">/\<page\></span>, <span class="title-ref">\_BASE_URL</span> here is mount point of application it can be just <span class="title-ref">/</span> or <span class="title-ref">/mountpoint</span> depending on that URL registered changes. Now I need to modify code for all <span class="title-ref">url_for</span> in my template to look like below

``` python
url_for('.serve_pages', page='/License') # for /License
url_for('.serve_pages') # which will turn in to /index.html
```

The <span class="title-ref">.</span> in front of function is for referring current Blueprint, in my case the Flask will consider it as <span class="title-ref">frontend.serve_pages</span> as function name and generates appropriate URL at run time.

So my fault was misunderstanding <span class="title-ref">endpoint</span> argument as URL endpoint but where as its actually function name supposed to serve the page. But when using MethodViews I can simply convert class to a function with my preferred name just like <span class="title-ref">UserAPI.as_view('/')</span> so <span class="title-ref">url_for('/')</span> just works.
