### what is denormalization
*Normalization* is storing data in relational tables. It is slow for joining. *Denormalization* is to store redundant data to make it easy to read.

### clustering columns VS partition key.
- Clustering columns keep the data ordered by one or more columns. Not sure why call it "clustering".
- Every cassandra table must have a partition key, while clustering column is optional.
- Rows with the same partition key are stored together on disk. Usually, you should only query one partition key at a time. Querying across partition keys is expensive.
- The partition key can be multiple columns. The syntax is: `PRIMARY KEY((p_k_col1, p_k_col2), clustering_col)`
- It is illegal to use clustering column but partition key after where clause. It is doable through Use "ALLOW FILTERING", but the performance is bad coz Cassandra needs to iterate through every row.
- It is also illegal to restrict with part of partition key.
- We need to design the table schema based on the need of our queries. This is called *Query Driven Schema Design*.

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

### timeuuid
`timeuuid` allows users to get the date time when the id is created. Use `DATEOF(timeuuid id)` or `UNIXTIMESTAMPOF(timeuuid id)`.

### static columns
- With partition key and clustering column, it is easy to model one-to-many relationships.
- In cassandra, it is hard to query two tables. So, how can we model one-to-one-and-many relationships? The answer is static columns. static columns are like static members in classes. For the same partition key, the static fields have the same value, while the non static fields can have different values for different clustering key. It is illegal to have static columns when there is no clustering columns.
- When adding rows to a table with static columns, only at the first time, we need to specify the static columns.
- When selecting STATIC columns, use `DISTINCT` to remove duplicates.