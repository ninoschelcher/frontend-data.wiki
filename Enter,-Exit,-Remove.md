If you want more interactivity by changing the shown data in your d3 visualization there are a few steps required to change the shown data. This is made possible by the general update pattern that can be used.
 
### Enter
So, what enter does is basically indicate that new elements will be added to the current selection, which in the case under are the div's. Without `.data()` first, enter won't do anything. And what has to follow after `.enter()` is `append()`.

```javascript

const dataset = ["2","8","3","5","7",]

d3.select('body')
  .selectAll('div')
  .data(dataset) // use data from dataset
  .enter()
  .append('div'); //D3 now created 5 div's based on the dataset that has been entered.
```


### Exit & Remove

## How did I apply it?
To make any type of static visualization you already had use `.enter()` to make sure the data from the datasets is being put into the dom. So that wasn't really the hardest thing to do. But after I wanted to add more interaction by filtering out data based on certain inputs I knew I had to do something with an update pattern to change the data based on user input.

Luckily the lecture from Laurens about interactivity in a visualization helped me a lot in making it possible to add some filtering interactivity in my own visualization. 

So, in my visualization I have an option to change the chart based on the minimal capacity of a garage you wanna see. That is possible with an input field. What I needed first was an input field that detected change.

```javascript 
  const minCapacity = d3.select("#mincapacity").on("change", filterCapacity);
```

I also needed a function to handle the change and do something with the data in the visualization.

```javascript
  function filterCapacity() {
    const input = parseInt(this.value);

    let carCountCapacity = 0;
    let bikeCountCapacity = 0;
    
    const dataSelect = parkingData.filter((parking) => {
      if (parking.capacity >= input) {
        carCountCapacity += parseInt(parking.capacity);
        bikeCountCapacity += parseInt(parking.capacity) * 6;
        return parking;
      }
    });
```

What the first part of the function does is put the value from the input in a variable. It later filters over the data and only returns the entries that have a parking capacity that is higher/equal than what the user put in the input field. So if you for example put in 1000 as the number, it will only return 3 parking garages that match that filter.

Since the chart is now probably dealing with less information, we also have to update the x and y axis according to the data it now has.

```javascript
   x.domain(dataSelect.map((parking) => parking.name));
   y.domain([0, d3.max(parkingData.map((parking) => parking.capacity)) / 0.4]);
```

