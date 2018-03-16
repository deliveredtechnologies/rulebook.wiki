## Download RuleBook

```bash
git clone -b develop https://github.com/rulebook-rules/rulebook.git
```
## Build RuleBook

RuleBook requires both the Java 1.8 JDK (or higher) and Gradle 2.4 (or higher) for building the source code.

```bash
cd rulebook
gradle build
```

## Using RuleBook With Maven

To use the a RuleBook release, just add the release version to your pom.xml.

```xml
<dependency>
  <groupId>com.deliveredtechnologies</groupId>
  <artifactId>rulebook-core</artifactId>
  <version>0.9.1</version>
</dependency>
```

To use a RuleBook SNAPSHOT (Development) release, add the Sonatype SNAPSHOT repository to your pom.xml.

```xml
<repositories>
  <repository>
    <id>sonatype</id>
    <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
  </repository>
</repositories>
```

Then add the SNAPSHOT dependency to your pom.xml.

```xml
<dependency>
  <groupId>com.deliveredtechnologies</groupId>
  <artifactId>rulebook-core</artifactId>
  <version>0.10-SNAPSHOT</version>
</dependency>
```

## Using RuleBook With Gradle

To use the RuleBook release, just add the release version to build.gradle.

```groovy
compile: 'com.deliveredtechnologies:rulebook-core:0.9.1'
```

To use a RuleBook SNAPSHOT (Development) release, add the Sonatype SNAPSHOT repository to build.gradle.

```groovy
repositories {
    maven {
        url "https://oss.sonatype.org/content/repositories/snapshots"
    }
}
```

Then add the SNAPSHOT dependency to your build.gradle.

```groovy
compile: 'com.deliveredtechnologies:rulebook-core:0.10-SNAPSHOT'
```


