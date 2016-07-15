CDI-based Dependency Injection for Maven Plugin Development
===========================================================
The following pages will give a detailed overview over the basic concepts and their implementations as well as some usage examples and suggestions.

Usage
=====
Simply add the following dependency to your Maven plugin and start implementing your Mojos.
```xml
<dependency>
  <groupId>com.itemis.maven.plugins</groupId>
  <artifactId>cdi-plugin-utils</artifactId>
  <version>3.1.2</version>
</dependency>
```
Your Mojos must extend the abstract class [AbstractCDIMojo](https://github.com/shillner/maven-cdi-plugin-utils/blob/master/src/main/java/com/itemis/maven/plugins/cdi/AbstractCDIMojo.java) and **must not override the method execute()** since this method is implemented by the base class and which will bootstrap the dependency injection container at this point.

Where Next?
===========
**TODO: link to subpages!**