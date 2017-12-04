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

```bash
git clone https://github.com/dice-group/IGUANA
```

#### web

##### Using docker

```bash
docker pull iguana/webcontroller:latest
docker run --net=host -e RABBIT_HOST=localhost iguana/webcontroller
```

##### Using the start script 

```bash
./start.sh -D -web localhost
```

or if you do not want to use docker

```bash
./start.sh -web localhost
```

##### manually, be aware that you need a JBoss Wildfly AS on port 9990 started

```bash
mvn clean package wildfly:deploy
```

#### Result Processor

##### Using docker

```bash
docker pull iguana/resultprocessor:latest
docker run --net=host -e RABBIT_HOST=localhost iguana/resultprocessor:latest
```

or if you want to use the live option

```bash
docker pull iguana/resultprocessor:live
docker run --net=host -e RABBIT_HOST=localhost iguana/resultprocessor:live
```


##### Using the start script 

```bash
./start.sh -D -rp localhost
# or using the live option
./start.sh -D -rpl localhost
```

* or if you do not want to use docker

```bash
./start.sh -rp localhost
```

```bash
./start.sh -rpl localhost
```


##### manually (you have to change the rabbitMQ host in the 'src/main/resources/iguana.properties')

```bash
mvn clean package
java -cp "target/lib/*" org.aksw.iguana.rp.MainController
```

#### The core

To start the core please use one of the following options:

##### Script

```bash
./start.sh -cc localhost
```

##### manually (you have to change the rabbitMQ host in the 'src/main/resources/iguana.properties')

```bash
mvn clean package
java -cp "target/lib/*" org.aksw.iguana.cc.MainController
```

#### All Modules at once

use the script as follows:

Using the Web and Resultprocessor with Docker (the rabbitmq host will then be called rabbit, you have to change this in the core: 'iguana.corecontroller/src/main/resources/iguana.properties')

```bash
./script -D -c
```

or if you do not want to use docker

```bash
./script -c
```

## Troubleshooting

If you use the docker-compose without the script please keep in mind to create the iguana network first

```
docker network create iguana
```