Server:
Take the snapshot off the version
Run: 
```
sbt publishM2 publishSigned 
```
to put into your local maven repo, this will also run all the tests.

Client:
Change to depend on the non-snapshot version
Commit + run:
```
 ./gradlew clean test release
```

Go to central sonatype and close + release.

Server: Commit, then upgrade to new snapshot, Commit

TODO: Find the equiv of the gradle release plugin for the server