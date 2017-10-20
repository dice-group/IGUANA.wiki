### About
The Stresstest aims to simulate a real case scenario.
It tries to challenge the triple store by flooding it with as many queries and updates as possible from several Users.

This shows which triple store can handle an high amount of request by several users while updating over a specific amount of time and which not. 

The Stresstest can be completly configured and thus provides everything from a simple baseline with one user and only sparql queries to the worst nightmare of the developers, several sparql users all different but complex queries with different network latency and timeouts while several users try to update the triple store.

[![Stesstest_overview.jpg](https://s20.postimg.org/x931vzhsd/Stesstest_overview.jpg)](https://postimg.org/image/5yhqo2evd/) 

### Configure
Assuming you add your tasks as follows
```properties
iguana.cc.tasks=stresstest,...
```

you can define the stresstest as follows

```properties
stresstest.class=org.aksw.iguana.tp.tasks.impl.stresstest.Stresstest
stresstest.constructorArgs=...
```
#### Constructor Parameters
The following arguments can be added

| Parameter | Example | Value | Description | Prohibitive Parameters |
| --- | --- | --- | --- | --- |
| timeLimit | `stresstestArg.timeLimit=360000` | Long | The time limit the stresstest took in ms | noOfQueryMixes |
| noOfQueryMixes | `stresstestArg.noOfQueryMixes=1000` | Long | The no of quer mixes the stresstest should be end after | timeLimit |
| warmupTime | `stresstestArg.warmupTime=60000` | Long | The warmup time before the task will be executed in ms | - |
| warmupQueries | `stresstestArg.warmupQueries=warmupQueries.txt` | filename | The queries for the warmup (one query per line) | - |
| warmupUpdates | `stresstestArg.warmupUpdates=warmupUpdates.txt` | file/pathname | The updates for the warmup (either a path with updates/file or updates/line as file | - |
| queryHandler | `stresstestArg.queryHandler=org.aksw.iguana.tp.query.impl.PatternBasedQueryHandler` |  | see QueryHandler | - |
| workers | `stresstestArg.workers=workerConfig1, workerConfig2` | String Array of Worker Configuratios to use (one string is a variable to another String array) | The Worker Configuratiosn which should be used (see SPARQLWorker and UPDATEWorker Configuration) | - |

##### QueryHandler
The QueryHandler will be a String Array where the first parameter is the class name of the queryHandler and the second to last are the constructor arguments.

There are two implemented Query Handlers at the moment
* InstanceBasedQueryHandler: org.aksw.iguana.tp.query.impl.InstanceBasedQueryHandler
* PatternBasedQueryHandler: org.aksw.iguana.tp.query.impl.PatternBasedQueryHandler

both do not have any constructor arguments

##### SPARQLWorker Configuration

| Parameter | Example | Value | Description | Prohibitive Parameters |
| --- | --- | --- | --- | --- |
|  |  |  |  | - |

##### UPDATEWorker Configuration

| Parameter | Example | Value | Description | Prohibitive Parameters |
| --- | --- | --- | --- | --- |
|  |  |  |  | - |

#### Example 
```properties
stresstest.constructorArgs=stresstestArg.timeLimit,stresstestArg.warmupTime,stresstestArg.warmupQueries,stresstestArg.warmupUpdates,stresstestArg.workers,stresstestArg.queryHandler

#end restricition
stresstestArg.timeLimit=360000
#stresstestArg.noOfQueryMixes=1000

#warmup
stresstestArg.warmupTime=60000
stresstestArg.warmupQueries=warmupQueries.txt
stresstestArg.warmupUpdates=warmupUpdates.txt

stresstestArg.workers=sparqlConfig1, sparqlConfig2, updateConfig1
sparqlConfig1=
sparqlConfig2=
updateConfig1=

stresstestArg.queryHandler=org.aksw.iguana.tp.query.impl.InstanceBasedQueryHandler
# or if your Query handler has Constructor Arguments
# stresstestArg.queryHandler=org.example.com.MyQueryHandler, arg1, arg2,...
```