When I started the tech-track I didn't really know anything about D3, I knew it was a tool for data visualization but not the possibilities with it. I started out with following the course from Curran about D3. This gave me a good start of what D3 and how it works.

## Select, Append & Attribute
When starting the D3 course, select, append & attribute were the basic building blocks for me to start making something really easy with svg. It's like a chain to set up something really easy.

```javascript
const mainSVG = d3.select('body')
     .append('svg')
     .attr('width', '400')
     .attr('height','400')
     .attr('fill', 'red')
```
This basically 'appends' or how I see it: attach something to the body and give a width and height + a nice color to fill it in with. Loads of different things are possible, instead of appending a svg you can append a h1 and use the text() attribute to give it text.

## With different charts come different scales
During the last 2 weeks I've worked made a few different charts because I changed my concept to something else that needed a different visualization. And something I learned was that different charts have very different scales and different ways how they work, but something that they all have in common is a range and a domain.

### Domain
The domain on a scale is the complete set of values which is the input, so lets say I have a dataset with values from 0 to 2400, your domain is gonna look like this
```javascript
const scale = d3.scaleLinear()
  .domain([0, 2400])
```
Another way to easily do it is just give the second number the max value of your data with ```javascript .domain([0, d3.max(dataset.map(item => item.value))])```

### Range
The range from a chart is how you wanna map the domain on a chart, its basically how the scale is gonna display your data: the output. 
```javascript
.range([10, 300])
```
You're basically saying your lowest value (0) is gonna be 10 pixels, and your tallest value (2400) is gonna be 300 pixels tall. 

## General Update Pattern
I've explained the general update pattern on [this page](https://github.com/ninoschelcher/frontend-data/wiki/Enter,-Exit,-Remove)

## D3 Json
In javascript you can fetch json data with fetch. But if you're working with d3 you can use `d3.json` to load in that data and use it immediately. 

```javascript
const url ="https://maps.amsterdam.nl/open_geodata/geojson.php?KAARTLAAG=GEBIED_STADSDELEN_EXWATER&THEMA=gebiedsindeling";

d3.json(url, (data) => {
console.log(data) //returns all the data from the url
})
```

This was really useful for me because for my map I used external geojson data from Amsterdam that didn't need to be transformed so d3.json was a really good feature for this.


## Maps
During the project i've worked quite a bit with maps, the first time I fiddled around with it, it was pretty difficult. You have to use some kind of topo/geojson to project your location data on that map. The map uses a projection, and within D3 there are a lot of different projections. 

## Exercises
During the project i've made different D3 charts here are pictures of some of them. A few of them are on [vizhub](https://vizhub.com/ninoschelcher) these are just from the course from Curran.

![first concept](https://github.com/ninoschelcher/frontend-data/blob/main/wiki_media/concept/0.3.png)

![wrongbarchart](https://github.com/ninoschelcher/frontend-data/blob/main/wiki_media/barchart2.png)