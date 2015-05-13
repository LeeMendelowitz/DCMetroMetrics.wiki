Here is a sample of JSON files from the DCMetroMetrics website:

## Escalators/Elevators

**station_directory.json**: A listing of all escalators/elevators, with a summary of recent and all time performance.

http://www.dcmetrometrics.com/json/station_directory.json 

Here is a python snippet for working with this file:

```python
import json
import requests

# Download the json
url = 'http://www.dcmetrometrics.com/json/station_directory.json'
d = requests.get(url).json()

# d is a dict with station names as keys.
# Get station data for dupont circle
dupont_circle = d['Dupont Circle']

# Get escalators for dupont
escalators = dupont_circle['escalators']

# Make a dict from unit_id to unit data.
unit_id_to_unit = dict((esc['unit_id'],esc) for esc in escalators)

# Get the data for my favorite escalators
A03S02 = unit_id_to_unit['A03S02ESCALATOR']

# Get the all time performance. This has useful info about about the overall performance of the escalator.
all_time = A03S02['performance_summary']['all_time']
```



http://www.dcmetrometrics.com/json/units/A03S02ESCALATOR.json
http://www.dcmetrometrics.com/json/daily_system_service_reports/2015_05_01.json

## Hotcars

**hotcar_reports.json**: A listing of all hotcar reports
http://www.dcmetrometrics.com/json/hotcar_reports.json

**hotcars_by_day.json**: Daily counts of hotcar reports
http://www.dcmetrometrics.com/json/hotcars_by_day.json
