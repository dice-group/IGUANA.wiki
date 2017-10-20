[![RP Workflow](https://s1.postimg.org/99u19ygx4f/RP_workflow.png)](https://postimg.org/image/92qteiuror/)

The Result Processor will be started as a standalone module. 

It opens a RabbitMQ Consumer and will then wait for an Experiment Task Start Tag. 
This tag indicates that the core started a Task and the Result Processor has to prepare itself for the arriving execution results. 

Every Result which was executed inside the core will be send to the Result Processor which then will add the results to the defined metrics (KPIs). 
The Metrics will then process the results and save them according to their definition. 

If the Experiment Task is finished the Result Processor will receive a Experiment Task End Tag and will close the Metrics.
The generated results of the metrics will then be send to the Storages which are defined

The Storages will then save the results according to their definition. 
Further on they will save all the Meta Data the actual Task provides.
(e.g. The number of one query mix)

### Metrics
The implemented Metrics are

If you want to add your own Metric (KPI) solution pleas check the how to extend Metrics page

### Storages
The implemented Storages are

If you want to add your own Storage solution pleas check the how to extend Storages page