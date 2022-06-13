ELDependenci using the GitHub maven package as the maven registry. you may first need to check how to [install the package from github](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry#installing-a-package).

add the repository into your maven/gradle project.

```xml
<repository>
    <id>github</id>
    <url>https://maven.pkg.github.com/ELDependenci/eldependenci</url>
</repository>
```

then add the dependency based on your platform

For bukkit

```xml
<dependency>
    <groupId>org.eldependenci</groupId>
    <artifactId>eldependenci-bukkit</artifactId>
    <version>${latest.version}</version>
    <scope>provided</scope>
</dependency>
```

For bungeecord

```xml
<dependency>
    <groupId>org.eldependenci</groupId>
    <artifactId>eldependenci-bungee</artifactId>
    <version>${latest.version}</version>
    <scope>provided</scope>
</dependency>
```
