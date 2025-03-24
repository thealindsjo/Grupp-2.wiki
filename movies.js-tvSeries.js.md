[Mehdi HZ](https://github.com/mehdihz2003)

movies.js och tvSeries.js var originellt kod som fanns i main.js men flyttades till en seperat fil då det blev ganska mycket kod.

Filerna har inga nya metoder i sig men är ansvarig för att hämta contentContainer samt dom olika knappar och searchField från html filerna.
Sen lägger den till eventListener() på dom.

popularBtn.addEventListener() och topRatedBtn.addEventListener() anropar deras respektiva fetch metod och sedan körs displayMovies() eller displayTvSeries() beroende på om det är movies.js eller tvSeries.js.

searchField.addEventListener() fungerar lite annorlunda. Den lyssnar efter input och efter en input så startas en timer på 300ms. Om det har gått 300ms så kommer api call att köras. På så sätt så körs inte api call efter varje input, vilket hjälper minska antalet api calls.

Resultatet är att vi kan söka up saker utan att behöva submitta något då den lyssnar efter input istället.