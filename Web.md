If you started the web controller according to the [How To Start]() site you can access the frontend on [http://localhost:8085/iguana/](http://localhost:8085/iguana/)

The web frontend provides you with a 
* configuration creator
* sparql and graph executor
* Live Viewing of current executed Results

[![Iguana_Web1.png](https://s1.postimg.org/5t2172ctz3/Iguana_Web1.png)](https://postimg.org/image/82l1qjxkfv/)

## Configuration Creator
Iguanas configuration can be a little mess, so we provide you with an easy wizard which leads you through the steps of creating a configuration.

#### Connections
At first you have to add all your triple stores. E.g. A `virtuoso` instance on endpoint `http://localhost:8890/sparql`
and a `blazegraph` instance on `http://localhost:9999/blazegraph/query'. 

Further on you can add for each triple store the update endpoint. (currently passwords and user names are only on docker or the develop branch supported, and will be within the next update)

[![Iguana_Web8.png](https://s1.postimg.org/95ysdezyan/Iguana_Web8.png)](https://postimg.org/image/2yned9476j/)

If you finished adding all your triple stores you can proceed to the next view. 


#### Datasets and Generation
In this view you can add all your datasets. As currently no dataset generator is implemented (we will provide one soon) simply add your current dataset(s) and go ahead. 

 >  Warning! This means you have to care about uploading the dataset(s) yourself! 
[![Iguana_Web9.png](https://s1.postimg.org/6wfrtxffjj/Iguana_Web9.png)](https://postimg.org/image/9d208umbfv/)

#### Tasks
At last you can add all Tasks you want to test. 

Currently only the [Stresstest]() is implemented, but this task will hopefully provide everything you need. 

The Stresstest will provide the following mask: 

A Button named No Of Query Mixes, which can be pressed to change it to Time Limt and its value in no of mixes or ms. 

The Query Handler to use and the arguments of it.

The no of SPARQL and UPDATE Worker configurations. If you want to add 16 SPARQL workers you do not have to add 16 configurations as long as all SPARQL Workers should work the same. 

The SPARQL Worker has the the following parameters: 

The No Of Workers which should be created with this exact config (for example 16), the time out (ms) which tells the worker when to abort a query, the queries File Name with query instances or patterns (use the correct Query handler!), and the value for fixed and gaussian latency (which can simulate network latency). 


If you want to simulate 16 SPARQL Workers and 10 of them should be near the Server, 5 should be in the same continent and the last one has a ping where 56k Modems would be fast against, you can add 3 different configurations with different latencies.


The UPDATE Worker has the same parameters and two more. 
The Timer Strategy and the Update Strategy. (view [Archictecture]() for more infos)
  

At last the warmup can be defined with sparql queries (as a file) and updates (as file or path) and the time the warmup should take (in ms).

> Warning! ALL files have to be in the root directoy of the core. If your web frontend runs on a different machine than the machine which will test the triple stores, make sure the files are available on the machine!

[![Iguana_Web10.png](https://s1.postimg.org/54msz0wi33/Iguana_Web10.png)](https://postimg.org/image/8rscmjsakr/)
[![Iguana_Web11.png](https://s1.postimg.org/6epq5cewtr/Iguana_Web11.png)](https://postimg.org/image/5mcunlyb3f/)

If you added all your Tasks go ahed. 

#### Script Hooks
You can add Script Hooks. These will be executed before (resp. after) every task. 
No Parameters are allowed, but these will be provided
1. Dataset ID (name)
2. Connection ID (name)
3. Task ID

Add them if you want to and go on. 

#### Confirmation
You will see the whole configuration again. If it suites you go ahed and send it directly to the Core or download it and change it. (If you need a Pre and Post Script Hook, e.g. to start and stop the Server before every Task please add it to the downloaded config.)

[![Iguana_Web12.png](https://s1.postimg.org/3ngnx9sl27/Iguana_Web12.png)](https://postimg.org/image/3gdg1u6fmj/)

## SPARQL & Graph Executor
If your Result Processing Module will save the results into a triple store you can view the results with our sparql view. 

Simply add your triplestore (e.g. http://localhost:9999/blazegraph/query if you use the standard docker result processor) in the endpoint fomrular and either use one of our templates or select your own. 

You can further on go ahead and let the Results be shown as a bar or line chart (even donwload it as a pdf if you want to)
[![Iguana_Web5.png](https://s1.postimg.org/3ujvspeb27/Iguana_Web5.png)](https://postimg.org/image/1l0v97tkl7/)
[![Iguana_Web6.png](https://s1.postimg.org/9nou20446n/Iguana_Web6.png)](https://postimg.org/image/9k584ab1gr/)

You can download the Answer as either a CSV File (SELECT Queries) or NTriple Files (Construct and Describe Queries)

## Live Viewing
If your Result Processing Module supports live viewing, you can see the results her. you can select the queries which you want to show. 

The live viewing will then show (as bar charts) the QMPH, the QPS, and the No of. Queries/Query which could be executed. 

[![Iguana_Web3.png](https://s1.postimg.org/60jaeh5bnz/Iguana_Web3.png)](https://postimg.org/image/7osnbnvlu3/)
[![Iguana_Web4.png](https://s1.postimg.org/16uficnevz/Iguana_Web4.png)](https://postimg.org/image/6lsy0s2k9n/)