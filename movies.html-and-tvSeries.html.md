[Thea](https://github.com/thealindsjo)

The navigation includes a **toggle menu** to improve usability, especially on smaller screens. In `main.js`, I wrote a function that listens for a click on the menu icon (a hamburger icon). When clicked, it toggles the visibility of the menu by adding or removing the `active` class from `.menu`. To ensure this functionality does not interfere with the homepage, I added a check so the script only runs if `body.id` is not set to `"index"`.

The `top-section` contains a heading and a search field, allowing users to look up movies or TV series. Additionally, there are buttons for displaying **Top-Rated** and **Popular** movies or series. These buttons are styled to match the website’s theme and include a **hover effect** that changes the background color, providing visual feedback when interacted with. To ensure the layout remains responsive across devices, I used flexbox and media queries to adjust element sizes and positioning for smaller screens.

The footer includes **copyright information** and links to social media platforms like Facebook, Twitter, and Instagram. To create a clean and responsive design, I used flexbox to align the social icons in a row. The links include a **hover effect** to indicate interactivity. The footer layout is flexible, ensuring it looks good on both large and small screens by automatically adjusting to different screen sizes.



[Kimiya](https://github.com/Kimiya777)

For this page I have made sure to have a responsive div to which all the necessary information from the movies will be appended to from the API we used.
Initially I made 4 column which  would adjust their position using media queries but later one of my team members suggested to delete the columns to make the appending easier.
Therefore I only kept the class named “contentContainer” in styles.css which mostly focused on the Flex Wrap property for making sure the movie display adjusts to all screen sizes and remains responsive.

I also added a modal so that the user can click on the image of each movie and enlarge it to better see the detail. 
Later we decided to move the JavaScript part of the modal into it’s own module named modal.js instead of keeping it in a <script> tag in the html files like I had done from the beginning.

For the logo I used an icon from: (https://icons8.com/icon/48946/movie-projector) and put in inside of an tag to link the logo to the homepage for a smoother user experience.