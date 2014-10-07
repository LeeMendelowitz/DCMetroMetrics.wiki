# THIS PAGE IS DEPRECATED

[DC Metro Metrics](http://www.dcmetrometrics.com) is deployed as a web application on [Openshift](http://www.openshift.com).
Follow these steps to install DC Metro Metrics locally.

### Download the source code

```bash
git clone https://github.com/LeeMendelowitz/DCMetroMetrics.git
cd DCMetroMetrics
```

### Install libevent

The gevent python package requires the [libevent](http://libevent.org/) library to compile. Install libevent via a package manager or by compiling from source.

###### Mac OS X

With Homebrew:

```bash
brew update
brew install libevent
```

With MacPorts:
```bash
sudo port install libevent
```

###### Debian Linux
```bash
sudo apt-get install libevent-dev
```

### Install MongoDB

DC Metro Metrics uses MongoDB as its database. Instructions on installing MongoDB can be found [here](http://docs.mongodb.org/manual/installation/).

###### Mac OS X

With Homebrew:

```bash
brew update
brew install mongodb
```

With MacPorts:
```bash
sudo port install mongodb
```

###### Debian Linux
```bash
sudo apt-get install mongodb
```

### Install Python dependencies

The package dependencies are listed in the [setup.py](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/setup.py#L11). 

You can install these dependencies in one shot:

```bash
sudo python setup.py install
```

### Import Data

You can download the latest DC Metro Metrics data by running this utility script.
This requires that an instance of [mongod](http://docs.mongodb.org/manual/reference/program/mongod/) daemon process is running locally.


```bash
python utils/importData.py
```

### Generate the webpages
Now that you've downloaded all of the data and stored it in your local MongoDB, you have everything you need to generate the entire [DC Metro Metrics website](http://www.dcmetrometrics.com). You can generate all of the webpages
using this utility script:

```bash
python utils/generateAllWebPages.py
```

This will place the webpages in the data/webpages directory.

### Run the Local Web Server

```bash
python serverApp.py
```

Open a web browser and visit [http://localhost:8080/](http://localhost:8080/). Congratulations on making it this far!

***

### Setup your API keys (optional)

This application uses several [API Keys](API-Keys).
If you are interesting in only webpage development, you can skip this step.
However, if you want to make contributions to the Elevator App, Escalator App, or HotCar App, you will need to setup an [API Key](API-Keys).

First, you must copy the template keys file keys_default.py into keys.py:

```
cp dcmetrometrics/keys/keys_default.py dcmetrometrics/keys/keys.py
```

Next, you should update the keys.py file with the keys you'd like to use.

For more information, see the [API Keys](API-Keys) page.