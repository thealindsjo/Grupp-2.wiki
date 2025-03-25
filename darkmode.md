[Sylvester](https://github.com/SlyBiggie)

This togggle allows users to switch between light and dark mode while preserving their preference across sessions. 
To implement this I needed a few features,
1. A toggle button to switch from light to dark mode
1. A smooth transition between the themes
1. local storage to remember the users preference

Functions
1. Checks localStorage: when the page loads it checks if dark mode was previously enabled
1. Applied stored preference: if dark mode was enabled it applies the `.dark mode class`
1. Toggle dark mode button: clicking on the button adds/removes the `.dark mode class`
1. Transition: `.darkmode.css` ensures a smooth visual change 


 