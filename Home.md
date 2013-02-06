Welcome to the pureGrid. This project is still very much **a prototype** and therefore contains a number of bugs and lacks obvious features. However the project will be updated regularly so it's worth keeping an eye on.

##What is pureGrid?
pureGrid is a JavaScript data grid designed to use the minimal amount of JavaScript/HTML possible to render an editable grid. It's fast, lightweight and JavaScript library independent.

##How does pureGrid differ from other JavaScript grids?
pureGrid creates a clean, well formed HTML table with only the required number of rows and columns to occupy your screen. It then scrolls your data _(provided in a multidimensional array)_ in and out of view using the innerText property of each cell making it very fast and lightweight. It uses "JavaScript only when ABSOLUTELY necessary". Therefore rather than rendering a separate table to lock the header row, we simply skip that row when scrolling. 

Likewise, pureGrid does not contain any window.onresize code, instead the re-sizing is left to the browser.

##How do I get started?
Add the `puregrid.css` and `puregrid.js` references to your page. 
```
<link rel="stylesheet" type="text/css" href="styles/puregrid.css" />
<script type="text/javascript" src="script/puregrid.js"></script>
```

Then add a `div` with a `class="puregrid"` to the body of your HTML where you would like the grid to be rendered. If you include a hidden input with `class="puregrid-data-url"` within your div _(pointing to your JsonP URL)_ pureGrid will load the file immediately.

```
<div id="testGrid1" class="puregrid">
	<input type="hidden" class="puregrid-data-url" value="data/data-500.js" />
</div>
```

Ensure your `puregrid-data-url` returns a valid JsonP response containing your desired table configuration and data, for example:
```
pureGrid.bind("testGrid1", {
	caption : '',
	cols : 4,
	rows : 4,
	css: 'test-view',
	firstRowIsHeader: true,
	firstCoIsHeader: true,
	selectableRows : true,
	selectableCells: true,
	editable : true,
	dataTypes : ['','^\\w+$',['one','two','three'],''],
	data : [
		["","A","B","C","D"],
		[1, "A1", "B1", "C1", "D1"],
		[2, "A2", "B2", "C2", "D2"],
		[3, "A3", "B3", "C3", "D3"]
	]
});
```

That's it, you now have an editable _(or readonly)_ grid that can handle thousands of rows.

##Demo
**Please keep in mind this is still in a prototype state:** http://puregrid.johndoherty.info/

##Documentation 
I will be adding documentation and examples over the next couple of weeks as well as a series of bug fixes and missing features.