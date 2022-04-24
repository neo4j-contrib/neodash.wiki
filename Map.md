
The map report will render all returned nodes, relationships and paths on a geomap. [Open Street Map](https://www.openstreetmap.org) is used to visualize the data on the map.

Map visualizations work best with [Neo4j Spatial Data](https://neo4j.com/docs/cypher-manual/current/syntax/spatial/#cypher-spatial-specifying-spatial-instants). Make sure that the nodes in your database have their locations stored as a spatial property.

Customizations are available to change several parts of the visualization, including the label for each node as well as the colors and sizes of the markers/lines.




## Examples

### Nodes on a map
```
MATCH (b:Brewery)
RETURN b
```
![Basic Map](./img/map.png)

### Nodes and relationships on a map
```
MATCH (b:Brewery)-[e]->(b2:Brewery)
RETURN b, e, b2

```
![Relationships on a Map](./img/map2.png)

### Artificial map data
By returning a dictionary instead of a node directly, you can work around the visualization expecting nodes and relationships directly.
```
MATCH (l1:Location)<--(a:Person),
      (a:Person)-[:KNOWS]-(b:Person),
      (b:Person)-->(l2:Location)
RETURN {id: a.name, label: "Person", point: l1.point},
       {id: b.name, label: "Person", point: l2.point},
       {start: a.name, end: b.name, type: "KNOWS", id: 1}
```

![Artificial Map Data](./img/map2.png)

## Advanced Settings

| Name | Type | Default Value | Description |
|------|------|---------|-------------|
| Node Color Scheme   |  List      | neodash  |    The color scheme to use for the node labels. Colors are assigned automatically (consequitevely)  to the different labels returned by the Cypher 
|  Hide Property Selection         |    on/off        |    off        |    If enabled, hides the property selector (footer of the visualization).        |
| Auto-run query |  on/off  | on | when activated automatically runs the query when the report is displayed. When set to 'off', the query is displayed and will need to be executed manually.  |

## Rule-Based Styling
Using the [Rule-Based Styling](Reports#rule-based-styling) menu, the following style rules can be applied to the map:
- The color of a node marker.