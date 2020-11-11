If you want more interactivity by changing the shown data in your d3 visualization there are a few steps required to change the shown data. This is made possible by the general update pattern that can be used.
 
### Enter
So, what enter does is basically identify what elements need to be added to the DOM based on the data you send to it.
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
