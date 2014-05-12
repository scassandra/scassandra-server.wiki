#Priming Queries
```
POST on http://[host]:[admin-port]/prime-query-single 
```
is the endpoint for priming. The post body should contain the following JSON payload:

## Successful response
```json
 {
   "when": { 
     "query" :"select * from people"
   },
   "then": { 
     "rows" :[{"name":"Chris", "age":"28"}, {"name":"Alexandra", "age":"24"}] 
   }
 }
```

## Specific consistencies

```json
 {
   "when": { 
     "query" :"select * from people",
     "consistency" : ["ONE", "TWO"]
   },
   "then": { 
     "rows" :[{"name":"Chris", "age":"28"}, {"name":"Alexandra", "age":"24"}] 
   }
 }
```
## Unsuccessful response:

By default the above priming primes for queries regardless of consistency.

```json
 {
   "when": { 
     "query" :"select * from people"
   }, 
   "then": { 
     "result" : "read_request_timeout" 
   }
}
```

Where result can be:
* read_request_timeout
* write_request_timeout
* unavailable

## Column types

By default all column types are varchars. To specify a specific column type add the column_types object to your then object.

```json
 {
   "when": { 
     "query" :"select * from people"
   },
   "then": { 
     "rows" :[{"name":"Chris", "age":28}, {"name":"Alexandra", "age":24}] ,
     "column_types" : { "name" : "varchar" , "age": "int"}
   }
 }
```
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

## Errors when priming

When priming for the same query with different consistencies be sure that two different primes do not overlap. E.g One prime for query X for consistencies ONE and TWO and another for the same query X with consistency TWO. This will result in the following error message and a HTTP 405.

```json
{ "errorMessage":"Conflicting Primes", "existingPrimes": ...}
```

## Seeing your existing primes

```
GET on http://host:adminPort/prime-query-single 
```

This will include a list of all primes you have sent to the server with the defaults filled in.

#Priming Prepared Statements

```
POST on http://[host]:[admin-port]/prime-prepared-single 
```
Priming prepared statements is more complex than queries as the types of the variables need to be defined and the types of the columns in the result. If you fail to provide either the variable_types or column_types everything defaults to varchar.

## Successful response

Here is an example of priming both the types of the variables (the ?s) and the column types in the result.

```json
{
   "when":{
      "query":"insert into people(ascii, blob, boolean, timestamp, 
uuid, varchar, timeuuid, inet) = (?,?,?,?,?,?,?,?,?)"
   },
   "then":{
      "rows":[
         {
            "timestamp":1399894697382,
            "uuid":"88f816c6-aa25-4fe4-bb49-1524ebf85f57",
            "timeuuid":"e91c80a0-d9c9-11e3-8992-e99062196964",
            "ascii":"ascii",
            "boolean":true,
            "inet":"127.0.0.1",
            "varchar":"varchar",
            "blob":"0x"
         }
      ],
      "variable_types":[
         "ascii",
         "blob",
         "boolean",
         "timestamp",
         "uuid",
         "varchar",
         "timeuuid",
         "inet"
      ],
      "column_types":{
         "timestamp":"timestamp",
         "uuid":"uuid",
         "timeuuid":"timeuuid",
         "ascii":"ascii",
         "boolean":"boolean",
         "inet":"inet",
         "varchar":"varchar",
         "blob":"blob"
      }
   }
}
```

Drivers will use the variable_type information to process it when you come to executed your preparaed statement. The Java Driver will throw an exception if what you pass to bind fails to match the types of what Cassandra indicated the ?s types were.

The order if the types in the variable_types array should match the order of the ?s in the query.

## Unsuccessful response:

Just like queries you can prime unsuccessful responses for prepared statements.

```json
 {
   "when": { 
     "query" :"select * from people where name = ?"
   }, 
   "then": { 
     "result" : "read_request_timeout" 
   }
}
```

Where result can be:
* read_request_timeout
* write_request_timeout
* unavailable
