This wiki contains information on getting started with NeoDash - a dashboard builder for Neo4j.


- To start building dashboards, see the [User Guide](./User-Guide).
- For deployment/configuration, see the [Deployment Guide](./Deployment-Guide).
- To extend NeoDash, check out the [Developer Guide](./Developer-Guide).
- For related blog posts/videos, see [Web Content](./Web-Content).

# Quick Start
Choose an option to run NeoDash:

1. The latest version is always available online: https://neodash.graphapp.io.
2. Neo4j Desktop: Install it from the [Graph App Gallery](https://install.graphapp.io).
3. Using Docker: 
    ```
    docker pull nielsdejong/neodash:latest 
    docker run -it --rm -p 5005:5005 nielsdejong/neodash
    ```
4. Build it yourself:
    ```
    git clone https://github.com/nielsdejong/neodash
    npm install 
    npm run dev
    ```

NeoDash connects to any recent version of the Neo4j database. (Neo4j 4.0 or later). The quickest way to get started is to create a free cloud database on [Neo4j Aura](https://neo4j.io).

# Feature Requests / Bugs
If you have a request for a feature, or have found a bug, consider creating an [issue](https://github.com/nielsdejong/neodash/issues) on GitHub. Please include a [Debug Report](./Developer-Guide#debug-report) if available.

# Contributing 
Contributions to the project are highly welcomed. Please consider creating a [PR](https://github.com/nielsdejong/neodash/pulls). Ensure you work on the `develop` branch, and set the merge base to `develop` as well. For tips on getting started, see the [Developer Guide](./Developer-Guide).