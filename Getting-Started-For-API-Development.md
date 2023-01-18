first, add this repository URL to your maven project

From nexus (without authenication)
```xml
<repository>
   <id>groovier</id>
   <url>https://xuancat.app:8443/repository/java/</url>
</repository>
```

From github (with authentication)
```xml
<repository>
   <id>github</id>
   <url>https://maven.pkg.github.com/groovier-minecraft/groovier</url>
</repository>
```

then add the dependency

```xml
<dependency>
  <groupId>org.groovier</groupId>
  <artifactId>groovier-engine</artifactId>
  <version>${latest.version}</version>
</dependency>
```

To get started, you can

- check the javadocs

- check the source code of `groovier-plugin` for references


