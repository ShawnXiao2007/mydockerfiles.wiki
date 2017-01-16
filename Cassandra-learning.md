### what is denormalization
*Normalization* is storing data in relational tables. It is slow for joining. *Denormalization* is to store redundant data to make it easy to read.

### clustering columns
Clustering columns keep the data ordered by one or more columns. Not sure why call it "clustering".

### descretely writable collections
*collections* are structured data fields. It allows efficient modification, without the need to deserialize and serialize the field. Typical descretely writable collections include set, list, etc.

### relational joins.
Cassandra does not support joins. Instead, it cleverly uses denormalization to do what would require joins in relational world. For non-demormalized data tables, it support client side joins.

### start cqlsh
```
docker run --name some-cassandra -v D:\dockerDataFiles\cassandra:/var/lib/cassandra -d cassandra:latest
docker run -it --link some-cassandra:cassandra --rm cassandra cqlsh cassandra
```
More instructions: [cassandra docker](https://hub.docker.com/_/cassandra/)

