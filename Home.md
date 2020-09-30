## Welcome to the Iguana wiki!

This wiki is currently under construction to adjust the needs of version 3.0.0
During this phase pages will be removed and changed so they won't work with any version prior 3.x 
However the wiki is archived for version 2 at [Wiki 2.x archive](http://iguana-benchmark.eu/iguana-wiki-2.x.zip)


> This Wiki will be abandoned and the documentation can be found at [http://iguana-benchmark.eu/docs/3.0.0](http://iguana-benchmark.eu/docs/3.0.0)



This wiki will help you benchmark your HTTP endpoints (such as your Triple store) using Iguana and help you extend Iguana to your needs.
It is split into two main points

* Usage
* Development

In **Usage** you will find everything on how to execute a benchmark with Iguana and how to configure the benchmark to your needs. 
It further provides details on what tests Iguana is capable of.
A Tutorial will finally guide you through all steps broadly which you can use as a quick start. 

In **Development** you will find everything you need to know in case that Iguana isn't sufficient for your needs. It shows how to extend Iguana to use your metrics or your specific benchmark test

### Usage

* [Getting Started](Getting-Started) - What is Iguana and How to download and execute a benchmark using it. 
* [Architecture](Architecture-Usage) - Provides a basic understanding how Iguana is working.
* [Configuration](Configuration) - How to configure Iguana.
* [Implemented Tests]() - What test cases are implemented.
* [Implemented Workers]() - What HTTP and CLI endpoints are testable. 
* [Tutorial]() - A complete tutorial using triple stores.
* [Result File]() - How to read the result file.

### Development

* [Architecture]() - What is the internal workflow of Iguana
* Extend Iguana - What and how to extend.
  * [Metrics]() - How to add your own result metric
  * [QueryHandler]() - Does your queries need a certain instantiation?
  * [LanguageProcessor]() - Tells Iguana how to read HTTP responses and analyze queries. 
  * [Tasks]() - Add your own Benchmark test. If the stresstest isn't sufficient.
  * [Worker]() - HTTP Get and Post won't work. Your CLI application does things differently? Add your own worker then.

Have exciting Evaluations!