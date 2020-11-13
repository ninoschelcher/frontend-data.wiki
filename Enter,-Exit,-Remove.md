If you want more interactivity by changing the shown data in your d3 visualization there are a few steps required to change the shown data. This is made possible by the general update pattern that can be used.
 
### Enter
So, what enter does is basically indicate that new elements will be added to the current selection, which in the case under are the div's. Without `.data()` first, enter won't do anything. And what has to follow after `.enter()` is `append()`.

```javascript

const dataset = ["2","8","3","5","7"]

d3.select('body')
  .selectAll('div')
  .data(dataset) // use data from dataset
  .enter()
  .append('div'); //D3 now created 5 div's based on the dataset that has been entered.
```
It now has 5 div's based on the dataset array that is being used. If we want to update that we can use the exit and remove function.

### Exit & Remove
What exit does is return a selection, within this selection the elements are shown which need to be removed from the DOM. Now in this example, for a good reason the data has been updated in some form of interaction and now only contains 3 elements.

```javascript
const dataset = ["2","8","7"]

d3.select('body')
  .selectAll('div')
  .data(dataset)
  .exit()
  .remove(); //There will be only 3 divs left now
```
Because of exit and remove it will remove all things that do not match the data that has been entered.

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
    //Check the value from the input field
    const input = parseInt(this.value);

    //Make 2 variables that are being updated on every new input
    let carCountCapacity = 0;
    let bikeCountCapacity = 0;
    let garageCapacity = 0;

    //Filter the dataset based on user input + add up the capacity from the entries that are left
    // Source: https://vizhub.com/Razpudding/c2a9c9b4fde84816931c404951c79873
    const newData = parkingData.filter((parking) => {
      if (parking.capacity >= input) {
        carCountCapacity += parseInt(parking.capacity);
        bikeCountCapacity += parseInt(parking.capacity) * 6;
        garageCapacity++
        return parking;
      } 
    });
```

What the first part of the function does is put the value from the input in a variable. It later filters over the data and only returns the entries that have a parking capacity that is higher/equal than what the user put in the input field. So if you for example put in 1000 as the number, it will only return 3 parking garages that match that filter.

Since the chart is now probably dealing with less information, we also have to update the x and y axis according to the data it now has.

```javascript
    x.domain(newData.map((parking) => parking.name));
    y.domain([0, d3.max(parkingData.map((parking) => parking.capacity)) / 0.4]);
```
The domains also have to be updated, but thats not really different to the initial setup because we're still working with the same variables.

The first thing that has to be done in the next part is make a new variable that selects all the paths/bars from our visualization and join the data from our filter in these bars so I have a new selection to work with.

```javascript
    //Select all paths(bars) and join with filtered data
    const filteredBars = group.selectAll("path").data(dataSelect);
```
We then have to update the current bars that are already in the datavisualization, if this doesn't happen nothing will change. If I add this code and a exit remove at the end, it will just remove the bars that don't match the criteria and it will look like the chart just hides them because the ones that are left won't take up the rest of the chart.

```javascript
    //Update the current bars
    filteredBars.attr(
      "d",
      d3
        .arc()
        .innerRadius(innerRadius)
        .outerRadius((d) => y(d["capacity"]))
        .startAngle((d) => x(d.name))
        .endAngle((d) => x(d.name) + x.bandwidth())
        .padAngle(0.05)
        .padRadius(innerRadius)
    );
```
Now add the new bars to the visualization, the ones that match the filtered data. I still need to apply all the styling and radius for these bars cause they don't know what they are.

```javascript
    //Add the new bars with the appropriate attributes
    filteredBars
      .enter()
      .append("path")
      .attr("cursor", "pointer")
      .attr("stroke", "white")
      .attr("stroke-width", "2")
      .attr("fill", "#A5D878")
      .attr(
        "d",
        d3
          .arc()
          .innerRadius(innerRadius)
          .outerRadius((d) => y(d["capacity"]))
          .startAngle((d) => x(d.name))
          .endAngle((d) => x(d.name) + x.bandwidth())
          .padAngle(0.05)
          .padRadius(innerRadius)
      )
      .on("mouseover", (d) => {
        tooltip.transition().duration(800).style("opacity", 0.9);
        tooltip
          .text("Name: " + d.name)
          .style("left", d3.event.pageX + "px")
          .style("top", d3.event.pageY - 28 + "px");
      })
      .on("mouseexit", (d) => {		
        div.transition()		
            .duration(500)		
            .style("opacity", 0);	
    });
```
The last two things that need to be done are updating the counter that counts the capacity of the current bars that are still standing in the chart. The other thing is removing the other bars that we don't need with exit & remove, if this doesn't happen it will just overwrite itself and show the other bars still.

```javascript
    //Update the counter under the chart based on current shown charts.
    d3.select(".carcap").text(carCountCapacity + " car spots");
    d3.select(".bikecap").text(bikeCountCapacity + " bike spots");

    filteredBars.exit().remove();
  }
```

The update pattern was not the easiest thing to understand, it took me a few hours to understand and implement it in my own visualization.

