# Mochalog: SWI-Prolog in Java Applications 

Using [Mochalog](https://github.com/ssardina/mochalog), one can make use of SWI Prolog inside Java systems.

The main motivation behind Mochalog was in fact to make SWI Prolog available in [SARL](http://www.sarl.io/) agent systems, so that agents have a more powerful belief framework (instead of just plain Java).


## Prerequisites

* [SWI Prolog](http://www.swi-prolog.org/) (>7.4.x) with [JPL](http://www.swi-prolog.org/pldoc/doc_for?object=section(%27packages/jpl.html%27)) Bidirectional interface with Java (package `swi-prolog-java` in Linux)
* [Mochalog](https://github.com/ssardina/mochalog), a rich bidirectional interface between the Java Runtime and the SWI-Prolog interpreter inspired by JPL.
    * Can be obtained automatically via Maven automatically from Github repository via JitPack: <https://jitpack.io/#mochalog/mochalog>.




## Setup

If in **Windows**, ensure that the environment variable `SWI_HOME_DIR` is set to the root directory of your installed version of SWI-Prolog. However, I have not tested the install in Windows so...

If in **Linux**:

* Latest package versions at <http://www.swi-prolog.org/build/PPA.txt> 
* JPL is provided via package `swi-prolog-java` (interface between Java and SWI) installed. This will include library `libjpl.so` (e.g., `/usr/lib/swi-prolog/lib/amd64/libjpl.so`)
* Extend environment variable `LD_LIBRARY_PATH` to where `libjpl.so` is located (e.g., `/usr/lib/swi-prolog/lib/amd64/` in Linux).
```shell
   export LD_LIBRARY_PATH=/usr/lib/swi-prolog/lib/amd64/:$LD_LIBRARY_PATH 
```
* Extend environment variable `LD_PRELOAD` for system to pre-load `libswipl.so` (check [this post](https://answers.ros.org/question/132411/unable-to-load-existing-owl-in-semantic-map-editor/) and [this one](https://blog.cryptomilk.org/2014/07/21/what-is-preloading/)) about library preloading):
```shell
   export LD_PRELOAD=libswipl.so:$LD_PRELOAD 
```
* Presumably, no need to setup `CLASSPATH` or `SWI_HOME_DIR`.

In ECLIPSE, these environment variables should be defined in the corresponding RUN AS configuration (and check "Append environment to native environment"):
	
## Dependency in POM file

Mochalog can be configured automatically in your application as dependency via JitPack:

```xml
    <properties>
        <!-- Mochalog framework version -->
        <mochalog.version>f03a9d1</mochalog.version>
        ...
    </properties>

    <repositories>
        <!-- JitPack used for remote installation of dependencies from Github and Bitbucket -->
        <repository>
            <id>jitpack.io</id>
            <name>JitPack Repository</name>
            <url>https://jitpack.io</url>
        </repository>
   </repositories>

   <dependencies>
        <!--  Mochalog interface for SWI-Prolog -->
        <dependency>
            <groupId>com.github.ssardina</groupId>
            <artifactId>mochalog</artifactId>
            <version>${mochalog.version}</version>
        </dependency>
        ...
   </dependencies>
```


## An Example

Here is some example code of its use within a SARL agent system:

```java
import io.mochalog.bridge.prolog.PrologContext
import io.mochalog.bridge.prolog.SandboxedPrologContext
import io.mochalog.bridge.prolog.query.Query

// Set-up Prolog knowledgebase
var prolog_kb : PrologContext
val beliefSpace = String.format("swiplayer")
prolog_kb = new SandboxedPrologContext(beliefSpace)
prolog_kb.importFile("src/main/prolog/masssim_coordinator.pl") // newest version

// Assert percepts in the KB
prolog_kb.assertFirst("percepts(@A, @I, @S)", agentName, agents.get(agentName).step, percepts.toString)

// Querying one solution - Tell the KB to process last percept
agents.keySet().forEach([ agentName : String |
	prolog_kb.askForSolution(Query.format("process_last_percepts(" + agentName + ")"))
])

// Querying all solutions - Report percepts available in the KB
val query = Query.format("percepts(Agent, Step, Percepts)")
for (solution : prolog_kb.askForAllSolutions(query))
{
	System.out.format("Information for agent %s on step %d\n", solution.get("Agent").toString(),  
                   solution.get("Step").intValue)
}
```