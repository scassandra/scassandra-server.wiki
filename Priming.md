Scassandra opens a second port for priming and activity capture. 

htt://host:adminPort/prime is the endpoint for priming. All primes are HTTP POSTs with the following JSON payloads:

## Priming a successful response:
> {
>   "when": { 
>     "query" :"select * from people"
>   },
>   "then": { 
>     "rows" :[{"name":"Chris", "age":"28"}, {"name":"Alexandra", "age":"24"}] 
>   }
> }

## Priming specific consistencies

> {
>   "when": { 
>     "query" :"select * from people"
>   },
>   "then": { 
>     "rows" :[{"name":"Chris", "age":"28"}, {"name":"Alexandra", "age":"24"}] 
>   }
> }

## Priming an unsuccessful response: 

By default the above priming primes for queries regardless of consistency.

> {
>   "when": { 
>     "query" :"select * from people",
>     "consistency" : ["ONE", "TWO"]
>   }, 
>   "then": { 
>     "result" : "read_request_timeout" 
>   }
> }

Where result can be:
* read_request_timeout
* write_request_timeout
* unavailable

## Priming column types:
> {
>   "when": { 
>     "query" :"select * from people"
>   },
>   "then": { 
>     "rows" :[{"name":"Chris", "age":28}, {"name":"Alexandra", "age":24}] ,
>     "column_types" : { "name" : "varchar" , "age": "int"}
>   }
> }

Where the types can be [CQL types](http://www.datastax.com/documentation/cql/3.1/cql/cql_reference/cql_data_types_c.html):
* ascii
* bigint
* blob
* boolean
* counter
* decimal
* double
* float
* int
* timestamp
* uuid
* varchar
* varint
* timeuuid
* inet

