An `ExecutionContext` is in the primary execution method of the step as well as the rollback methods available. This context is mainly intended to be used by generic steps, so-called processing hooks, that can be deliverd independently from fully functional plugin implementations. Those hooks can then be used when overriding the default workflow of a plugin goal in order to extend its behavior. The context can truely also be used by standard step impelentations but developers are encouraged to use Maven's standard parameter-based configuration features instead.


The Background
--------------
As stated above the main reason for the introduction of the processing context was to provide configuration data to generic steps (hooks) that are delivered separately and are thus not foreseen in the Mojo's configuration parameters. A hook can f.i. execute a shell command or a HTTP-based REST request for which it necessarily needs some configuration data. Some standard hook implementations can be found here: [shillner/maven-cdi-plugin-hooks](https://github.com/shillner/maven-cdi-plugin-hooks)


Providing Configuration Data
----------------------------
Since the Mojo, whose workflow shall be overridden by adding a hook, does not know of the hook and its required configuration parameters the Mojo cannot provide any parameters for it coming from the POM configuration. Instead the configuration data is retrieved from appropriate system properties that can be passed when executing the Maven build. For each hook there can be two system properties, one for providing data for the main execution logic and one providing further data for a possible rollback execution of the step. Assuming the id of the step is `exec`, the following properties can be used:

* `-Dexec=...`
* `-Dexec-rollback=...`

When it is necessary to embed a hook into the workflow multiple times the hooks can be qualified to distinguish the at runtime. More about this in the [workflow section](https://github.com/shillner/maven-cdi-plugin-utils/wiki/The-Workflow-Format). Now it is also necessary to provide the respective data for each hook instance. Assuming that there are two instances of the exec hook, qualified by simply renumbering them, the workflow would contain the following entries: `exec[1]` and `exec[2]`. Data can then be passed in using the following system properties:

* `-Dexec[1]=...`
* `-Dexec[1]-rollback=...`
* `-Dexec[2]=...`
* `-Dexec[2]-rollback=...`


The Context Data Explained
--------------------------