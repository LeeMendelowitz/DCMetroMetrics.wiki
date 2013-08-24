* [Overview](Web-Page-Development#overview)
* [Adding a New Webpage](Web-Page-Development#adding-a-new-webpage)
* [Development Workflow](Web-Page-Development#development-workflow)

## Overview

Each webpage in DC Metro Metrics typically has these three pieces:
* A document in the MongoDB webpages collection.
* A page generator function responsible for generating the web page content.
* A bottle template file for generating HTML content. A bottle template file is written in HTML with embedded python code, which is then compiled into HTML.

For example, the home page has these definitions:

###### MongoDB document
```python
{u'_id': ObjectId('51d11c9a154f4b2c54b3a30c'),
 u'class': u'home',
 u'forceUpdate': False,
 u'lastUpdateTime': datetime.datetime(2013, 8, 22, 19, 12, 25, 612000)}
```
###### Page generator
```python
def genHomePage(doc, dbg):
    content = makePage('home') # this uses the bottle template file wsgi/view/home.tpl
    filename = 'home.html'
    writeContent(filename, content)
```
###### Bottle template
The bottle template file mixes HTML and Python code for generating HTML content.
See [wsgi/view/home.tpl](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/wsgi/views/home.tpl)

### MongoDB document
Each webpage has a single entry in the webpages collection. These fields are required:
* **_id**: Automatically set by MongoDB when the document is added to the webpages collection.
* **class**: The class of the webpage. The "home" class comprises only the home page, but the "escalator" class comprises 588 webpages, one for each escalator.
* **forceUpdate**: A boolean flag which indicates whether the WebPageGenerator should regenerate this webpage in the next tick.
* **lastUpdateTime**: The last time the webpage was generated. Time is in UTC.

The webpage doc can contain additional fields, which depend on the webpage's class. For example, documents for webpages of class "escalator" also have a field "escalator_id".

See the [database schema](Database-Schema) webpages collection for additional information.

### Page generators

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

The call to ```makePage('home')``` uses the [home.tpl](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/wsgi/views/escalator.tpl#L13) bottle template in the wsgi/views directory to generate the page content, which is then written to the ```$OPENSHIFT_DATA_DIR/webpages/home.html``` file.

The ``makePage`` function also takes optional keyword arguments, which are then passed into the bottle template. For example, the escalator page generator uses this call to set variables which are used in the template:

```python
content = makePage('elevator', unitId = escUnitShort, escData=escData, statuses=statuses, escSummary=escSummary)
```

The ```unitId``` is used in an HTML header defined in the [escalator.tpl](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/wsgi/views/escalator.tpl#L13) bottle template.

## Adding a new webpage

To add a new webpage to the site:

1. Update the initDB function in [WebPageGenerator.py](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/dcmetrometrics/web/WebPageGenerator.py) to initialize the database with a new entry for the webpage.
2. Create a bottle template file in [wsgi/views](https://github.com/LeeMendelowitz/DCMetroMetrics/tree/master/wsgi/views).
3. Write a page generator function in [WebPageGenerator.py](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/dcmetrometrics/web/WebPageGenerator.py).
4. Add the page generator function to the classToPageGenerator dict defined in [WebPageGenerator.py](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/dcmetrometrics/web/WebPageGenerator.py).
5. Add a route to the [server.py](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/dcmetrometrics/web/server.py) file in order to bind an http address to the static html file.

## Development Workflow

This is my development workflow.

1. Open ipython in the DCMetroMetrics directory
```bash
cd DCMetroMetrics
ipython
```

2. In ipython, setup the testing environment and import the WebPageGenerator module.
```python
import test.setup
# Get a handle to the MongoDB database
from dcmetrometrics.common import dbGlobals
dbg = dbGlobals.DBGlobals()
db = dbg.getDB()
from dcmetrometrics.web import WebPageGenerator
```

3. Make any changes to the WebPageGenerator module, bottle templates, or server module.

4. Reload with WebPageGenerator module and generate your new or updated page:
```python
reload(WebPageGenerator) # Reload the module code
WebPageGenerator.reload() # Reload any updated bottle templates.
doc = ... # Populate doc as necessary
WebPageGenerator.updatePage(doc, dbg) # Generate the page
```

5. In another terminal, start the web server.
```bash
python serverApp
```

6. Visit the [http://localhost:8080](http://localhost:8080) to observe your changes.

7. Repeat steps 3-6 as necessary. Note: If you change the server.py file, you will need to restart the web server.
