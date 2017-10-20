This page will show you how to configure the modules as well as how to create an Iguana Config which then can be executed with Iguana.

## Configure Modules
### Core

You can set the rabbitMQ Host name.


To define the rabbitMQ Host please add the following to the properties
```
iguana.consumer.host=localhost
```

### Web
You can set the rabbitMQ Host name and the templates with sparql queries to use

to define a template go into the directory src/main/resources and open the templates.properties file
add a template with
```
iguana.sparql.templates.YOUR_TEMPLATE_NAME=YOUR SPARQL QUERY
```

To define the rabbitMQ Host please add the following to the properties
```
iguana.consumer.host=localhost
```

### Result Processor
You can set the rabbitMQ Host name, the metrics which should be calculated and saved
as well as how and where to save the results

Further on if you want to use the live viewing option of the web controller you have to add
```    
iguana.rp.useLive=true 
```
to define which metrics should be used simply add the following line
to your properites
```
iguana.rp.metrics=metric1, metric2, ...
```
To define metric1, metric2 and so on simply add the following line
```
metric1.class=org.aksw.iguana.rp.metrics.impl.QMPHMetric
```

The following classes refer to the following Metrics

* QPS:	 org.aksw.iguana.rp.metrics.impl.QPSMetric
  
* QMPH:	 org.aksw.iguana.rp.metrics.impl.QMPHMetric  

* NoQPH: org.aksw.iguana.rp.metrics.impl.NoQPHMetric

* EQE:	 org.aksw.iguana.rp.metrics.impl.EachQueryMetric


To define the storages which should be used, add the following line
to your properties
```
iguana.rp.storages=storage1, storage2,...
```
To define the Storage please add the following
```
storage1.class=org.aksw.iguana.rp.storage.impl.TriplestoreStorage
storage1.constructorArgs=http://localhost:9999/blazegraph/sparql, http://localhost:9999/blazegraph/sparql
```

The following Classes refer to the following Storages

* TriplestoreStorage:	org.aksw.iguana.rp.storage.impl.TriplestoreStorage
	(You have to at least specify the endpoint and updateEndpoint of the triple store in the constructor arguments)

* FileStorage:		org.aksw.iguana.rp.storage.impl.FileStorage
	(optional: you can define the root directory of the stored CSV files)

* NTFileStorage:	org.aksw.iguana.rp.storage.impl.NTFileStorage
	(optional: you can specify the Ntriple file name)

For Further Information to the constructor Arguments, 
visit the JavaDoc: http://iguana-benchmark.eu/javadoc/index.html



To define the rabbitMQ Host please add the following to the properties

```
iguana.consumer.host=localhost
```

All three (iguana.rp.consumer, iguana.rp.metrics, iguana.rp.storages) 
have to be stated in the properties file somehow.