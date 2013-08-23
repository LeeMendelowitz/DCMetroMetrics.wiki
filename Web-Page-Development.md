The [WebPageGenerator](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/dcmetrometrics/web/WebPageGenerator.py) is responsible for periodically updating the webpages of [DC Metro Metrics](http://www.dcmetrometrics.com). The webpages are generated from [bottle templates](http://bottlepy.org/docs/dev/tutorial.html#templates), which are stored in the [wsgi/views](https://github.com/LeeMendelowitz/DCMetroMetrics/tree/master/wsgi/views) directory of the repository. Each webpage has a document in the MongoDB webpages collection. See the [database scheme](Database-Schema) for more information.


***
### Page Generator's

Each webpage class has it's own page generator function. All page generator functions take two arguments:
    * ```doc```: The document from the MongoDB webpages collection for the page to be updated.
    * ```dbg```: A DBGlobals instance for providing access to the MongoDB database and other global variables 
computer from the database.

This is the page generator function for the home page:

```python
def genHomePage(doc, dbg):
    content = makePage('home')
    filename = 'home.html'
    writeContent(filename, content)
```

The call to ```makePage('home')``` uses the home.tpl template in the wsgi/views directory to generate the page content, which is then written to the $OPENSHIFT_DATA_DIR/webpages/home.html file.

