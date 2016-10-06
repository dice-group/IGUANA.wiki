This site should provide you a first impression on how to use IGUANA basically as well as a little glance at the complexity.

## Installation

As IGUANA is written in Java and built with Maven, it is very simple to install IGUANA. 
First you need to Download either the code and built IGUANA or Download already build zip Files.

### Download Code and built

Clone IGUANA into local folder

    git clone https://github.com/AKSW/IGUANA.git

Go into Local Repo and built with Maven

    cd IGUANA 
    mvn clean package


### Download build zip (recommend)

Instead of building the code itself you can download a zip file which contains 

* all used libraries
* the IGUANA jar
* a start script 

and unzip this file.

### Start IGUANA 

If you want to start IGUANA go into the directory where the lib folder with all of Iguana's dependencies as well as the IGUANA jar itself is located. 
should look like the following:

    user@host :/path/to/IGUANA/$ ls
    lib config.xml
    user@host :/path/to/IGUANA/$ ls lib
    .... iguana-x.y.z.jar ....

To start IGUANA simply use the following expression

    java -Xmx4g -cp "lib/*" org.aksw.iguana.benchmark.Main config.xml 

This will start IGUANA on your local java (make sure java is at least version 1.8) with 4GB Ram and all jars located in the lib folder (including iguana) as the classpath. 


## Configuration

So now we know how to donwload and start IGUANA, but what is the config.xml file and how do i configure it?
The config.xml file is the file which represent an IGUANA config. 
An IGUANA config is built out of the two Objects:

* Triplestores (Databases) which should be tested
* Suites (A Suite is the benchmark configuration itself, what should be tested on which triplestores, ...)

> WARNING! At the momenent IGUANA has a bug with several suites. It starts IGUANA for each suite "at the same time" instead of "in a row". Hence it is highly recommend to only use one suite per config.
 
Where as a Suite is also a Set of Objects:

* Testcases (which contains several Testcase Objects)
* The references to the triplestores (Stated above) which should be tested in this suite.
* A definition of a warmup phase
* A Set of datasets to benchmark on.

A Testcase is the defintion of one Benchmark on one triplestore at the time. It defines one Benchmark. 
this Benchmark will then be tested on each triplestore provided by the suite. 
One Suite can have several testcases but needs at least one embedded in the testcases object. 

For example:
Testcase A is the benchmark which tests query A and B against a triplestore 10 times 
Testcase B is the benchmark which tests query C and D against a triplestore for one hour.
Testcase C is the benchmark which let 16 threads request query A - D against a triplestore as well as updates the triplstore with changesets I and D for 10 minutes. 

The suite is: those testcases + the defintion of a warmup phase + the triplestores which should be tested + the datasets which should be loaded in the triplestores (Each dataset will be tested independet from the other datasets).

### Root Element
    <?xml version="1.0" encoding="UTF-8"?>
    <iguana xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      ....
    </iguana>

#### Databases
A Set of Database (Triplestore) defintions

     <databases>
         <database id="virtuoso" type="impl">
	     <endpoint uri="http://localhost:8890/sparql" />
	     <update-endpoint uri="http://localhost:8890/sparql-auth" /> 
             <user value="dba" />
             <pwd value="secret" />
	 </database>
         ...
         <database id="dbpedia" type="impl">
	     <endpoint uri="http://dbpedia.org/sparql" />
 	 </database>
         ...
    </databases> 

update-endpoint, user and pwd are optional

#### Suites 
     <suite>
         <graph-uri name="http://dbpedia.org" />
	 <random-function type="RandomTriple" generate="false">
	     <percent value="1.0" file-name="dbpedia2/" />
	     ...
        </random-function>
	<number-of-triples value="9"/>
	<warmup time="0" file-name="warmup.txt" />
	<test-db type="choose" reference="dbpedia">
            <db id="virtuoso" />
            ...
	</test-db>
		<testcases>
     <suite>

TODO explain

##### Testcase(s)
    <testcases testcase-pre="./testcasePre.sh %DBID% %PERCENT% %TESTCASEID%" testcase-post="./testcasePost.sh %DBID% %PERCENT% %TESTCASEID%">
        <testcase class="org.aksw.iguana.testcases.StressTestcase">
            <property name="sparql-user" value="1" />
            <property name="update-user" value="0" />
            ...
        </testcase>
         ...
    </testcases>

TODO explain 

## Implemented Testcases
### StressTestcase
TODO: what is StressTestcase
TODO: Table of name valueDomain incompatible with/preferred over


## Pre- & Post Testcase Hooks
What? stated above with scripts you get POWER

## Additional Features
TODO
### LogCluster
### Implementing own LogCluster
### QueryHandler
### Implementing own QueryHandler
### Implementing own Testcases
### DataGenerator
### Implementing own DataGenerator

