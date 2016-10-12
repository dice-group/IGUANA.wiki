# Choose the triplestores
Choose the triplestores you want to test. In the original 4 triplestores were tested, but in this tutorial we simply choose the following triplestores:

* [Virtuoso](https://github.com/openlink/virtuoso-opensource)
* [Fuseki](https://jena.apache.org/download/index.cgi)
* [Blazegraph](https://www.blazegraph.com/download/)

All 3 triplestores are easily to install (please visit their sites to install each of them)

# Download DBPSB Data

You can download all necessary data here: http://benchmark.dbpedia.org/ 

We will use the following files: 
* Queries2012.txt
* benchmark_10.nt.bz2
* benchmark_100.nt.bz2
* benchmark_50.nt.bz2  

Please download each and extract all of them. 

# Setup the triplestores
To setup RAM specific (and such) please visit the developer sites.

What you need is to upload the dataset. Each of those 3 TS have implemented Bulk Load scripts to easily upload big datasets. 
* For Virtuoso use the isql tool
* For Fuseki use the tdbloader
* Blazegraph describes it here: https://wiki.blazegraph.com/wiki/index.php/Bulk_Data_Load

At first you should upload benchmark_10.nt to each triplestore. If each triplestore is filled with the data. you need to make a backup. 

Lets make a directory backup_10/ and in this directory for each triplestore a subdirectory with the name of the TS.
and copy all the data (for example: virtuoso has a directory called db/) into the triplestore specific folder.
Do this for each dataset.

## Virtuoso backup
1. Start Virtuoso
2. Start isql 1112 (change port if changed in configuration)
3. execute following commands:
    commit();
    checkpoint();
    commit();
    checkpoint();
4. close isql 
5. copy whole db folder (assuming you did not change the database folders in the configuration) into desired location.    

## Fuseki backup 
Assuming you initialized Fuseki with the Database DS, there will be a directory called DS in the fuseki installation path. Copy the whole folder into the desired location

## Blazegraph backup
Simply copy the blazegraph.jnl file to the desired location. 


We should now have a directory structure like this:

    backup_10 
        fuseki
            DS
        virtuoso
            db
        blazegraph
    backup_50 
        fuseki
            DS
        virtuoso
            db
        blazegraph
    backup_100
        fuseki
            DS
        virtuoso
            db
        blazegraph

# Create the configuration
TODO

## Create a pre and post testcase hook
We will do a little bit of scripting here, to stop each triplestore and start  the triplestore which is on the line to test, as well as feed the triplestore with the correct dataset backup. 
This will not be explained, but provided. Still you may need to change the paths to the triplestores to execute the scripts. 

### pre.sh
    ./post.sh 
    if [ "$1" = "virtuoso" ]
    then
        if [ "$2" = "1.0" ]
        then
            cp -r ./backup_100/virtuoso/db/* ./virtuoso/db/
        elif [ "$2" = "0.5" ]
        then
            cp -r ./backup_50/virtuoso/db/* ./virtuoso/db/
        elif [ "$2" = "0.1" ]
        then
            cp -r ./backup_10/virtuoso/db/* ./virtuoso/db/
        fi
        ./virtuoso/bin/virtuoso-t +configfile ~./virtuoso/virtuoso.ini
    elif [ "$1" = "fuseki" ]
    then
        if [ "$2" = "1.0" ]
        then
            cp -r ./backup_100/fuseki/DS/* ./fuseki/DS/
        elif [ "$2" = "0.5" ]
        then
            cp -r ./backup_50/fuseki/DS/* ./fuseki/DS/
        elif [ "$2" = "0.1" ]
        then
            cp -r ./backup_10/fuseki/DS/* ./fuseki/DS/
        fi
        cd ./fuseki/
        ./fuseki-server --update --loc=DS /ds > fuseki.out 2>&1 &
        cd ..
    elif [ "$1" = "blazegraph" ]
    then
        if [ "$2" = "1.0" ]
        then
            cp ./backup_100/blazegraph/blazegraph.jnl ./blazegraph/
        elif [ "$2" = "0.5" ]
        then
            cp ./backup_50/blazegraph/blazegraph.jnl ./blazegraph/
        elif [ "$2" = "0.1" ]
        then
            cp ./backup_10/blazegraph/blazegraph.jnl ./blazegraph/
        fi
        java -server -jar -Xmx16g ./blazegraph/blazegraph.jar >  blazegraph.out 2>&1 &

### post.sh 
    ps -ef | grep "virtuoso-t" | grep -v grep | awk '{print $2}' | xargs kill -9
    ps -ef | grep "fuseki" | grep -v grep | awk '{print $2}' | xargs kill -9
    ps -ef | grep "blazegraph" | grep -v grep | awk '{print $2}' | xargs kill -9

# Run Iguana
Simply run now: 

    java -cp "lib/*" org.aksw.iguana.benchmark.Main config.xml 