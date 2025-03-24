[Azralii](https://github.com/) [Mehdi HZ](https://github.com/mehdihz2003)

movies.js and tvSeries.js were originally part of main.js but were moved to separate files because the code became quite extensive.  

The files do not contain any new methods but are responsible for retrieving `contentContainer` as well as various buttons and the `searchField` from the HTML files.  
Then, event listeners are added to them.  

`popularBtn.addEventListener()` and `topRatedBtn.addEventListener()` call their respective fetch methods and then execute `displayMovies()` or `displayTvSeries()`, depending on whether it's `movies.js` or `tvSeries.js`.  

`searchField.addEventListener()` works a bit differently. It listens for input and starts a 300ms timer after an input is detected. If 300ms pass, an API call is made. This way, an API call is not triggered after every input, which helps reduce the number of API calls.  

The result is that we can search for things without needing to submit anything, as it listens for input instead.