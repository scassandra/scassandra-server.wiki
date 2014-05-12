# Type mismatch

If there is discrepancy between row values and their column types, scassandra-server responds with Bad Request response. The body of the response contains any such detected type mismatch.

Example request:
```json
{
   "when": { 
     "query" :"select * from fruits"
   },
   "then": { 
     "rows" :[{"name":"Orange", "colour": 234}, {"name":"Watermelon", "colour":"green"}],
     "column_types" : { "name" : "varchar" , "colour": "varchar"}
   }
 }
```
Corresponding response:
```json
{
  "typeMismatches": [{
    "value": 234,
    "name": "colour",
    "columnType": "varchar"
  }]
}
```
