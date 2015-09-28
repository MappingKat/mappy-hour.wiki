#### Spatial Join between Denver Neighborhoods and co-working spaces

#### Add numeric column and count the number of features in each neighborhood
```
UPDATE 
 denver_neighborhoods
SET 
 busstops_count = (SELECT count(*)
FROM 
 busstops 
WHERE 
 ST_Intersects(busstops.the_geom,denver_neighborhoods.the_geom))
```

#### Add a `total_count` field and sum all of the values to one field we'll use this to style our labels

```
UPDATE 
 denver_neighborhoods_with_counts
SET 
 total_count =(bcycle_count+breweries_count+lightrail_count+busstops_count)
```

#### Ok! Let's start building the map!  
 - We'll go the map view of our neighborhood dataset
 - We'll add our co-working layer also

#### We only want the neighborhoods displaying on our map that have co-working spaces so we'll add the following query into the SQL tray:
```
SELECT * 
FROM
 denver_neighborhoods_with_counts
WHERE
 intersect_count >=1
```

#### Symbolize
 - Since we want the size of our labels to reflect the values in our data, we'll use the choropleth option but just to get our classes
 - we'll modify the CartoCSS to label instead of fill the neighborhood polygons:
```
#denver_neighborhoods_with_counts {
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

#### Style co-working spaces 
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

#### Change basemap

#### Pop-up content 
Color for co-working labels  
` <h2 style="color:#ECBE13">{{name}}</h2>`  

Color for neighborhood labels   
`<h2 style="color: #738C79;">{{nbhd_name}}</h2>`

