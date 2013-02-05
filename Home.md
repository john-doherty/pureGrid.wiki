Welcome to the pureGrid. This project is still very much a prototype and therefore contains a number of bugs and lacks obvious features. However the project will be updated regularly so it might be worth keeping an eye on.

##What is pureGrid
pureGrid is a JavaScript data grid designed to use the minimal amount of JavaScript/HTML possible to render an editable grid. It's fast, lightweight and JavaScript library independent.

##How does pureGrid differ from other JavaScript grids
pureGrid creates a clean, well formed HTML table with only the required number of rows and columns to occupy your screen. It then scrolls your data (provided in a multidimensional array) in and out of view using the innerText property of each cell making it very fast and lightweight.

pureGrid uses "JavaScript only when ABSOLUTELY necessary" (or what I like to call JowAn). Therefore rather than rendering a separate table to lock the header row, we simply skip that row when scrolling. Likewise, pureGrid does not contain any window.onresize code, instead the re-sizing is left to the browser.

##How do I get started
Take a look at the index.html page included in the project. You can download the code and run this file to get a feel for how pureGrid works.

I will be adding documentation and examples over the next couple of weeks.
