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
2. ### Show final map and describe what it is
- this is a map of co-working spaces in denver. each neighborhood label is sized according to how many breweries, light rail stations, bus stops, and bcycle stations there are.
- to calculate this, we counted how many of each feature are in every neighborhood with co-working spaces. we then totaled that value and used the attribute to 
- you can click on a neighborhood label to get the total count of each one of those amenities there are. you can click on a yellow dot to get the name, address, and website information for each co-working space.  
- we built this map using CartoDB with data collected from Fulcrum.  
Final map:
https://team.cartodb.com/u/mamataakella/viz/a23ea514-624e-11e5-bcfb-0e853d047bba/embed_map

### Fulcrum 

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