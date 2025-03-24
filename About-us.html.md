[Thea L.](https://github.com/thealindsjo)

First, I started with the About Us page by structuring the HTML to include a section containing information about our team, our mission, vision, and values. The content is placed inside a section with a class to maintain consistency with the theme of the website. Inside this section, a div holds the heading, paragraphs, and team member details.

I used flexbox to position the content, ensuring a responsive and clean layout. The mission-vision-values section is structured with three separate divs, each representing our mission, vision, and values, allowing for a balanced and visually appealing arrangement. The team members are displayed in a flexible grid, making sure their information is well-organized across different screen sizes.

For styling, I wrote the CSS in aboutUs.css, focusing on readability and layout. The page is designed to be user-friendly, with a light background (#f9f9f9) to enhance contrast. Media queries are applied to adjust the content for both mobile and desktop users, ensuring a seamless browsing experience.

The navigation menu includes a toggle menu feature for improved usability on smaller screens. In main.js, I added functionality that listens for a click on the menu icon (a hamburger icon). When clicked, it toggles the visibility of the menu by adding or removing the active class. This ensures a smooth experience for mobile users, allowing them to expand and collapse the menu as needed. Additionally, the script ensures the toggle functionality is only applied on pages where it is necessary by checking if the body.id is not set to index.

I then created the footer section that is the same on all pages and includes copyright information and links to social media (Facebook, Twitter (X), and Instagram), ensuring users can connect with us easily.

