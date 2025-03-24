[Azralii](https://github.com/) [mehdihz2003](https://github.com)


This file is responsible for displaying movies and TV series on the page.
It uses initModal() from modal.js to open images in a modal when clicked.

displayTvSeries(tvSeries, contentContainer)
Clears the contentContainer.
Creates a new element for each TV series.
Adds:
An image (poster_path)
Title (name)
Rating (vote_average)
Appends everything to contentContainer.
displayMovies(movies, contentContainer)
Works the same way as displayTvSeries(), but for movies.
After displaying the content, initModal() is called to allow images to open in a modal.