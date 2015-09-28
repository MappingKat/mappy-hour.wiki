1. Spatial Join between Denver Neighborhoods and co-working spaces

2. Add numeric column and count the number of features in each neighborhood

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

3. Add a `total_count` field and sum all of the values to one field we'll use this to style our labels

```
UPDATE 
 denver_neighborhoods_with_counts
SET 
 total_count =(bcycle_count+breweries_count+lightrail_count+busstops_count)
```

4. Ok! Let's start building the map!  
 - We'll go the map view of our neighborhood dataset
 - We'll add our co-working layer also

5. We only want the neighborhoods displaying on our map that have co-working spaces so we'll add the following query into the SQL tray:
```
SELECT * 
FROM
 denver_neighborhoods_with_counts
WHERE
 intersect_count >=1
```

