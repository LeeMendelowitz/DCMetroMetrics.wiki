DC Metro Metrics is deployed on [Openshift](http://www.openshift.com), which runs [app.py](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/app.py) as it's main process. 

[app.py](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/app.py), runs different components of the application as geven [Greenlets](http://www.gevent.org/gevent.html):

* **Server**: This handles requests over HTTP to serve the [DC Metro Metrics](http://www.dcmetrometrics.com) website.

* **EscalatorApp**: This periodically downloads the list of escalator outages from the WMATA API, updates the database with escalators that have changed statuses, and tweets via [@MetroEscalators]
(http://www.twitter.com/MetroEscalators).

* **ElevatorApp**: This is like the escalator app, except for elevator outages. It tweets via [@MetroElevators](http://www.twitter.com/MetroElevators).

* **HotCarApp**: This searches Twitter for tweets about #wmata #hotcar's. If it finds a valid report, it stores the tweet in a database, extracts the hot car data, and generates a response tweet via [@MetroHotCars](http://www.twitter.com/MetroHotCars).

* **WebPageGeneratorApp**: This app periodically regenerates all of the webpages at [DC Metro Metrics](http://www.dcmetrometrics.com). Webpage updates are also triggered whenever an escalator or elevator changes status or a new hotcar is reported.