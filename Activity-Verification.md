Scassandra opens a second port for priming and activity capture. 

## Verifying Queries

http://host:adminPort/query is the endpoint for recorded queries.

A GET will give you a response that looks like:

> [{
>   "query": "SELECT * FROM system.schema_columns",
>   "consistency": "ONE"
> }, {
>   "query": "SELECT * FROM system.peers",
>   "consistency": "ONE"
> }, {
>   "query": "SELECT * FROM system.local WHERE key='local'",
>   "consistency": "ONE"
> }, {
>   "query": "use people",
>   "consistency": "ONE"
> }, {
>   "query": "select * from people",
>   "consistency": "TWO"
> }]

Where each object in the array contains the query text and the consistency. 

## Verifying Connections

http://host:adminPort/connection is the endpoint for recorded connections.

A GET will give you a response that looks like:

> [{
>   "result": "success"
> }, {
>   "result": "success"
> }, {
>   "result": "success"
> }]

Where the length of the array is the number of connections. Be aware most drivers make multiple connections so there is rarely a single connection.
