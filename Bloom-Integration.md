NeoDash can be linked to Neo4j Bloom perspectives by using [Bloom Deep Links](https://neo4j.com/docs/bloom-user-guide/current/bloom-tutorial/deep-links/). This functionality allows you to combine the power of graph reporting (NeoDash) with intuitive graph exploration (Bloom).

## Bloom Deep-Linking
To link NeoDash to a Bloom perspective, you need to:
1. Create a Neo4j Bloom [perspective](https://neo4j.com/docs/bloom-user-guide/current/bloom-perspectives/bloom-perspectives/). 
2. Define a [Bloom Search Phrase](https://neo4j.com/docs/bloom-user-guide/current/bloom-tutorial/search-phrases-advanced/) for the perspective.
3. Generate a [Deep Link](https://neo4j.com/docs/bloom-user-guide/current/bloom-tutorial/deep-links/#_server_hosted_bloom) for your perspective and respective search phrase. This requires that you have a [Server-hosted Bloom installation](https://neo4j.com/docs/bloom-user-guide/current/bloom-installation/installation-activation/#installing-server-plugin) running.
4. Use the deep link you created in either:
    - an iFrame Report (optionally passing in the dashboard parameters into the search phrase).
    - a Graph Report (Adding your deep link inside the 'Drilldown Link' field under advanced settings):

![Graph Drilldown](./img/graphdrilldown.png)