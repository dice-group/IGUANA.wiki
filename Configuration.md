## Overview

The Configuration explains Iguana how to execute your benchmark. It is divided into 5 categories

* Conenctions
* Datasets
* Tasks
* Storages
* Metrics

Additionally a pre and post task script hook can be set. 

The configuration has to be either in YAML or JSON. Each section will be detailed out and shows configuration examples. At the end the full configuration will be shown. 
For this we will stick to the YAML format, however the equivalent JSON is also valid and can be parsed by Iguana.

### Connections

Every benchmark suite can execute several connections (e.g. an HTTP endpoint, or a CLI application). 
A connection has the following items

* name - the name you want to give the connection, which will be saved in the results.
* endpoint - the HTTP endpoint or CLI call. 
* updateEndpoint - If your HTTP endpoint is an HTTP Post endpoint set this to the post endpoint. (optional)
* user - for authentication purposes (optional)
* password - for authentication purposes (optional)

To setup an endpoint as well as an updateEndpoint might be confusing at first, but if you to test read and write performance simultanously and how updates might have an impact on read performance, you can set up both.

For more detail on how to setup the CLI call look at [Implemented Workers](Implemented-Workers). There are all CLI Workers explained and how to set the endpoint such that the application will be run correctly.

Let's look at an example: 

```yaml
connections:
  - name: "System1"
    endpoint: "http://localhost:8800/query"
  - name: "System2"
    endpoint: "http://localhost:8802/query"
    updateEndpoint: "http://localhost:8802/update"
    user: "testuser"
    password: "secret"
```

Here we have two connections: System1 and System2. System1 is only setup to use an HTTP Get endpoint at http://localhost:8800/query. System2 however uses authentication and has an update endpoint as well, and thus will be correctly test with updates (POSTs) too. 

### Datasets

Pretty straight forward. You might want to test your system with different datasets (e.g. databases, triplestores etc.) 
If you system does not work on different datasets, just add one datasetname like

```yaml
datasets:
  - name: "DoesNotMatter"
```

otherwise you might want to benchmark different datasets. Hence you can setup a Dataset Name, as well as file. 
The dataset name will be added to the results, whereas both can be used in the task script hooks, to automatize dataset load into your system. 

Let's look at an example: 

```yaml
datasets:
  - name: "DatasetName"
    file: "your-data-base.nt"
  - name: "Dataset2"
```

### Tasks

### Storages

### Metrics

### Task script hooks

To automatize the whole benchmark workflow, you can setup a script which will be executed before each task, as well as a script which will be executed after each task. 

To make it easier, the script can get the following values

* dataset.name - The current dataset name
* dataset.file - The current dataset file name if there is anyone
* connection.name - The current connection name
* taskID - The current taskID

You can set each one of them as an argument using brackets like `{{connection}}`. 
Thus you can setup scripts which will start your system and load it with the correct dataset file beforehand and stop the system after every task. 

Let's look at an example:

```yaml
preScriptHook: "/full/path/{{connection}}/load-and-start.sh {{dataset.file}}"
postScriptHook: "/full/path/{{connection}}/stop.sh"

```

### Full Example

```yaml
connections:
  - name: "System1"
    endpoint: "http://localhost:8800/query"
  - name: "System2"
    endpoint: "http://localhost:8802/query"
    updateEndpoint: "http://localhost:8802/update"
    user: "testuser"
    password: "secret"

datasets:
  - name: "DatasetName"
    file: "your-data-base.nt"
  - name: "Dataset2"

tasks:
  - className: "Stresstest"
    configuration:
      #timeLimit is in ms
      timeLimit: 3600000
      queryHandler:
        className: "InstancesQueryHandler"
      workers:
        - threads: 2
          className: "SPARQLWorker"
          queriesFile: "queries.txt"
          timeOut: 180000
  - className: "Stresstest"
    configuration:
      noOfQueryMixes: 1
      queryHandler:
        className: "InstancesQueryHandler"
      workers:
        - threads: 2
          className: "SPARQLWorker"
          queriesFile: "queries.txt"
          timeOut: 180000

preScriptHook: "/full/path/{{connection}}/load-and-start.sh {{dataset.file}}"
postScriptHook: "/full/path/{{connection}}/stop.sh"


metrics:
  - className: "QMPH"
  - className: "QPS"
  - className: "NoQPH"
  - className: "NoQ"
  - className: "AvgQPS"

storages:
  - className: "NTFileStorage" 
  #optional
  - configuration:
      fileName: "results-of-my-benchmark.nt"
```