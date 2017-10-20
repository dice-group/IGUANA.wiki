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
stresstest.constructorArgs=
```