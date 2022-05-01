When using a custom NeoDash deployment, there are several settings that can be configured. These mostly relate to [Standalone Mode](<Standalone Mode>) and SSO configurations.

For a simple (non-Dockerized) deployment, these configuration parameters can be changed by modifying `dist/config.json` after you have built the application. When using a Docker image, these can be passed as environment variables. See [Standalone Mode](<Standalone Mode>) for detailed examples.


{
    "ssoEnabled": false,
    "ssoDiscoveryUrl": "https://example.com",
    "standalone": false,
    "standaloneProtocol": "neo4j",
    "standaloneHost": "localhost",
    "standalonePort": "7687",
    "standaloneDatabase": "neo4j",
    "standaloneDashboardName": "My Dashboard",
    "standaloneDashboardDatabase": "dashboards",
    "standaloneDashboardURL": ""
}

## Configuration Options
| Name | Type | Default Value | Description |
|------|------|---------|-------------|
| ssoEnabled      |   boolean   |  false    |  If enabled, lets users connect to Neo4j using SSO. This requires the app to be running in standalone mode, and a valid ssoDiscoveryUrl to be set. |
| ssoDiscoveryUrl    |  string    |   https://example.com  |   If ssoEnabled is true & standalone mode is enabled, the URL to retrieve SSO auth config from.  |
| standalone     |  List   |   linear   |  When set to symlog, uses a Symmetric logarithmic scale instead of the default linear scale.      |
| Min Value  |   Number   |   auto   |  If not set to "auto", this variable is minimum value for the bar chart.     |
| stand      |   Number  |    auto  |  If not set to "auto", this variable is the maximum value for the bar chart.    |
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


## SSO