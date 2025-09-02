# SNAPSHOT
* Checkout master branch
* Add `-SNAPSHOT` to the version number
* Run `./gradlew clean build`
* Then run `./gradlew publishToSonatype`

Snapshots should be listed [here](https://central.sonatype.com/service/rest/repository/browse/maven-snapshots/in/dragonbra/)

# RELEASE
* Checkout master branch
* Make sure to remove `-SNAPSHOT` from the version number
* Run `./gradlew clean build`
* Then run `./gradlew publishToSonatype closeSonatypeStagingRepository`

* Go to https://central.sonatype.com/ and log in.
* Then select `Publish` or to to https://central.sonatype.com/publishing
* Validate the staging is correct. 
* Select `Publish`
