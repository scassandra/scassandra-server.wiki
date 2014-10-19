Server:
Take the snapshot off the version
Run sbt publishM2 to put into your local maven repo, this will also run all the tests.

Client:
Change to depend on the non-snapshot version
Run all the tests

Server:
Run sbt publishSigned

Client:
Change version to non-snapshot and run uploadArchives

Go to central sonatype and close + release.

Client and server: Commit, then upgrade to new snapshot, Commit