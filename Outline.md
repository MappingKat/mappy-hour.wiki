### 1. Introductions

### 2. Outline
 - what are web maps (a breakdown of the past, present, and future technologies that web maps are built on top of)  
 - Building a web map demo

### 3. What is a web map?
 - open the Portland Map example and briefly describe what the app does
 - the pieces that make up this web map are: the map, the information overlaid on top of the map that is queriable and interactive, and the styling of the container the map sits in and the elements (buttons, etc.) that are used to interact with the map.
 - **these are the same components for mobile**

### 4. Examples and variety
Web maps are used all over the internet from journalism to natural resource management.
 - a few slides with examples: NY Times, etc.

### 5. History
Before we break down each component of a web map, let's spend a few minutes going over the history of web maps
 - mapquest, google, api, etc.

### 6. Companies
Fast forward to today, there are several players in the online mapping game. Some are providers of data, others providers of tools, and others are providers of services. As we're talking through each component we'll touch on some of these companies. 
 - katrina's slide of geospatial companies

### 7. Basemaps/Tiles
 - Ok, let's go back to this map of Portland and look at the map. 
 - talk briefly about the map
 - this is what we call a basemap aka a slippy map
   - its zoomable, pannable, etc.
 - show what is a basemap slide
 - basemaps are made up of tiles
   - go through those slides
 - what tile sets are available to use in your web map?
    - free: OSM, Stamen, Mapbox, CartoDB
    - paid: Google, Bing, Nokia, Esri etc.
    - custom: Mapbox, Esri 
      - examples of custom: Pintrest, National Park Service, etc. 

### 8. Data/Interactivity  
 - back to the Portland map show the data part (interacting with it, querying it, etc.)
 - this is what we call an overlay. unlike the basemap, the overlay is usually vector data.
   - the overlay is dynamic
 - there are different ways the data on a web map are stored one of the most popular formats is GeoJSON
   - slide
 - the data are read into the map using a web mapping library and interaction is enabled
   - one of the most popular web mapping libraries is Leaflet
   - similar to how basemaps are customized, web mapping libraries are also:
     - mapbox.js, cartodb.js, npmap.js

### 9. Interface 
 - back to Portland map: show customized interface, button styling, popup styling, etc.
 - these elements are customized using HTML/CSS
 - Bootstrap
 - examples of customizing the container: npmap, templates, etc.

### 10. Overview of so far

### 11. The future is exciting!
 - there are exciting technologies that are advancing web maps
   - vector tiles not just for dynamic data updates but for rendering in browser
 - d3.js, CartoDB -- information visualization to a whole new level

### 12. How do I get started?
 - There are some tools to use that do all of this for you (CartDB, Mapbox, Esri)
 - Or you can build a mapping stack of your own

### 13. DEMO
 - overview of final map
 - tools used to create this map
   - brief overview of fulcrum
   - brief overview of cartodb
 - build the map

### 14. Resources/Closing



 