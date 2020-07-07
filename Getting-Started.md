# Navigation
- [Using ODS]()
- [Creating an ODS file](#creating-an-ods-file)
# Using ODS
There are many ways to use ODS in your project.
## 1) Apache Maven
You can use Apache Maven to include ODS in your project.
There are two version of ODS you can use: Releases, and Snapshots.  
  
Releases are stable, production ready, builds of ODS.  
Snapshots are development builds of ODS.  
It is highly recommended that you use the latest release version of ODS.  
### Releases
To use the latest release version put the following in your pom.xml:
```xml
<repository>
    <id>Ryandw11</id>
    <url>https://repo.thevideogamevillage.com/repository/maven-releases/</url>
</repository>

<dependency>
  <groupId>me.ryandw11</groupId>
  <artifactId>ods</artifactId>
  <version>{version}</version>
</dependency>
```
`{version}` is the latest version of ods. [The latest version can be found here](https://github.com/ryandw11/ODS/releases).  
### Snapshots
To use snapshot builds of ods put the following in your pom.xml:
```xml
<repository>
    <id>Ryandw11-SNAPSHOT</id>
    <url>https://repo.thevideogamevillage.com/repository/maven-snapshots/</url>
</repository>

<dependency>
  <groupId>me.ryandw11</groupId>
  <artifactId>ods</artifactId>
  <version>{version}</version>
</dependency>
```
`{version}` is the snapshot version you want to use. [A list of versions can be found here.](https://repo.thevideogamevillage.com/#browse/browse:maven-snapshots:me%2Fryandw11%2Fods).

## 2) Gradle
Coming Soon
## 3) Fat Jar
You can also just included the pre-compiled ODS jar into your project.  
Pre-compiled jars are only available for releases of ODS. [You can find the download for the jar here](https://github.com/ryandw11/ODS/releases)

# Creating an ODS file.
Creating an ods file is very simple, you just simply construct the `ObjectDataStructure` class with the file and compression option.
```java
ObjectDataStructure ods = new ObjectDataStructure(new File("example.ods"), Compression.GZIP);
```
### Compression Options
Compression just reduces the size of the file. There is zero difference between compression types for the most part.  
Please see the page on internal notes for possible differences in memory usage.  
`NONE` - There is zero compression.  
`GZIP` - Compression using GZIP.  
`ZLIB` - Compression using ZLIB.  