first, add this repository URL to your maven project

```xml
<repository>
   <id>groovier</id>
   <url>https://nexus.pulogo.xyz/repository/mc-plugins/</url>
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


