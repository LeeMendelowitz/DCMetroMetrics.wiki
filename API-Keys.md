* [Overview](API-Keys#overview)
* [API Key Requirements](API-Keys#twitter-api)
* [Setting your API Keys](API-Keys#setting-your-api-keys)

***

### Overview

DC Metro Metrics uses several API's to download and post information:

#### Twitter API

* The Twitter API is used by the Elevator app, the Escalator app, and the HotCar app to post tweets to a twitter account. In the deployed application, the Elevator app posts to [@MetroElevators](https://www.twitter.com/MetroElevators), the Escalator app posts to [@MetroEscalators](https://www.twitter.com/MetroEscalators), and the HotCar app posts to [@MetroHotCars](https://www.twitter.com/MetroHotCars).

* The Twitter API is used by the HotCar app to search for tweets about #wmata #hotcar's.

#### WMATA API
* The Elevator and Escalator app use the [WMATA API](http://developer.wmata.com/) to download the list of elevator and escalator outages.

#### Wunderground API
* The WebPageGenerator app uses the [Weather Underground API](http://www.wunderground.com/weather/api/) to download the daily high temperatures for Washington DC.

***

### API Key Requirements

### Escalator App
* WMATA API Key (required)
* Twitter API Key (optional)

If the Twitter API key is not provided, the Escalator App will not post tweets to a Twitter account. The tweet messages will still be written to the log file.

### Elevator App
* WMATA API Key (required)
* Twitter API Key (optional)

If the Twitter API key is not provided, the Elevator App will not post tweets to a Twitter account. The tweet messages will still be written to the log file.

### HotCar App
* Twitter API Key (required)

### WebPageGenerator App
* Weather Underground Key (optional)

If thew Weather Underground Key is not provided, then default temperatures will be used on the [HotCars](http://www.dcmetrometrics.com/hotcars) webpage.

### Server App
 * No API Key requirements

***

### Setting your API Keys

1. Acquire whichever API keys you need from the [Twitter API](https://dev.twitter.com/), [WMATA API](http://developer.wmata.com/), and the [Weather Underground API](http://www.wunderground.com/weather/api/).
2. Copy the template keys file into keys.py:
`
cp dcmetrometrics/keys/keys_default.py dcmetrometrics/keys/keys.py.
`
3. Edit your keys.py file by replacing the `None` values with `str` values.

Remember to keep your keys.py file private.