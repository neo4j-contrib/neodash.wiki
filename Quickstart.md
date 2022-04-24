There are four ways to run NeoDash and start dashboarding your Neo4j data:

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

## NeoDash in Five Minutes
The video below explains how to get started with NeoDash in 5 minutes:
[![Youtube Video](https://img.youtube.com/vi/Ygzj0Y4cYm4/0.jpg)](https://www.youtube.com/watch?v=Ygzj0Y4cYm4)

See also the [list of blog posts](./FAQ#1-how-can-i-learn-more-about-neodash) in the FAQ.