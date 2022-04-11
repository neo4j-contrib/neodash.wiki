NeoDash is an open source tool for visualizing your Neo4j data. It lets you group visualizations together as dashboards, and allow for interactions between reports. The tool supports presenting your data as tables, graphs, bar charts, line charts, maps and more. It contains a Cypher editor to directly write the Cypher queries that populate the reports. You can save dashboards to your database, and share them with others.


- [Quickstart](Quickstart) tells you how to get started with NeoDash right away.
- [Dashboards](Dashboards) elaborates on how dashboards are created and used in NeoDash.
- [Pages](Pages) explains how to manage pages inside a dashboard.
- [Reports](Reports) contains information on how a report works, and lists the different types that can be used.
- [Further Reading](<Further Reading>) lists some websites, blog posts and videos to dig deeper into NeoDash and its use-cases.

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
