A line chart can be used to draw one or more lines in a two-dimensional plane. It requires two numeric fields:

- **X-value**: a numeric field. These will be the values used as an X-coordinate.
- **Y-Value**: a numeric field. These will be the values used as an Y-coordinate.

Always ensure that the X-value are sorted in ascending order. If not, the chart will not be displayed correctly.

The line chart supports plotting both simple numbers and time values on the x-axis. If you select a Neo4j datetime property on the x-axis, the chart will automatically be drawn as a time series.
 
## Examples
### Basic Line Chart (Actors born by decade)
```
MATCH (p:Person)
RETURN  (p.born/10)*10 as Decade, COUNT(p) as People
ORDER BY Decade ASC
```
![Basic Line Chart](./img/line1.png)

### Multi-Line Chart (Actors born & movies released by decade)
```
MATCH (p:Person)
WITH  (p.born/10)*10 as Decade, COUNT(p) as People
ORDER BY Decade ASC
MATCH (m:Movie)
WHERE (m.released/10)*10 = Decade
RETURN Decade, People, COUNT(DISTINCT m) as Movies
```

![Multi Line Chart](./img/line2.png)


## Advanced Settings
| name | type | default | description |
