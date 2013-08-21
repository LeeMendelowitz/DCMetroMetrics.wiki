DC Metro Metrics uses several API's to download and post information:

### Twitter API

* The Twitter API is used by the Elevator app, the Escalator app, and the HotCar app to post tweets to a twitter account. In the deployed application, the Elevator app posts to [@MetroElevators](https://www.twitter.com/MetroElevators), the Escalator app posts to [@MetroEscalators](https://www.twitter.com/MetroEscalators), and the HotCar app posts to [@MetroHotCars](https://www.twitter.com/MetroHotCars).

* The Twitter API is used by the HotCar app to search for tweets about hot cars.

### WMATA API
* The Elevator and Escalator app use the [WMATA API](http://developer.wmata.com/) to download the list of elevator and escalator outages.

### Wunderground API
* The WebPageGenerator app uses the [Weather Underground API](http://www.wunderground.com/weather/api/) to download the daily high temperatures for Washington DC.