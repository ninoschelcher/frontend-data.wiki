After practicing cleaning up and transforming data with the survey data, it was time to work with the RDW datasets that I was gonna use for my concept. These following datasets are the ones im gonna use:
- [Specificatie Parkeergebied](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s) — Information about parking garages with specifications like Capacity, Charging Points and Disabled Access.
- [Tariefdeel](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFDEEL/534e-5vdg) — Data about the fares of different parking spaces and the dates it started.
- [Tijdvak](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TIJDVAK/ixf8-gtwq/data) — Information about opening and closing times of a parking garage.
- [GEO Parkeer Garages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34) — Geographical data about the specific parking garages.

There were several different variables from these dataset that I was gonna use, I started out with fetching the 'Specificatie Parkeergebied' & 'GEO Parkeer Garages' to figure out where the locations of the parking garages in Amsterdam with charging points were. Before I could start filtering and transform that data it was important to fetch the api endpoints and turn them into JSON.

### Fetch API endpoints
I've chosen to fetch data in a async function, since i'm dealing with external data I think its a good choice for an async function. You're not always certain you're gonna get something back immediately, with async functions the program will wait until something is returned and then proceeds with the next code. 
```javascript
// Variable Declaration for endpoints & columns.
const parkingSpecifications = 'https://opendata.rdw.nl/resource/b3us-f26s.json';
const geoLocations = 'https://opendata.rdw.nl/resource/t5pc-eb34.json';
const row1 = 'chargingpointcapacity';
const row2 = 'areaid';
const cityCode = '363';

//Function that fetches the endpoint and returns it as JSON so it's the correct format to be transformed and used.
const getParkingData = async (url) => {
  const response = await fetch(url);
  const data = await response.json();
  return data;
}

//Function that calls all the other functions in the program.
const allParkingData = async () => {
  const parkingSpotSpecification = await getParkingData(parkingSpecifications);
  const parkingLocations = await getParkingData(geoLocations);
}
```

### Get correct rows

### Filters specific rows

### Combine Geolocation & Specifications

