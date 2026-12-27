---
title: "Loading Python modules/plug-ins at runtime"
date: "2014-04-07T21:55:00+05:30"
slug: "dynamic-module-loading"
categories: ["development"]
tags: ["python", "modules", "import", "programming", "importlib"]
author: "copyninja"
summary: "Post describes about loading arbitrary python files or modules during runtime."
---

Some times it is desired to load arbitrary python files or pre- installed python modules during application run time.I had encountered 2 such usecases, one is in [SILPA application](http://silpa.org.in) and other is [dictionary-bot](https://github.com/copyninja/dictionary-bot) which I was refactoring recently.

# Case 1: Loading installed python module

In case of SILPA I need to load pre-installed modules and here is the [old code](https://github.com/Project-SILPA/Silpa-Flask/blob/master/core/modulehelper.py#L24) , that is a bit hacky code I copied from Active State Python recipies. I found a bit better way to do it using <span class="title-ref">importlib</span> module as shown below.

``` python
from __future__ import print_function
import sys
import importlib

def load_module(modulename):
    mod = None
    try:
        mod = importlib.import_module(modulename)
    except ImportError:
        print("Failed to load {module}".format(module=modulename),
             file=sys.stderr)
    return mod
```

Here <span class="title-ref">importlib</span> itself takes care of checking if modulename is already loaded by checking <span class="title-ref">sys.modules\[modulename\]</span>, if loaded it returns that value, otherwise it loads the module and sets it to <span class="title-ref">sys.modules\[modulename\]</span> before returning module itself.

# Case 2: Loading python files from arbitrary location

In case of dictionary bot my requirement was bit different, I had some python files lying around in a directory, which I wanted to plug into the bot during run time and use them depending on some conditions. So basic structure which I was looking was as follows.

<pre>
  pluginloader.py
  plugins
  |
  |__ aplugin.py
  |
  |__ bplugin.py
</pre>  

<span class="title-ref">pluginloader.py</span> is the file which needs to load python files under <span class="title-ref">plugins</span> directory. This was again done using <span class="title-ref">importlib</span> module as shown below.

``` python
import os
import sys
import re
import importlib

def load_plugins():
    pysearchre = re.compile('.py$', re.IGNORECASE)
    pluginfiles = filter(pysearchre.search,
                           os.listdir(os.path.join(os.path.dirname(__file__),
                                                 'plugins')))
    form_module = lambda fp: '.' + os.path.splitext(fp)[0]
    plugins = map(form_module, pluginfiles)
    # import parent module / namespace
    importlib.import_module('plugins')
    modules = []
    for plugin in plugins:
     if not plugin.startswith('__'):
         modules.append(importlib.import_module(plugin, package="plugins"))

    return modules
```

Above code first searches for all python file under specified directory and creates a relative module name from it. For eg. file <span class="title-ref">aplugin.py</span> will become <span class="title-ref">.aplugin</span>. Before loading modules itself we will load the parent module in our case <span class="title-ref">plugins</span>, this is because **relative imports in python expects parent module to be already loaded**. Finally for relative imports to work with <span class="title-ref">importlib.import_module</span> we need to specify parent module name in <span class="title-ref">package</span> argument. Note that we ignore files begining with *\_\_*, or specifically we don't want to import \_\_init\_\_.py, this will be done when we import parent module.

The above code was inspired from a [answer on StackOverflow](https://stackoverflow.com/a/3381582), which uses <span class="title-ref">imp</span> module, I avoided <span class="title-ref">imp</span> because its been deprecated from *Python 3.4* in favor of <span class="title-ref">importlib</span> module.
