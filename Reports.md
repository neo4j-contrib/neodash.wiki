A report is the smallest building build of your dashboard.
Each report will have a single Cypher query behind it that is used to populate the report. Reports can be of several types (graph, table, bar chart, etc.), each of which expect different types of data. See the relevant documentation pages for more information.


A report can be given a title, which will be displayed in the dashboard header. To change the query of a report, open the settings by clicking the (⋮) icon on the top right of the report.

![Report](./img/report.gif)

The settings window additionally allows you to change the type of report, the refresh rate of the report, and a number of **Advanced Settings**. The advanced settings differ between the different report types, and can be viewed by toggling the switch on the bottom left of the settings page.

## Create and Delete Reports
A new report can be added to a page by clicking the large (+) button at the end of the page. By default, a report will have nothing defined, so you will need to set the query before any data is visualized.

Reports can be deleted by opening the report settings, and clicking the 🗑️ icon in the report header.

## Re-order Reports
As of NeoDash 2.1, reports can be re-ordered by dragging and dropping them around the page. To move a report, grab it by the handle (top left corner), and drag it to the desired location.

![Report](./img/movereport.gif)

## Resize Reports
As of NeoDash 2.1, reports can be resized by grabbing their bottom-right corner, and dragging your mouse to the desired size.

![Report](./img/resizereport.gif)

## Writing Report Queries

**Row Limiting**

## Rule-Based Styling


## Report Types
To learn more about a specific report type, see one of the following pages:
- [Table](Table)
- [Graph](Graph)
- [Bar Chart](<Bar Chart>)
- [Pie Chart](<Pie Chart>)
- [Line Chart](<Line Chart>)
- [Map](<Map>)
- [Single Value](<Single Value>)
- [Raw JSON](<Raw JSON>)
- [Parameter Select](<Parameter Select>)
- [iFrame](iFrame)
- [Markdown](Markdown)