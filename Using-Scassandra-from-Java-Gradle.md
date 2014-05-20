To depend on the Java client for Scassandra using Gradle add the following two sections to your gradle build file.

Add the scassandra repo to your repositories:
```groovy
 repositories {
     maven {
         url "https://oss.sonatype.org/content/repositories/snapshots"
     }
 }
```

Once we have a tagged released version this won't be required.

Currently there is only a SNAPSHOT release.

Then add the Scassandra Java client to your test dependencies. The Java client has Scassandra has a transitive dependency.

```groovy
 dependencies {
     testCompile 'org.scassandra:java-client:0.1-SNAPSHOT'
 }
```
To see how to use Scassandra in your Java unit and integration tests see the following example project:

[Scassandra Java Example](https://github.com/chbatey/scassandra-example-java)

And particularly the ExampleDaoTest:

[Example JUnit test](https://github.com/chbatey/scassandra-example-java/blob/master/src/test/java/com/batey/examples/scassandra/ExampleDaoTest.java)