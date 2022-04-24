The Raw JSON report renders the JSON response received from Neo4j directly. 
This is typically used for debugging queries, or, understanding the exact data types being returned from Neo4j.


## Examples
### Raw JSON
```
MATCH (n)
RETURN COUNT(n)
```

![Basic Value](./img/json.png)


## Advanced Settings

| Name | Type | Default Value | Description |
|------|------|---------|-------------|
| Auto-run query |  on/off  | on | when activated automatically runs the query when the report is displayed. When set to 'off', the query is displayed and will need to be executed manually.  |
