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

3. Add a `total_count` field and sum all of the values to one field

```

