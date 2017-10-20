To install Iguana you have the following options: 

* Using Docker
* Using git and maven

> Warning! we assume your are running your rabbitmq server on localhost, but its straight forward to change it as you will see.

#### Prerequisites

If you want to use docker, pleas install Docker and Docker Compose. 

Otherwise you need maven and Java 1.8.

No matter what you want to do, you still need a rabbitmq server running. 
Please install RabbitMQ and start a server. (This is not necessary if you start all modules at once using docker, see below)


You have to clone the repository at first.

```
git clone https://github/AKSW/IGUANA
```

#### web

##### Using docker

```
docker pull iguana/webcontroller:latest
docker run --net-host -e RABBIT_HOST=localhost iguana/webcontroller
```

##### Using the start script 

```
./start.sh -D -web localhost
```

or if you do not want to use docker

```
./start.sh -web localhost
```

##### manually, be aware that you need a JBoss Wildfly AS on port 9990 started

```
mvn clean package wildfly:deploy
```

#### Result Processor

##### Using docker

```
docker pull iguana/resultprocessor:latest
docker run --net-host -e RABBIT_HOST=localhost iguana/resultprocessor:latest
```

or if you want to use the live option

```
docker pull iguana/resultprocessor:live
docker run --net-host -e RABBIT_HOST=localhost iguana/resultprocessor:live
```


##### Using the start script 

```
./start.sh -D -rp localhost
# or using the live option
./start.sh -D -rpl localhost
```

* or if you do not want to use docker

```
./start.sh -rp localhost
```

```
./start.sh -rpl localhost
```


##### manually (you have to change the rabbitMQ host in the 'src/main/resources/iguana.properties')

```
mvn clean package
java -cp "target/lib/*" org.aksw.iguana.rp.MainController
```

#### The core

To start the core please use one of the following options:

##### Script

```
./start.sh -cc localhost
```

##### manually (you have to change the rabbitMQ host in the 'src/main/resources/iguana.properties')

```
mvn clean package
java -cp "target/lib/*" org.aksw.iguana.cc.MainController
```

#### All Modules at once

use the script as follows:

Using the Web and Resultprocessor with Docker (the rabbitmq host will then be called rabbit, you have to change this in the core: 'iguana.corecontroller/src/main/resources/iguana.properties')

```
./script -D -c
```

or if you do not want to use docker

```
./script -c
```