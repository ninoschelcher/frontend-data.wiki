At the start of Week 2 of the course we had brainstorming sessions with our support group. We talked about ideas we already had about the datasets we got from RDW. After the brainstorm I brainstormed a bit for myself to get some more ideas.

## Mindmap
We wrote down the different datasets that were available in our mindmap and split them up in the different variables that were available in that dataset. This gave us a better overview of what was available and what could be a combination to compare.

![mindmap](https://github.com/ninoschelcher/functional-programming/blob/main/wiki_media/mindmap.png)

## Research Question
After brainstorming and looking at all the datasets I thought that electric cars was an interesting topic, it's upcoming + a relevent topic since electric cars are 'better' for the environment. So I came up with the following research question:

## Is electric charging in Amsterdam parking spaces an accessible option?

After browsing through the different datasets that were available I already noticed that there weren't a lot of charging points in garages, from my own experience I've noticed that outside 'De ring' there isn't that big of a opportunity to charge your car, while in the centre there are a lot of charging points for people. But in comparison to the amount of people that want to charge their car it's not that much, you'll almost be fighting for a place.

***

## Other Research Questions
To get a better feeling about what kind of questions I could answer, I wrote them down together with the datasets I could use to find answers to them.

### 1. How many charging points are available per parking garage in Amsterdam?
- **Assumption:** I think that there is a big difference, some garages have a lot while other ones have 1/2 or maybe none. Outside of the centre are probably the ones with more charging points.

- **Dataset:**
   * [Specificatie Parkeergebied](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s) — Information about parking garages with specifications like Capacity, Charging Points and Disabled Access. 
   * [GEO Parkeer Garages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34) — Geographical data about the specific parking garages.

- **Variables:**
   * **ChargingPointCapacity** – Amount of charging points in a garage (number)
   * **Location** — Data that consists of Latitude and Longitude (number)
   * **AreaId** — Number to identify specific garage, can be combined to find geo location of garage with charging point (number/text)

### 2. In which part of Amsterdam is it the easiest/hardest to find a charging point for you car?
- **Assumption:** This is a tricky one, I have a mixed feelings about it. It's probably harder to find a parking spot in the centre cause more people are working in the centre of Amsterdam but there are a lot of charging spots. But meanwhile in other districts, for example Nieuw-West there are not a lot of charging spots while there are more people buying an electric car. 
 
- **Dataset:**
    * [Specificatie Parkeergebied](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s) — Information about parking garages with specifications like Capacity, Charging Points and Disabled Access. 
    * [GEO Parkeer Garages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34) — Geographical data about the specific parking garages.

- **Variables:**
    * **ChargingPointCapacity** – Amount of charging points in a garage (number)
    * **Location** — Data that consists of Latitude and Longitude (number)
    * **AreaId** — Number to identify specific garage, can be combined to find geo location of garage with charging point (number/text)

### 3. Is a parking garage in Amsterdam that has charging points more expensive than one without charging points?
- **Assumption:** This could be an interesting one, I don't think there is gonna be a big difference. Since there aren't a lot of charging points anyways it wouldn't influence the price.

- **Dataset:**
    * [Specificatie Parkeergebied](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s) — Information about parking garages with specifications like Capacity, Charging Points and Disabled Access. 
    * [Tariefdeel](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFDEEL/534e-5vdg) — Data about the fares of different parking spaces and the dates it started.

- **Variables:**
    * **ChargingPointCapacity** – Amount of charging points in a garage (number)
    * **AreaManagerId** — Identification code for area administrator (number)
    * **FareCalculationDesc** — Describes how much the fare is of a parking spot (number/text)

### 4.  Are parking garages in Amsterdam with charging points convenient for people who charge their car during work times?
- **Assumption:** I think parking garage owners have in mind that they should have their garage open all day long, this makes it easier for people with an electric car to park it there. So I think the garages that are for example open from 06:00-24:00 have charging points available for people to charge their cars during the day.

- **Dataset:**
    * [Specificatie Parkeergebied](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s) — Information about parking garages with specifications like Capacity, Charging Points and Disabled Access. 
   * [Tijdvak](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TIJDVAK/ixf8-gtwq/data) — Information about opening and closing times of a parking garage.

- **Variables:**
    * **ChargingPointCapacity** – Amount of charging points in a garage (number)
    * **AreaId** — Number to identify specific garage, can be combined to find geo location of garage with charging point (number/text)
    * **StartTimeTimeFrame** — Specific time the parking space opens. (number)
    * **EndTimeTimeFrame** — Specific time the parking space closes. (number)

### JSON Structure
Every dataset has a specific JSON structure bound to them, i've noted down 2 entries from the datasets that im gonna use. It's pretty straightforward, things like the `enddatespecifications` & `stardatespecifications` are things that don't seem really clear after looking at them. 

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
The JSON structure listed below is from the geo location dataset, something tricky is that location is nested with other things which have to be removed since they are not relevant for me in this project. Both datasets have areaid that could be compared to find out where the geolocation of a certain parking garage is.

```json
areadesc: "Parkeergarage Stationsplein (Weert)"
areaid: "988_STAT"
areamanagerid: "988"
enddataarea: "29991231"
location: {latitude: "51.249263663", longitude: "5.705462804", human_address: "{"address": "", "city": "", "state": "", "zip": ""}"}
startdataarea: "20141027"
usageid: "GARAGEP"
```
***

### Uncertainties about charging points

- If you have an electric car, do you pay the same fee as everyone for the space you take or do you only pay for charging the car?
- I don't really have data about charging points that are available on the street, only in parking garages. 

### Questions that could maybe be answered with an external dataset?

- How much space is there for charging points on the street? — **Externe Dataset?** 
- Since when did the rise of charging points start? — **Externe Data(set)?**
- What have charging stations had to make room for? — **Info?**
- Are neighbourhoods with private charging points more expensive than other places? — **Externe Dataset?**
- How long do people charge their car for on average? — **Externe Dataset?**
- How many charging points are added in comparison to bought electric cars? — **Externe Dataset?**

### Potential External Datasets?
- [Parking Rates, Parking Garages and Parking Machines in Amsterdam](https://data.amsterdam.nl/datasets/vhPVaBEEW6vbCA/parkeertariefgebieden-parkeergarages-en-parkeerautomaten/) — 
- [Static Information Charging Points in Amsterdam](https://emobilitygetstatchargingpointvipprdnl.azurewebsites.net/GetStatChargingStationProxy.svc?wsdl) 

### Iterations
- 
- Changed research question after feedback from **'Is Amsterdam a good city for an electric car'** -> **'Is electric charging in Amsterdam parking an accessible option'**