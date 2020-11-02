## What is Functional Programming?
In Functional Programming the program is written with (pure) functions that always have the same input and the same output, this means that these functions are more predictable and have less side-effects. Each function has its own little task to fulfill, which means you don't nest functions into other functions. You would for example make a function that only fetches data and turns this into JSON. All the other following steps are different functions as well, this way the code is more reusable. Another good thing to do is to give your function a name that describes the task that the function is doing. 

Another 'advantage' of Functional Programming are modules. When your program gets too big because you have a lot of functions it's an option to create a module where a specific function is gonna be in. You can have all your functions in different modules and later import them into your main javascript file where you invoke all of these functions. Another upside is that your code is gonna be more reusable. I haven't done this in my project but it is one of the things I still want to do.

## Immutability
Another important principle of Functional Programming is Immutability. It means not directly modifying data. Since a lot of array's are being used in this project you always want to 'keep' the old array instead of modifying the array and removing things step by step. Luckily there are a few Higher Order Functions that allow you to return new arrays instead of modifying the array. 
```javascript
const allAges = [22, 19, 69, 52];

const mapExample = (ages) => {
  return ages.map(age => age * 2 + 4)
}

const map = mapExample(allAges);
console.log(map); // [48, 42, 142, 108]
console.log(allAges); //[22, 19, 69, 52]
```


## Higher Order Functions
Higher Order Functions are functions that take other functions as arguments or can return functions as their results. You can make your program look way simpler when using Higher Order Functions. A few off these Higher Order Functions are `map()` `filter()` `sort()` `forEach`. Instead of looping over your array to get all values, you can use `forEach()` to print all values to your console. Or instead of using `forEach` you can use `map()` to create a new array with the results of the provided function called on every element. 

I've used `map()` if I wanted to have a specific row from the survey data that I was gonna use to clean up. `filter()` was another Higher Order Function i used to filter out an array and only return the values that weren't empty. The good thing about (most) Higher Order functions is that you don't modify the original array but take the that original array and return a new one so the old array is still clean.


## What is my opinion and how did I use Functional Programming?
I think Functional Programming is pleasant to use. It's actually very natural to split up everything in functions that have their own little task/step to fulfill so it's not one big function with everything in it. It creates a good overview too of what your program does and what the flow is through all the functions.

For my own data cleaning exercise I split up the process in different functions for the corresponding 'state' of the data at that part. In these functions i've used several Higher Order Functions like `map()` `forEach()` `filter()` `concat()` which helped me a lot while cleaning the data.  The program may already speak for itself by maybe only reading the names of the functions.

I definitely got a better understanding of the Higher Order Functions i've listed in the paragraph above. Another thing is the variable declarations at the top of your file, instead of changing a certain value in a function you just change the variable at the top of your file. And to be honest I now got pretty used to Higher Order Functions 