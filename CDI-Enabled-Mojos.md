Implementing your plugin using this CDI injection approach you will quickly realize that the actual Mojo class is no longer the point where the music plays. You can rather see it as a kind of data container or data distributor. The main task that shall be handled by this class is being the entry point for the plugin when the appropriate goal is called as well as collecting data such as configuration parameters or components and providing them to your processing logic.

Outline Of A Mojo
-----------------
1. Create a class that extends `com.itemis.maven.plugins.cdi.AbstractCDIMojo` which is the base class for each CDI-enabled Mojo.
2. Annotate your class with Maven's standard Mojo annotation `@org.apache.maven.plugins.annotations.Mojo` and give it at least a name.
3. **Do not** override the `execute` method! This method is implemented by the base class and is responsible for the CDI container setup.
4. Let Maven inject the Mojo's configuration parameters and other Plexus components.


Produce Data To Be Injected Somewhere Else
------------------------------------------
Since your Mojo is only a data collector and distributor, you will have to provide data appropriately. In the context of CDI-based dependency injection this is done by producer fields or methods using the annotation `@javax.enterprise.inject.Produces`.

Unfortunately Maven also implements an own dependency injection based on CDI which ist far less powerful and requires more manual setup. But this is the reason why it is not possible to use the standard CDI annotations in the Mojo class, but only there. If you would, the Maven mechanism for DI would be triggered instead which will likely result in massive problems such as unresolvable injection points. To face this issue this library provides special replacements for the relevant CDI annotations:

1. Use `@com.itemis.maven.plugins.cdi.annotations.MojoInject` instead of `@javax.enterprise.inject.Inject` to inject beans into your Mojo class, f.i. as parameters of producer methods.
2. Use `@com.itemis.maven.plugins.cdi.annotations.MojoProduces` instead of `@javax.enterprise.inject.Produces` to mark a field as a CDI producer field or a method as a CDI producer method.

You can, and often must, also use CDI qualifiers for producers and later for injection points. This is necessary to dispatch between different beans of the same type or even differen primitives that can also be produced and injected. Here you can use standard CDI qualifiers such as simple annotations or parameterized annotations.


A Sample Mojo
-------------
```java
@Mojo(name = "test")
public class TestMojo extends AbstractCDIMojo {
  @Parameter(defaultValue = "${project}", readonly = true, required = true)
  @MojoProduces
  private MavenProject project;

  @Component
  @MojoProduces
  private RepositorySystem repoSystem;

  @Parameter(defaultValue = "true", property = "test.checkResults")
  @MojoProduces
  @Named("checkResults")
  private boolean checkResults;

  @MojoProduces
  private PluginDescriptor getPluginDescriptor() {
    return (PluginDescriptor) getPluginContext().get("pluginDescriptor");
  }

  @MojoProduces
  @MojoInject
  private TestAnalyzer createTestAnalyzer(AnalyzerStrategy strategy) {
    TestAnalyzer analyzer = new Testanalyzer(this.checkResults);
    analyzer.setStrategy(strategy);
    return analyzer;
  }
}
```