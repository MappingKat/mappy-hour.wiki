### Show final map and describe what it is
- this is a map of co-working spaces in denver. each neighborhood label is sized according to how many breweries, light rail stations, bus stops, and bcycle stations there are.
- to calculate this, we counted how many of each feature are in every neighborhood with co-working spaces. we then totaled that value and used the attribute to 
- you can click on a neighborhood label to get the total count of each one of those amenities there are. you can click on a yellow dot to get the name, address, and website information for each co-working space.  
- we built this map using CartoDB with data collected from Fulcrum.  
Final map:
https://team.cartodb.com/u/mamataakella/viz/a23ea514-624e-11e5-bcfb-0e853d047bba/embed_map

### Fulcrum 
  * Create co-working form
  * Show what it looks like on mobile-- collect one point for example
  * Enable data-share 
  * Log in to CartoDB and past data-share in upload section
 
### CartoDB 
CartoDB is a powerful tool to manage, query, and visualize information. CartoDB leverages the power of PostGIS and SQL in the cloud.  
- Now that the data that Katrina collected are synced with CartoDB, let's start building the map. 
- Katrina gathered co-working locations and breweries. We'll place the co-working locations on the map and add interactivity. And we'll use the brewery information along with light rail stations, bus stops, and bcycle station counts to size the labels of each neighborhood. 
- Get the other data  
 - we got the public transportation data from the City of Denver GIS website 
- Open CartoDB
 - dashboard: data view, map view, editor
- Add the data to CartoDB
 - let's add all of the datasets to CartoDB
   - data types
- Now that each dataset is loaded, we can take a look and see what attributes we have to work with 

#### Steps to build the map:
1. We'll use our neighborhood polygons and do a Spatial Join with our co-working locations. this will help us identify which neighborhoods have co-working spaces and only put those on our map.
 - data view > edit > merge datasets > spatial join
   - describe what a spatial join does walk through steps
 - we now have a column here showing how many co-working locations there are by neighborhood
2. The next step is to count the number of each feature in each neighborhood we'll do this using SQL.
 - we'll open the neighborhood data table, and in the SQL tray, we'll add the following query:  
```
UPDATE 
 polygon_table 
SET 
 point_count = (SELECT count(*)
FROM 
 points_table 
WHERE 
 ST_Intersects(points_table.the_geom, polygon_table.the_geom))
```  
 - with this query, we are adding a new column `point_count` to our neighborhood table and then calculating how many intersecting points there are of that feature. that information is then being written to this column.  
 - let's do that for each feature we want to calculate. 
 - once this is done, we'll have the following columns added to our table:  
  - `bcycle_count`
  - `breweries_count`
  - `lightrail_count`
  - `busstop_count`

- next, let's add all of these values together and write to a new field `total_count`:
```
UPDATE 
 mamataakella.statistical_neighborhoods_merge_4
SET 
 total_count =(bcycle_count+breweries_count+lightrail_count+busstop_count)
```
- we'll use the values in `total_count` to style the labels on our map
- go to map view
 - add the two tables
- we only want to show neighborhoods on our map that have co-working locations so we'll use the `count` attribute to select only those records
 - open SQL tray for neighborhoods and add query:
```
SELECT * 
FROM
 mamataakella.statistical_neighborhoods_merge_4 
WHERE
 coworking_count >=1
```
- style map
 - wizard > choropleth > classify > 7 classes
- instead of coloring the neighborhoods we want to label them and have the size of the label indicate quantity
 - cartocss tab
```
/** choropleth visualization */

#statistical_neighborhoods_merge_4{
  text-name:[nbhd_name];
  text-face-name: 'Lato Bold';
  text-size: 20;
  text-allow-overlap: true;
  text-wrap-width: 50;
  text-line-spacing: -4;
  text-fill: #738C79;
  text-halo-fill: black;
  text-halo-radius: 2;
  
 [ total_count <= 113] {
   text-size: 40;
 }
 [ total_count <= 96] {
   text-size: 35;
 }
 [ total_count <= 83] {
   text-size: 30;
 }
 [ total_count <= 52] {
   text-size: 25;
 }
 [ total_count <= 43] {
   text-size: 20;
 }
 [ total_count <= 38] {
   text-size: 18;
 }
 [ total_count <= 34] {
   text-size: 15;
 }
}
```
- now let's style the co-working points:
```
#co_working{
  marker-fill-opacity: 0.8;
  marker-line-color: lighten(#ECBE13,5);
  marker-line-width: 2;
  marker-line-opacity: 1;
  marker-placement: point;
  marker-type: ellipse;
  marker-width: 6;
  marker-fill: #ECBE13;
  marker-allow-overlap: true;
}
```
- style pop-ups with HTML 
neighborhoods: 
```
<div class="cartodb-popup dark v2">
  <a href="#close" class="cartodb-popup-close-button close">x</a>
  <div class="cartodb-popup-content-wrapper">
    <div class="cartodb-popup-content">
      <h2 style="color:#ECBE13">{{name}}</h2>
      <h4>address</h4>
      <p>{{address}}</p>
      <h4>Website</h4>
      <p>{{site}}</p>
    </div>
  </div>
  <div class="cartodb-popup-tip-container"></div>
</div>
```
<div class="cartodb-popup dark v2">
  <a href="#close" class="cartodb-popup-close-button close">x</a>
  <div class="cartodb-popup-content-wrapper">
    <div class="cartodb-popup-content">
      <h2 style="color: #738C79;">{{nbhd_name}}</h2>
      <h4>Breweries</h4>
      <p>{{breweries_count}}</p>
      <h4>BCycle Staions</h4>
      <p>{{bcycle_count}}</p>
      <h4>Bus Stops</h4>
      <p>{{busstop_count}}</p>
      <h4>Lightrail Stations</h4>
      <p>{{lightrail_count}}</p>
    </div>
  </div>
  <div class="cartodb-popup-tip-container"></div>
</div>
```  
co-working locations:  

```
<div class="cartodb-popup dark v2">
  <a href="#close" class="cartodb-popup-close-button close">x</a>
  <div class="cartodb-popup-content-wrapper">
    <div class="cartodb-popup-content">
      <h2 style="color:#ECBE13">{{name}}</h2>
      <h4>address</h4>
      <p>{{address}}</p>
      <h4>Website</h4>
      <p>{{site}}</p>
    </div>
  </div>
  <div class="cartodb-popup-tip-container"></div>
</div>
```