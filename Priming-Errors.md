# Type mismatch

If there is discrepancy between row values and their column types, scassandra-server responds with Bad Request response. The body of the response contains any such detected type mismatch.

Example request:
```json
{
   "when": { 
     "query" :"select * from fruits"
   },
   "then": { 
     "rows" :[
            {"name":"Orange", "weight_kg": "so light!", "due_date": "1399931804"}, 
            {"name":"Watermelon", "weight_kg":"5", "due_date": "last week"}
     ],
     "column_types" : { "name" : "varchar" , "weight_kg": "int", "due_date": "timestamp"}
   }
 }
```
Corresponding response:
```json
{
  "typeMismatches": [{
    "value": "so light!",
    "name": "weight_kg",
    "columnType": "int"
  }, {
    "value": "last week",
    "name": "due_date",
    "columnType": "timestamp"
  }]
}
```
