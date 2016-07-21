Processing steps are the units of work to be done in your plugin. Instead of implementing the business logic in the main Mojo class it is spread over several units by design which makes it more easy to build reusable, extensible and better testable components that can later be orchestrated independently.

Each processing step should handle a well-defined and clearly separated topic of the plugin's business logic. Ideally the step is also available to rollback its changes in case of an error. This would result in a plugin execution that is totally reversible if anything goes wrong. The state of the working directory (the project) and any external resources involved in the build process should be the same after rolling back the changes as it was beforehand.


Basic Implementation
--------------------
Processing Steps basically implement the interface `com.itemis.maven.plugins.cdi.CDIMojoProcessingStep` and declare at least their id through the annotation `@com.itemis.maven.plugins.cdi.annotations.ProcessingStep`. At this point it is possible to inject Maven parameters produced by the Mojo or other stuff as fields. The main work in implemented by the `execute` method which will be triggered automatically when the step is scheduled for execution.

The following example shows a simple processing step implementation that declares its id (test) as well as a short description. The step does not require Maven to be executed in online mode which is also stated as an annotation parameter. The boolean field `outputToConsole` is produced by the [sample Mojo](https://github.com/shillner/maven-cdi-plugin-utils/wiki/Getting-Started#3-let-maven-inject-parameters-and-components-into-your-mojo-and-provide-them-to-your-processing-steps) and will be injected here. CDI is able to inject not only beans but also primitives such as this boolean when using qualifiers to dispatch between different instances at runtime. In this case `@Named` is used as the qualifier annotation.

```java
@ProcessingStep(id = "test", description = "Executes unit test cases.", requiresOnline = false)
public class TestStep implements CDIMojoProcessingStep {
  @Inject
  @Named("outputToConsole")
  private boolean outputToConsole;

  @Override
  public void execute(ExecutionContext context) throws MojoExecutionException, MojoFailureException {
    // test execution logic is implemented here
  }
}
```


Rollback Of Processing Steps
----------------------------
As stated previously it is desirable that processing steps are able to fully rollback their processing results in case of an error. This requirement clearly applies only to steps that change resources that don't belong to the standard output of the build process which can easily be cleaned by Maven itself. This can be a POM modification, a file or folder copied to a shared network drive or even an SCM commit.

As the rollback implementation is fully optional to processing steps and because a step can provide several rollback methods that are triggered only under certain circumstances, the rollback methods are not part of the interface and must be declared through an annotation: `@com.itemis.maven.plugins.cdi.annotations.RollbackOnError`. The names of the rollback methods are not considered and those methods may or may not declare exceptions to be thrown.

```java
@RollbackOnError
public void rollback() {
  // The simplest rollback method possible.
  // This method will be invoked in all exceptional cases during the workflow processing.
}
```

```java
@RollbackOnError(MojoExecutionException.class)
public void revertChanges() {
  // A rollback method that will be activated only if a MojoExecutionException was caught during the workflow
  // processing.
}
```

```java
@RollbackOnError({MojoExecutionException.class, MojoFailureException.class})
public void rollback() {
  // A rollback method that will be activated only if one of the declared exceptions or any subclass of them
  // is caught.
}
```

```java
@RollbackOnError(MojoExecutionException.class)
public void rollback1(MojoExecutionException cause) throws AnyException {
  // Activated only if a MojoExecutionException or a subclass of it is caught.
  // Gets the actual cause injected.
  // Rollback methods can throw checked and unchecked exceptions.
}

@RollbackOnError(MojoFailureException.class)
public void rollback2(Throwable cause) throws AnyException {
  // The injected cause can also be of a supertype of the actual exception.
}
```

```java
@RollbackOnError
public void revert1(ExecutionContext context) {
  // Rollback methods can also get an ExecutionContext injected as a parameter which is the same context as
  // the one provided during the actual step execution.
}

@RollbackOnError
public void revert2(ExecutionContext context, Throwable cause) {
  // The injection of the excution context can also be combined with the rollback cause.
}

@RollbackOnError(MojoFailureException.class)
public void revert3(MojoFailureException cause, ExecutionContext context) throws MojoExecutionException {
  // The order of context and cause parameters does not matter.
}
```

### Rollback method signature condensed
* Naming of the mehtod is not important
* The visibility of the method does not matter (all declared methods are considered)
* Any return types are simply ignored (method should be void)
* A `RollbackOnError` annotation must be present (optionally declaring the trigger causes)
* The rollback method might declare thrown exceptions
* The method might take 0, 1 or 2 arguments
  * 1: The argument can either be the `ExecutionContext` or the cause which must be the caught exception or any of its supertypes
  * 2: One of the arguments must be the `ExecutionContext` and the other must be the caught exception or any of its supertypes (unordered)

### Invocation of rollback methods (AND)
* The step has already been processed as part of the processing workflow
* An exception was caught during workflow processing
  * The exception must be caused by the step itself or by a subsequent processing step
* The exception causes declared in the rollback annotation match the caught exception
  * Either there is no cause specified
  * Or the caught exception is assignable to at least one of the declared throwables


The ExecutionContext
--------------------
An `ExecutionContext` is in the primary execution method of the step as well as the rollback methods available. This context is mainly intended to be used by generic steps, so-called processing hooks, that can be deliverd independently from fully functional plugin implementations. Those hooks can then be used when overriding the default workflow of a plugin goal in order to extend its behavior. The context can truely also be used by standard step impelentations but developers are encouraged to use Maven's standard parameter-based configuration features instead.

### The Background
As stated above the main reason for the introduction of the processing context was to provide configuration data to generic steps (hooks) that are delivered separately and are thus not foreseen in the Mojo's configuration parameters. A hook can f.i. execute a shell command or a HTTP-based REST request for which it necessarily needs some configuration data. Some standard hook implementations can be found here: [shillner/maven-cdi-plugin-hooks](https://github.com/shillner/maven-cdi-plugin-hooks)

### Providing Configuration Data
Since the Mojo, whose workflow shall be overridden by adding a hook, does not know of the hook and its required configuration parameters the Mojo cannot provide any parameters for it coming from the POM configuration. Instead the configuration data is retrieved from appropriate system properties that can be passed when executing the Maven build. For each hook there can be two system properties, one for providing data for the main execution logic and one providing further data for a possible rollback execution of the step. Assuming the id of the step is `exec`, the following properties can be used:
* -Dexec=...
* -Dexec-rollback=...
When it is necessary to embed a hook into the workflow multiple times the hooks can be qualified to distinguish the at runtime. More about this in the [workflow section](https://github.com/shillner/maven-cdi-plugin-utils/wiki/The-Workflow-Format). Now it is also necessary to provide the respective data for each hook instance. Assuming that there are two instances of the exec hook, qualified by simply renumbering them, the workflow would contain the following entries: `exec[1]` and `exec[2]`. Data can then be passed in using the following system properties:
* -Dexec[1]=...
* -Dexec[1]-rollback=...
* -Dexec[2]=...
* -Dexec[2]-rollback=...

### The Context Data Explained