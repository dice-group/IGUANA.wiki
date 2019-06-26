# Iguana Modules

Iguana consists of two modules! 

1. Corecontroller: This will benchmark the systems 
2. Resultprocessor: This will receive each query execution time and will process it according to its configuration

Further on you need to install and start [RabbitMQ](https://www.rabbitmq.com/)

## CoreController

The Core controller will benchmark your system it should be started on the same machine your Triple Store is started
It will be started as a daemon process in the background and you can send a benchmark configuration to this module (see below)
It will start the benchmark according to the benchmark configuration and will send each query execution, if it succeded, failed, the time the query took and the query ID, to the Result Processor

## Result Processor

The result processor will be started as a daemon too. 
It has several configuration, mainly on how to store the results (as NTriple File or directly in a Triple Store) and the metrics, Query Mixes Per Hour (QMPH), Number of Queries Per Hour (NoQPH), Queries Per Second (QPS) which will also save the no of times the query were successfully (resp failed) executed, as well as the time (summed up) of the query executions and if possible the result size,  and Each Query Execution (EQE).

You can change these in the resultprocessor configuration file.

If you use the default configuration available by download, it will save QMPH, NoQPH and QPS to a file called results_{{DATE_RP_STARTED}}.nt


# Start Iguana

## Download
Please download the following files from the release available [here](https://github.com/dice-group/IGUANA/releases).

* iguana.corecontroller-X.Y.Z.jar
* iguana.resultprocessor-X.Y.Z.jar
* core.properties
* rp.properties
* start-iguana.sh
* send-config.sh

## Start

Use the start script 
```
./start-iguana.sh
```
Now the iguana processes are running in the background.

# Create your benchmark configuration

You can use the [basic configuration](https://github.com/dice-group/IGUANA/blob/master/iguana_basic.config) we provide and modify it to your needs.
For further information please visit our wiki at [Configuration](https://github.com/dice-group/IGUANA/wiki/config) and [Stresstest](https://github.com/dice-group/IGUANA/wiki/stresstest) also please visit our tutorial [here](https://github.com/dice-group/IGUANA/wiki/Tutorial-DBPSB-2012#create-the-configuration) 



# How to execute a benchmark using IGUANA: 

If you started Iguana, created your benchmark configuration and started your triple store as you want to test it (e.g. loaded with a dataset etc.) and all your files mentioned in the configuration are created:

```
./send-config.sh benchmark.config
```

assuming your benchmark configuration is called benchmark.config