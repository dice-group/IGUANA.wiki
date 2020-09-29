## What is Iguana

Iguana is a HTTP and CLI read/write performance benchmark framework suite. 
It can stresstest HTTP get and post endpoints as well as CLI applications using a bunch of simulated users which will bombard the endpoint using queries. 
Queries can be antyhing. SPARQL, SQL, Text and anything else you can fit in one line. 


## Download

Please download the latest release at [https://github.com/dice-group/IGUANA/releases/tag/v3.0.0](https://github.com/dice-group/IGUANA/releases/tag/v3.0.0)

The zip file contains three files. 

* iguana-corecontroller-x.y.z.jar
* example-suite.yml
* start.sh

The example-suite.yml is a valid benchmark configuration which you can adjust to your needs using the [Configuration](Configuration) wiki.
 
## Start a Benchmark

Start Iguana with a benchmark suite (e.g the example-suite.yml) either using the start script

```bash
./start.sh example-suite.yml
```

or using java 11 if you want to give Iguana more RAM or in general set JVM options.

```bash
java -jar iguana-corecontroller-3.0.0.jar example-suite.yml
```
