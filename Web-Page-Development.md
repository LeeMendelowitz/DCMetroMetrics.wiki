The [WebPageGenerator](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/dcmetrometrics/web/WebPageGenerator.py) is responsible for periodically updating the webpages of [DC Metro Metrics](http://www.dcmetrometrics.com). The webpages are generated from [bottle templates](http://bottlepy.org/docs/dev/tutorial.html#templates), which are stored in the [wsgi/views](https://github.com/LeeMendelowitz/DCMetroMetrics/tree/master/wsgi/views) directory of the repository. Each webpage has a document in the MongoDB webpages collection. See the [database schema](Database-Schema) for more information.

## Webpages

Each webpage has three components:
* A document in the MongoDB webpages collection
* A page generator function defined in ```WebPageGenerator.py```
* A bottle template file defined in ```wsgi/views```.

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
    content = makePage('home')
    filename = 'home.html'
    writeContent(filename, content)
```
###### Bottle template
See [wsgi/view/home.tpl](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/wsgi/views/home.tpl)

### MongoDB document
Each webpage has a single entry in the webpages collection. These fields are required:
* **_id**: Automatically set by MongoDB when the document is added to the webpages collection.
* **class**: The class of the webpage. The "home" class comprises only the home page, but the "escalator" class comprises 588 webpages, one for each escalator.
* **forceUpdate**: A boolean flag which indicates whether the WebPageGenerator should regenerate this webpage in the next tick.
* **lastUpdateTime**: The last time the webpage was generated. Time is in UTC.

The webpage doc can contain additional fields, which depend on class. For example, documents for webpages of class "escalator" also have a field "escalator_id".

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

