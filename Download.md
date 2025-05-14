Library information can be found here [Maven Central](https://central.sonatype.com/search?q=javasteam) or [MVN Repository](https://mvnrepository.com/artifact/in.dragonbra)

Snaphots are located [here](https://central.sonatype.com/service/rest/repository/browse/maven-snapshots/in/dragonbra/).

If you get a `java.security.InvalidKeyException: Illegal key size or default parameters` exception when trying to encrypt a message you need to download the [Unlimited Strength Jurisdiction Policy Files](http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html) and place them under `${java.home}/jre/lib/security/`. See [this stackoverflow question](https://stackoverflow.com/questions/6481627/java-security-illegal-key-size-or-default-parameters).

**1. Add the snapshot repository to your build.**

Gradle
```groovy
repositories {
    maven {
        url 'https://central.sonatype.com/repository/maven-snapshots/'
    }
}
```

Maven
```xml
<repository>
  <id>snapshots-repo</id>
  <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
</repository>
```

**2. Add the JavaSteam dependency to your project.**

Gradle
```groovy
implementation 'in.dragonbra:javasteam:1.6.0-SNAPSHOT'
```

Maven
```xml
<dependency>
  <groupId>in.dragonbra</groupId>
  <artifactId>javasteam</artifactId>
  <version>1.6.0-SNAPSHOT</version>
</dependency>
```

**3. Add the appropriate cryptography dependency to your project. JavaSteam depends on this.**

Gradle (Choose one)
```groovy
implementation 'org.bouncycastle:bcprov-jdk15on:1.70'  // ANDROID OR NON-ANDROID
implementation 'com.madgag.spongycastle:prov:1.58.0.0' // ANDROID ONLY
```

Maven (Choose one)
```xml
<dependency> <!-- ANDROID OR NON-ANDROID-->
  <groupId>org.bouncycastle</groupId>
  <artifactId>bcprov-jdk15on</artifactId>
  <version>1.70</version>
</dependency>
<dependency> <!-- ANDROID ONLY -->
    <groupId>com.madgag.spongycastle</groupId>
    <artifactId>prov</artifactId>
    <version>1.58.0.0</version>
</dependency>
```

Or just download the binary files and include them in your project.