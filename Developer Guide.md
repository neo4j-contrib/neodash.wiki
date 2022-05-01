The following pages will guide developers who want to dive deeper into NeoDash, and extend it for their own needs.
-  If you're only looking for help on running NeoDash, see the [Quickstart](<Quickstart>) page.
- If you need tips on deploying NeoDash in your own environment, see the [Deployment Guide](<Deployment Guide>).


This guide has the following sections:
- [Build & Run](<Build & Run>)
- [Configuration](<Configuration>)
- [Standalone Mode](<Standalone Mode>)
- [Component Overview](<Component Overview>)
- [Design Philosophy](<Design Philosophy>)
- [Adding Visualizations](<Adding Visualizations>)
- [Extending Application Logic](<Extending Application Logic>)
- [Testing](Testing)
- [Contributing](Contributing)

## Prerequisites
NeoDash is a web application written in TypeScript. Knowledge of React & Redux is also highly recommended when extending the application. Concretely, the following languages and frameworks make up the core of NeoDash:
- [React](https://reactjs.org/)
- [Redux](https://redux.js.org/)
- [Redux Thunks](https://redux.js.org/usage/writing-logic-thunks)
- [Cypress](https://www.cypress.io/)
- [Material UI](https://mui.com/)
- [Webpack](https://webpack.js.org/)



The following libraries are used to build the visualizations for reports:
- [react-force-graph (Graph)](https://github.com/vasturiano/react-force-graph)
- [@mui/datagrid (Table)](https://mui.com/components/data-grid/)
- [@nivo (Bar, Line, Pie charts)](https://nivo.rocks/)
- [leaflet (Map)](https://leafletjs.com/)
- [react-markdown (Markdown)](https://github.com/remarkjs/react-markdown)
