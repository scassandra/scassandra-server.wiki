Currently there is no binary release of Scassandra. If you aren't working with maven or gradle then you need to download and assemble the executeable jar manually. To do this clone the project then run "sbt assembly". If you don't know about sbt then wait for the binary release coming soon!
```
sbt assembly
```

The server is an executable jar file and can be started with the following command:
```
java -jar cassandra_server_stub.jar
```
The default ports are:
* Cassandra Binary Port: 8042
* Admin/Priming Port: 8043

To override the ports / log level use the following java properties:
```
-Dscassandra.binary.port=1234 
-Dscassandra.binary.port=4566 
-Dscassandra.log.level=DEBUG
```

E.g
```
java -jar  -Dscassandra.binary.port=1234 -Dscassandra.binary.port=4566 -Dscassandra.log.level=DEBUG cassandra_server_stub.jar
```





