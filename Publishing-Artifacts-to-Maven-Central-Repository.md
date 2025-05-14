# SNAPSHOT
* Checkout master branch
* Add `-SNAPSHOT` to the version number
* Run `./gradlew clean build`
* Then run `./gradlew publishToSonatype`

Snapshots should be listed [here](https://central.sonatype.com/service/rest/repository/browse/maven-snapshots/in/dragonbra/)

# RELEASE (Untested since OSSRH sunset)
* Checkout master branch
* Make sure to remove `-SNAPSHOT` from the version number
* Run `./gradlew clean build`
* Then run `./gradlew publishToSonatype` **or** `./gradlew publishToSonatype closeAndReleaseSonatypeStagingRepository`

If you choose `./gradlew publishToSonatype closeAndReleaseSonatypeStagingRepository`, this will close and release it automatically. 

If you choose `./gradlew publishToSonatype`, then finish the following:

*  Go to https://central.sonatype.com/ and log in.
*  Go to `Staging repositories`
*  Select repo and **close**.
*  Once checking requirements is done, (refresh, )select and **release** it.