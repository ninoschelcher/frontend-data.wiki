After the Volkskrant presentations on Thursday I wasn't really happy with where I was standing with my concept. I had already made some stuff in D3 and changed research question 2 times already. With the feedback I got I didn't really know where to go with my concept and if it was something I could work on.

I decided to brainstorm for new research questions I could use. But this time I decided to tackle the brainstorm from a different angle. Instead of looking at the data and finding a concept with it, I thought about subjects that interested me. And so the thought came up into my head about bicycles in Amsterdam, there are a lot of bikes in Amsterdam. Why wouldn't it be interesting to know how many bikes could fit into the space that parking garages take right now?

So I turned this thought into a research question:
# How many bikes could fit in all parking spots in Amsterdam parking garages? 

I've also written down some sub questions that are required to answer this question

##  Where are the parking garages in Amsterdam?
- **Datasets:**
   - [Specificatie Parkeergebied](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s/) — Information about parking garages with specifications like Capacity, Charging Points and Disabled Access.
   - [GEO Parkeer Garages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34/data) — Geographical data about the specific parking garages.

- **Variables:**
   - **AreaDesc** — Description/name of parking garage (text)
   - **Location** — Data that consists of Latitude and Longitude (number)
   - **AreaId** — Number to identify specific garage, can be combined to find geo location of garage with charging point (number/text)

## What is the capacity of each parking garage?
- **Datasets:**
  - [Specificatie Parkeergebied](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s/) — Information about parking garages with specifications like Capacity, Charging Points and Disabled Access.
  - [GEO Parkeer Garages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34/data) — Geographical data about the specific parking garages.

- **Variables:**
  - **Capacity** — Amount of charging points in a garage (number)
  - **Location** — Data that consists of Latitude and Longitude (number)
  - **AreaId** — Number to identify specific garage, can be combined to find geo location of garage with charging point (number/text)

### Questions I need to answer without the datasets
- **How big is the average car parking spot**? — Required to calculate/visualize how many bikes could fit in a parking spot.
- **How long and wide is the average bicycle?** — Required to calculate how bikes could fit in a parking spot, I will probably take a regular city bike for this.

### External Datasets?
- [Amsterdam parking spaces](https://map.data.amsterdam.nl/maps/parkeervakken?REQUEST=Getfeature&VERSION=1.1.0&SERVICE=wfs&TYPENAME=alle_parkeervakken&outputformat=geojson) — This might come in handy if I wanted to use the parking spaces on the street instead of a parking garage because its more relevant to the cyclists who want to park their bike close to home.

### Abstract description of 'process'
- A geographical map to show the places where the parking spots are. (I already have this)
- Bar Chart/Circular Bar Plot/Circular Packing that shows the capacities of all parking garages in Amsterdam.
- SVG drawing off a parking spot with the width and height, and how many bikes could fit in one spot.
- Final visualization to show how many bikes could fit in all the garages

### Sketches 
![](https://github.com/ninoschelcher/frontend-data/blob/main/wiki_media/intro.png)
![](https://github.com/ninoschelcher/frontend-data/blob/main/wiki_media/locations.png)
![](https://github.com/ninoschelcher/frontend-data/blob/main/wiki_media/capacity.png)
![](https://github.com/ninoschelcher/frontend-data/blob/main/wiki_media/spot.png)

### Interactions and Transitions
- It would be a nice idea to turn this into a datastory with different graphs that transitions from the car to the bicycle.
- Definitely some fancy bike transitions.
- Animate the parking spot together with the bikes.
- Driving car animation?
- Don't think I could make a car with SVG 

### Extra additions
- Maybe only show the spots where its really busy with cars in Amsterdam, for example the centre, what would that look like?