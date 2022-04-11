# Dashboards 

## Dashboard Management
**Save**

**Load**

**Share**

## Settings

## Parameters

# Pages
# Reports

**Create/delete**

**Resize**

**Re-order**



## Table report

The table report will render all the data returned by the Cypher query. This includes simple data like numbers or text, but also Neo4j native data like nodes, relationships, and paths.

The table report supports the following additional features:
- automatic pagination of rules.
- Sorting/filtering by clicking on the table headers.

---------------
**Examples**


```
MATCH (n:Movie)<-[:ACTED_IN]-(p:Person)
RETURN n.title, n.released, count(p) as actors
```

![Basic Table](./img/table1.png)

```
MATCH (n:Movie)<-[:ACTED_IN]-(p:Person)
RETURN n, collect(p.name) as actors LIMIT 200
```

![Table with nodes / collections](./img/table2.png)

---------------------
**Advanced Settings**
| Name | Type | Default Value | Description |
|------|------|---------|-------------|
| Transpose Rows & Columns |  on/off  |  off | when activated, transposes the rows and columns of the table. This means that each of the returned rows from Neo4j will be shown as a column instead of a row.  |
| Relative Column Sizes |  List of numbers | [1, 1, 1, ...] | The relative width between each of the columns in the table. For example, if the first column should be twice the width of the 2nd and 3rd, this will be set to "[2, 1, 1]". |
| Enable CSV Download |  on/off  |  off | when activated, displays a button on the bottom right of the table footer. This button lets the user download the complete set of table results (all pages) as a CSV file. |
| Auto-run query |  on/off  | on | when activated automatically runs the query when the report is displayed. When set to 'off', the query is displayed and will need to be executed manually.  |


**Rule-Based Styling**
Using the (link)Rule-Based Styling menu, style rules can be applied to the table. 
- row background color
- row text color
- field color
- field background color

## Graph
The graph report will render all returned nodes, relationships and paths in a force-directed graph layout. This includes collections (lists) of these objects. 

The library `react-force-graph` is used to create the visualizations. Depending on your browser, the visualization should be able to handle drawing 1000-3000 nodes/relationships with custom styling options.

The graph layout contains an extensive set of features:
- drag and drop nodes
- custom node/relationship styling
- tooltips/inspect window on nodes/relationships.




## Examples
MATCH (n:Movie)-[e]-(:Person)
RETURN n, e, m


// Virtual relationship (apoc is required)
MATCH (P1:Person)-[e]-(n:Movie)-[e]-(:Person)
RETURN P1, P2,


## Advanced Settings

| Name | Type | Default Value | Description |
|------|------|---------|-------------|
| Node Color Scheme   |  List      |   |    The color scheme to use for the node labels. Colors are assigned automatically (consequitevely)  to the different labels returned by the Cypher query.      |
| Node Label Color    | Text  |  black   | The color of the labels drawn on the nodes.   |
| Node Label Font Size |  Number  |   3.5    |  Size of the labels drawn on the nodes.         |
|  Node Size      |    Number        |         2   |   Default size of a node in the graph visualization. This size is applied if no custom size styling is defined and no Rule-Based styling is active.  |
|  Node Size Property     | Text            |   size        | Optionally, the name of the node property to map to the node size. This lets you define sizes on a node-specific level, if you have a property that directly maps to the numeric size value.    |
| Node Color Property    |  Text        |   color         | Optionally, the name of the node property to map to the node color. This lets you define colors on a node-specific level, if you have a property that directly maps to the HTML color value.            |
| Relationship Color           |   Text         |  #a0a0a0     |  The color used for drawing the relationship arrows in the visualization.    |
|  Relationship Width        |   Text         |    1      |     The (default) width of the relationship arrows in the visualization.      |
|  Relationship Label Color         |      Text   |        #a0a0a0    |    The color of the labels (relationship type) drawn next to the relationship arrows.  |
|  Relationship Label Font Size        |    Text        |    2.75        |   The font size of the labels (relationship type) drawn next to the relationship arrows.        |
|  Relationship Color Property         |    Text     |      color       |    Optionally, the name of the relationship property to map to the arrow color. This lets you define colors on a relationship-specific level, if you have a property that directly maps to the HTML color value.              |
  Relationship Width Property         |    Text     |      width       |    Optionally, the name of the relationship property to map to the arrow width. This lets you define widths on a relationship-specific level, if you have a property that directly maps to the width value.              |
|   Animated Particles on Relationships     |   on/off      |      off    |    If enabled, draw relationships with animated particles on them, moving in the direction of the relationship.    |
|  Background Color         |  Text         |   #fafafa        |   The background color of the visualization.       |
|   Layout (experimental)        |   List       |  force-directed        |   Use this to switch from the main (force-directed) layout to one of the two experimental layouts (tree/radial). For the experimental layouts, make sure your graph is a DAG (directed acyclic graph).        |
|  Show pop-up on Hover       |   on/off       |     on     |  if enabled, shows a pop-up when a user hovers over one of the nodes/relationships in the visualization. The pop-up contains the label and properties of the node/relationship.          |
|  Show properties on Click      |   on/off       |     on     |  if enabled, opens up a window when a user clicks on one of the nodes/relationships in the visualization. The window contains the label and properties of the node/relationship.          |
|  Fix node positions after drag     |  on/off         |            on |  If enabled, locks in (freezes) the node positions after a user drags them.        |
| Drilldown  Link    |  Text (URL)         |    (no value)        |   Specifying a URL here  will display a floating button on the top right of the visualization. This button can be used to drilldown into a different tool (e.g. Bloom) so that the graph can be explored further. Dynamic Dashboard Parameters (e.g. $neodash_person_name) can be used in these links as well.   |
|  Hide Selections         |    on/off        |    off        |    If enabled, hides the property selector (footer of the visualization).        |
| Auto-run query |  on/off  | on | when activated automatically runs the query when the report is displayed. When set to 'off', the query is displayed and will need to be executed manually.  |

## Rule-Based Styling
Using the (link)Rule-Based Styling menu, style rules can be applied to the nodes in the visualization.


#  Bar Chart
A bar chart will draw categories and values in a familiar bar-layout. It accepts the following field types.
- Category: a text field. These will be the labels on the bars. 
- Value: a numeric field. This will be the height of the bars.
- Group: Optionally, a second textual field. When "Grouping" is enabled in the advanced settings, the group can be used to draw a stacked bar chart, with several groups per category.


# Examples
Match (n:Person)-[e]->(m:Movie)
RETURN m.title, COUNT(p) as people

Match (n:Person)-[e]->(m:Movie)
RETURN m.title, COUNT(p) as people, type(e) as Group

## Advanced Settings
| name | type | default | description |
| Show Legend      |   on/off   |  off    |  If enabled, shows a legend at the top right of the visualization. |
| Grouping    |  on/off    |   off  |   If enabled, lets users specify a third, grouping field. This is used to distinguish between different groups in the stacked bar chart.   |
| Value Scale     |  List   |   linear   |  When set to symlog, uses a Symmetric logarithmic scale instead of the default linear scale.      |
| Min Value  |   Number   |   auto   |  If not set to "auto", this variable is minimum value for the bar chart.     |
| Max Value      |   Number  |    auto  |  If not set to "auto", this variable is the maximum value for the bar chart.    |
| Group Mode      |   List   |   stacked   | This setting determines how different groups are visualized when grouping is enabled.   If set to stacked, different groups of the same category are stacked on top of each other. If set to grouped, they are placed alongside each other.  |
| Layout     |   List   |  vertical     |  Whether to use a vertical or horizontal bar chart layout.     |
| Color Scheme      |  List    |     | The color scheme to use for the category groups. Colors are assigned automatically (consequitevely)  to the different groups returned by the Cypher query.       |
|  Show Values on Bars     |  on/off    |   off   |  If enabled, shows the category value inside the respective bar.    |
| Label Rotation (degrees)      |   number   |  45     |   the angle at which the bar labels are rotated.    |
|  Margin Left (px) |   number  |  50     |  The margin in pixels on the left side of the visualization.    |
|  Margin Right (px)   |   number   |  24    |   The margin in pixels on the right side of the visualization.     |
|  Margin Top (px)    |  number     |    24  |   The margin in pixels on the top side of the visualization.     |
|  Margin Bottom (px)  |   number   |  40    |   The margin in pixels on the bottom side of the visualization.     |
|  Legend Width (px) | number | 128 | The width in pixels of each legend label on top of the visualization (if enabled). |
|  Hide Selections         |    on/off        |    off        |    If enabled, hides the property selector (footer of the visualization).        |
| Auto-run query |  on/off  | on | when activated automatically runs the query when the report is displayed. When set to 'off', the query is displayed and will need to be executed manually.  |

## Rule based Styling
Using Rule-Based styling, the color of a bar can be dynamically set based on the returned field values. See (link) rule based styling for more information.




#  Pie Chart
A pie chart will draw categories and values in a circular disc layout. It accepts the following field types:
- Category: a text field. These will be the labels of the pie slices. 
- Value: a numeric field. This will be the size of the slices.

# Examples
Match (n:Person)-[e]->(m:Movie)
RETURN m.title, COUNT(p) as people



## Advanced Settings
| name | type | default | description |
| Show Legend      |   on/off   |  off    |  If enabled, shows a legend on the bottom of the visualization. |
| Auto-sort slices by value    |  on/off    |   off  |   If enabled, automatically sorts the pie slices in order of size.   |
| Show Values in Slices     |  on/off |   off   |  If enabled, show the category values inside the pie slices.      |
| Show categories next to Slices  |   on/off   |   off   |  If enabled, show the category values next to the pie slices.     |
| Enable interactivity   |   on/off  |    on  |  If enabled, turn on animations when a user hovers over a pie slice.      |
| Color Scheme      |  List    |     | The color scheme to use for the slices. Colors are assigned automatically (consequitevely)  to the different categories returned by the Cypher query.       |
|  Pie inner radius     |  Number   |   0   |  The radius of the "donut hole" inside the pie. When set to zero, no hole is present, when set to 0.99, the pie will be almost completely visualized as a thin disc.   |
| Slice padding angle (degrees)      |   number   |  0     |   the angle between each pie slice reserved for white space. For example, when set to 3.6,  there will be 1/100th of the total circle space reserved between each slice.    |
| Slice border with (px)    |   number   |  0    |  The width of the border of each slice. |
|  Margin Left (px) |   number  |  50     |  The margin in pixels on the left side of the visualization.    |
|  Margin Right (px)   |   number   |  24    |   The margin in pixels on the right side of the visualization.     |
|  Margin Top (px)    |  number     |    24  |   The margin in pixels on the top side of the visualization.     |
|  Margin Bottom (px)  |   number   |  40    |   The margin in pixels on the bottom side of the visualization.     |
|  Hide Selections         |    on/off        |    off        |    If enabled, hides the property selector (footer of the visualization).        |
| Auto-run query |  on/off  | on | when activated automatically runs the query when the report is displayed. When set to 'off', the query is displayed and will need to be executed manually.  |

## Rule based Styling
Using Rule-Based styling, the color of a pie slice can be dynamically set based on the returned field values. See (link) rule based styling for more information.

# Line Chart
A line chart can be used to draw one or more lines in a two-dimensional plane. It requires at least two numeric fields:
- one numeric field to be plotted on the x-axis.
- one or more numeric fields to be plotted on the y-axis. Each field will represent one line.


# Examples
Match (m:Movie)
RETURN m.released as year, COUNT(m) as movies

Match (m:...
(Something with multi select)


## Advanced Settings
| name | type | default | description |



# Standalone mode
