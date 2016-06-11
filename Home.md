# Welcome to the usmap wiki!
_The project works but there are extraneous files included. These are mostly saved as .js files that demonstrated certain types of charts as a personal/public library of mine._
## Table of Contents
* Intro Notes
* Resources
* Key Concepts

## Intro Notes
[Update] Added a Sankey Diagram. I've completed two Pluralsight courses on D3 by Ben Sullins. I highly suggest taking the courses as all that is in this repo are pieces of my learnings - some snippets from the course as I followed along. I have a modest knowledge of Javascript, cartography, and a mixed bag of experience with all the underlying technologies used. Most importantly, I have no talent for proper communication that Teachers should have in order to impart knowledge of a subject. That's why you need to take the courses and not try to learn from me.

## Resources
Initial map shapes available from [census.gov](http://www.census.gov/geo/maps-data/data/tiger.html).
* The course assumes familiarity with HTML, CSS, and Javascript
* [D3 website - More links available there](https://d3js.org/)
* [Mike Bostock's Site - Sooo much great stuff](http://bl.ocks.org/mbostock)

## Key Concepts
* When coding for D3, it's important to understand the concept that when selecting DOM elements that don't exist yet, remember that you are telling D3 what elements you _want_ to exist. The enter() function will handle removing or adding DOM elements.
* Be cognizant of the method used to process data - d3 calls are asynchronous and as such can cause havoc when trying to process data from a data source (like sales data by state) and the points on a map. You don't want these to conflict and is why in the <script> portion of the index.html the state data is the outer loop and the sales data is the inner loop.
* When working with map files - if your map file contains feature names like a state name (i.e. Alaska) the name has to EXACTLY match whatever data element you are trying to match it with!
* d3.scale is a powerful ally that can calculate scale for use in ranges and domains.
