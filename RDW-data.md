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
I had 2 different options to combine datasets, one was fetching the dataset with everything combined. The other one was fetching the 2 datasets separately and combining them together by hand. I chose the second option because I didn't need all the information but only 2 datasets. Luckily Rijk did a lecture about combining 2 standalone datasets together based on a variable that was available in both datasets. I made a function to make this possible.

```javascript
const combineDataSets = (specifications, geolocations) => {
  //Find the areaid in both datasets
  const result = specifications.map((specification) => {
    const geolocation = geolocations.find(
      (geolocation) => specification.areaid === geolocation.areaid
    );

    //put corresponding data in a new key called location
    specification.location = geolocation;
    return specification;
  });
```
What the first part of the function does is find the areaid in both datasets and check if these are the same in both sets. It then adds the data from the same areaid into the other datasets so it has the data from both datasets in the same object. After this there were 2 more steps to make.
```javascript
  const locationFilter = result.filter((data) => data.location !== undefined);
```
For some reason there were some faulty entries that didn't have matching areaid's so I had to filter these out so it would only return the ones that the combined data. 

Then for the last step I wanted to narrow down the data in the dataset because there were still some variables I didn't need for my visualization. 
```javascript
 const newDataset = locationFilter.map(data => ({
    name: data.location.areadesc,
    id: data.areaid,
    capacity: parseInt(data.capacity),
    chargingpoints: parseInt(data.chargingpointcapacity),
    coordinates: data.location.location
  }))

  return newDataset;
};
```

I only took the 5 variables I needed so I don't have that big of a dataset to work with. The variables with numbers had to be turned into numbers and not strings, D3 didn't really like numeric values in strings.. I probably could've made this function a whole lot more efficient, but I wanted to understand it so I could explain it again. 

The final result of an entry in my dataset looks like this
```javascript
capacity: 514
chargingpoints: 2
coordinates: {
  latitude: "52.3792458", 
  longitude: "4.8457198"
}
id: "363_BOS"
name: "Garage Bos en Lommer (Amsterdam)"
```