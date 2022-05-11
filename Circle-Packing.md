A circle packing chart will render hierarchical data in a group of nested circles.
It takes two fields:
- **Path**: a list of strings. This represents the hierarchy (from highest to lowest level). 
- **Value**: a number that matches the size of the element at the lowest level. Sizes of non-leaf levels are determined from the sum of their children.


## Examples
### Basic Circle Packing Chart
```CYPHER
MATCH path=(:Company{name:'NeoDash'})-[:HAS_DEPARTMENT*]->(:Department)
WITH nodes(path) as no
WITH no, last(no) as leaf
WITH  [n IN no[..-1] | n.name] AS result, sum(leaf.employees) as val
RETURN result, val
```

![Circle Packing Chart](./img/circlepacking.png)



## Advanced Settings
| Name                                  | Type   | Default Value | Description                                                                                                                                                 |
| ------------------------------------- | ------ | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Show Values on Arcs                   | on/off | off           | If enabled, show the category values inside the pie slices.                                                                                                 |
| Enable interactivity                  | on/off | on            | If enabled, turn on animations when a user hovers over a pie slice.                                                                                         |
| Color Scheme                          | List   |               | The color scheme to use for the slices. Colors are assigned automatically (consequitevely)  to the different categories returned by the Cypher query.       |
| Arc border width (px)                 | number | 0             | The width of the border of each slice.                                                                                                                      |
| Margin Left (px)                      | number | 50            | The margin in pixels on the left side of the visualization.                                                                                                 |
| Margin Right (px)                     | number | 24            | The margin in pixels on the right side of the visualization.                                                                                                |
| Margin Top (px)                       | number | 24            | The margin in pixels on the top side of the visualization.                                                                                                  |
| Margin Bottom (px)                    | number | 40            | The margin in pixels on the bottom side of the visualization.                                                                                               |
| Minimum Arc Angle for Label (degrees) | number | 10            | If enabled, hides the property selector (footer of the visualization).                                                                                      |
| Slice Corner Radius                   | number | 3             | If enabled, hides the property selector (footer of the visualization).                                                                                      |
| Auto-run query                        | on/off | on            | When activated, automatically runs the query when the report is displayed. When set to 'off', the query is displayed and will need to be executed manually. |
