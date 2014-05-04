# HowTo: Prime the cluster name 

If your application verifies the cluster name on connection you'll need to prime the cluster name. 
The Java Datastax Driver looks in the system.local table for the clustername. This method has only been tested with the Java Datastax driver so may not work for others. If it doesn't work raise an issue and we'll fix it.

```json
{
  "when":{"query":"SELECT * FROM system.local WHERE key='local'"},
  "then":{"rows": 
     [{ "cluster_name":"ACCluster",
        "partitioner":"org.apache.cassandra.dht.Murmur3Partitioner",
        "data_center":"dc1",
        "rack":"rc1",
        "tokens":["1743244960790844724"],
        "release_version":"2.0.1"}],
        "result":"success","column_types":{"tokens":"set"}}}
```

The reason you need to prime more than just the cluster_name is that the Java Driver expects these fields to be there if there is a row in the system.local table and throws an IllegalArgumentException is they are missing. 

To get the value of cluster with the Java driver you call the following on your cluster:
```java
cluster.getMetadata().getClusterName()
```
Don't be fooled by the getClusterName on the cluster object. That is the name you built the object with.