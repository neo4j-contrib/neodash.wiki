
## 1. How can I learn more about NeoDash?
To learn more, check out the following list of resources (blogs, videos and sites):
- [NeoDash 2.0 in Five Minutes](https://www.youtube.com/watch?v=Ygzj0Y4cYm4)
- [NeoDash 2.0 - Hands On at Neo4j Live](https://www.youtube.com/watch?v=vjZ9M7JpExA)
- [Investigating Supply Chains with NeoDash](https://medium.com/p/ddc938ff82fa)
- [Social Recommendations with Neo4j & NeoDash](https://thatdavestevens.medium.com/social-recommendations-slack-neo4j-and-neodash-fe916588e65b)
- [NeoDash 2.0 Release Overview](https://nielsdejong.nl/neo4j%20projects/2021/12/14/neodash-2.0-a-brand-new-way-of-visualizing-neo4j-data.html)
- [NeoDash 1.1 Release Overview](https://nielsdejong.nl/neo4j%20projects/2021/06/06/neodash-1.1-extensible-interactive-dashboards.html)
- [NeoDash 1.0 Release Overview](https://nielsdejong.nl/neo4j%20projects/2020/11/16/neodash.)

## 2. Is NeoDash Production Ready?
NeoDash is safe to be used in a production environment. 
As it is a reporting tool, keep the following things in mind:
- Always use read-only Neo4j accounts.
- Always deploy NeoDash on https, so that an encrypted Neo4j connection can be used.
- As NeoDash accesses Neo4j directly, make sure you only give access to the right people. As a rule of thumb, you should give NeoDash access to the people that can also see Bloom.

For other questions regarding enterprise deployments (including Enterprise support), please contact [Niels De Jong](mailto:niels.dejong@neo4j.com).
