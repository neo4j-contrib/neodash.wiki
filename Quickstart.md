There are four basic ways to try out NeoDash:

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

To get started with building your own dashboard, see the [Dashboards](Dashboards) page.

## NeoDash in 5 Minutes
![Video](https://www.youtube.com/embed/Ygzj0Y4cYm4)