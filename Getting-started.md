Currently there is no binary release of Scassandra. If you aren't working with maven or gradle then you need to download and assemble the executeable jar manually. To do this clone the project then run "sbt assembly". If you don't know about sbt then wait for the binary release coming soon!

The server is an executable jar file and can be started with the following command:

`java -jar cassandra_server_stub.jar`

The default ports are:
* Cassandra Binary Port: 8042
* Admin/Priming Port: 8043

To override the ports pass in the binary port followed by the admin port e.g:

`java -jar cassandra_server_stub.jar 1234 5678`



