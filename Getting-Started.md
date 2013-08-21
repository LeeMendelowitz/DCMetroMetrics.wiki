DC Metro Metrics is deployed as a web application on [Openshift](http://www.openshift.com).
Follow these steps to install DC Metro Metrics locally.

### Download the source code
>
    git clone git@github.com:LeeMendelowitz/DCMetroMetrics.git

### Setup your API keys
This application uses several API keys. Different parts of the application require different keys.
First, you must copy the template keys file keys_default.py into keys.py:
>
    cp dcmetrometrics/keys/keys_default.py dcmetrometrics/keys/keys.py

Next, you should update the keys.py file with the keys you'd like to use.

For more information, see the [API Keys](API-Keys) page.

### Install Python dependencies
The package dependencies are listed in the [setup.py](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/setup.py#L11). 

You can install these dependencies in one shot:
>
   sudo python setup.py install

### Install MongoDB
DC Metro Metrics uses MongoDB as its database. Instructions on installing MongoDB can be found [here](http://docs.mongodb.org/manual/installation/).

### Import Data
You can download the latest DC Metro Metrics data by running this utility script.
This requires that an instance of [mongod](http://docs.mongodb.org/manual/reference/program/mongod/) daemon process is running locally.
>
   python utils/importData.py