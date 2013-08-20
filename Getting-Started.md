### Download the source code
>
    git clone git@github.com:LeeMendelowitz/DCMetroMetrics.git

### Setup your API Keys
This application uses several API keys. Different parts of the application require different keys.
First, you must copy the template keys file keys_default.py into keys.py:
>
    cd dcmetrometrics/keys
    cp keys_default.py keys.py

Next, you should update the keys.py file with the keys you'd like to use.

### Install package dependencies.
The package dependencies are listed in the [setup.py](https://github.com/LeeMendelowitz/DCMetroMetrics/blob/master/setup.py#L11). 

You can install these dependencies in one shot:
>
   sudo python setup.py install

