For my concept I had to work with 2 different datasets; The specifications from the parking garages & The geolocations of the parking garages. The big quest was how to put these 2 together. For transforming there wasn't really a lot to do, the data I wanted to use was already formatted pretty good. The datasets raw looked like this.

This was the dataset for the specifications, I only really needed the capacity, areaid and the charging capacity. The rest was a bit irrelevant for my concept.
```json 
areaid: "599_KRZM"
areamanagerid: "599"
capacity: "1700"
chargingpointcapacity: "4"
disabledaccess: "0"
enddatespecifications: "20991231235959"
maximumvehicleheight: "0"
startdatespecifications: "20141101000000"
```
This was the raw data from the geolocation dataset, I needed the areadescription, areaid and the location from this dataset.
```json
areadesc: "Parkeergarage Stationsplein (Weert)"
areaid: "988_STAT"
areamanagerid: "988"
enddataarea: "29991231"
location: {
  "latitude": "51.249263663", 
  "longitude": "5.705462804", 
  "human_address": {"address": "", "city": "", "state": "", "zip": ""}}
startdataarea: "20141027"
usageid: "GARAGEP"
```
After getting both of these datasets it was the task to combine these 2 datasets.

## Combining Datasets