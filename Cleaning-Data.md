## Pre-work

**[Code for practice can be found here](https://github.com/ninoschelcher/functional-programming/blob/main/surveyexercise/surveyCleanup.js)**

To practice with cleaning up data with functional programming we could use the survey from information design to try clean up some data. There were a lot of rows to pick from, i've chosen for the **favourite color** row because its not the easiest and not the hardest row either. I know it doesn't fully match the functional programming, but I think its a good start.

Before I got into coding I wrote down the possible 'trouble' I would come up against while cleaning data.

![](https://github.com/ninoschelcher/functional-programming/blob/main/wiki_media/datacleaning.png)

## Cleaning the data

After doing some pre-work I opened my VSCode and started coding. I've never really worked with a json file that was this big, so I was already thinking about how to get this file into my JS file since this was a JSON file. I tried it with fetch the first time which worked but I wanted to make the code as easy as possible for myself. Later on I learned that it was possible to just save it as a variable so you could use it in another file (Thanks Laurens 😄) which is the way I used to load in my data. 

After I figured out how to get my data into my JS file to use I wrote down the functions I was gonna use for handling and cleaning the data. I wanted to split these up in different chronological steps:

* Getting the correct row from the survey (In this case favourite colour)
* Removing invalid entries ('', /, 0,)
* Formatting the rest of the entries (Missing #, fully written colours)
* Loading all colours into DOM (To make it look like a colour palette in the browser 🤠 )

### Get the correct row
The 'magic' in this function is that it 'grabs' the name of the row that has been filled in at SurveyQuestion, so that its (sort of) dynamic you can fill in every row from the survey and you can fill it in there. After the right answers have been pushed into a new array the next function in line is being called with that array as a parameter.
```javascript
const surveyData = data;
const surveyQuestion = "lievelingskleur";

const getSpecificAnswer = (surveyData, surveyQuestion) => {
  let specificAnswers = [];
  surveyData.map(surveyData => specificAnswers.push(surveyData[surveyQuestion]))
  return specificAnswers;
}
```

### Removing Invalid Entries
After the right question answers have been selected and put in a new array it gets send into this function. This function filters the whole array and 'removes' the values which are empty or have other weird numbers that don't mean anything. This higher order function gave me a bit of a headache in the beginning because it didn't give me any result or gave me the wrong result but I finally got it together.## 
```javascript
const removeFaultyAnswers = (specificAnswers) => {
  const faultyFilter = specificAnswers.filter(answer => {
    return answer !== '' && answer !== '/' && answer !== '0';
  });
  return faultyFilter;
}
```

### Formatting Entries
Now that we know our array with data is (mostly) clean we can start by formatting the rest of the data that is still in the array to hexcodes. This was probably the most difficult function because there were a few scenarios for code that wasn't ready for use yet. Some colours were written out fully, by making an object and pairing them to a correct hexcode i was able to turn them into hexcodes. Some answers didn't have a hash yet so that was not that hard. 
```javascript
const formatAnswers = (correctedAnswers) => {
  let rightAnswers = [];
  let wrongAnswers = [];

  const allWrittenColours = {
    legergroen: '#54552B',
    staal: '#5D6565',
    grijs: '#b8b8b8',
    zwart: '#000000',
    rood: '#FF0101',
    geel: '#F7F700'
  }

  const writtenColours = Object.keys(allWrittenColours)

  correctedAnswers.map(answer => {
    answer = answer.split('.').join("");
    answer = answer.split(" ")[0];
    answer = answer.toLowerCase();

    if (writtenColours.includes(answer)) {
    wrongAnswers.push(allWrittenColours[answer]);
    } else {
      if (answer.charAt(0) != '#') {
        answer = '#' + answer;
      }
      if (answer.length > 4 && answer.length < 7) {
        answer = answer.slice(0, 4);
      }
      rightAnswers.push(answer);
    }
  });

  const cleanedData = wrongAnswers.concat(rightAnswers).sort();
  return cleanedData;
}
```

### Place colors in DOM 
I Thought it would be nice to show all these colours in the browser so I made a little function that creates a individual div for every answer and makes it fancy.
```javascript
const showCircles = (formattedAnswers) => {
  formattedAnswers.map(answer => {
    const block = document.createElement('div');
    const favouriteColour = document.createElement('div');
    const colourCode = document.createElement('p');

    block.className = 'circle';
    colourCode.innerText = answer;
    favouriteColour.className = 'favouritecolour'
    favouriteColour.style.backgroundColor = answer;
    if (answer === '#ffffff') {
      favouriteColour.style.border = "3px solid black";
    }

    document.querySelector('.overview').appendChild(block);
    block.appendChild(colourCode);
    block.appendChild(favouriteColour);
  })
}

const cleanData = getSpecificAnswer(surveyData, surveyQuestion);
const faultyAnswers = removeFaultyAnswers(cleanData);
const formattedAnswers = formatAnswers(faultyAnswers);
const finishedData = showCircles(formattedAnswers);
```

![result](https://github.com/ninoschelcher/functional-programming/blob/main/media/cleancode_favouritecolor.png)