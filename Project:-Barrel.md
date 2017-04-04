* Website: https://barrel-db.org/
* Possible mentors: Benoit Chesneau
* If you have any questions, send an e-mail to beam-community AT googlegroups DOT com

[Barrel](https://barrel-db.org) is a modern document-oriented database in Erlang focusing on data locality (put/match the data next to you) and P2P.


Ideas are listed in no particular order. Students providing their own ideas are also welcome!

### Idea #1: Web UI administration

Barrel propose a simple console and HTTP interface to manage the databases but no Web interface is available yet Such UI could helps to discover nodes, setup replication tasks, shows the metrics, manage databases, .. 

Expected results: a prototype adding a WEB UI administration to barrel as a Single Page Application using simple frameworks like [vue.js](https://vuejs.org) or [Elm](http://elm-lang.org) .

Knowledge prerequisites: Knowledge of Erlang, web developments.

Possible Mentors: Benoit Chesneau

### Idea #2: implement a rabbitmq plugin 

All changes in the databases and indexes (updates, creations and deletions) can be retrieved in Barrel using the HTTP API. There are many usages for such a log. The replication in barrel is based on it. Having a way to send these changes via rabbitmq would open it to more applications and usages.

Expected results: a prototype of a plugin sending the events to  remote application using rabbitmq.

Knowledge prerequisites: A knowledge of Erlang is required. 

Possible Mentors: Benoit Chesneau

### Idea 3: add discovery capabilities  to barrel.

Provides a way to discover Barrel nodes on Internet or in your current and setup automatic replications tasks. Such replication tasks could be setup based on the node content and other metadata.

Expected results: provides a prototype to setup replications tasks based on the barrel node discovery. Such prototype could eventually be based on any GOSSIP protocol or DNS

Knowledge prerequisites: Erlang, DNS.

Possible Mentors: Benoit Chesneau


### Idea #3: Add quickcheck testing

[QuickCheck](http://www.quviq.com/products/erlang-quickcheck/) is a library for random testing of program properties. Testing automatically barrel using quickcheck would help to improve its code quality. 

Expected results: automates the testing of the barrel code.

Knowledge prerequisites: Quickcheck lite or [Quickcheck-CI](http://quickcheck-ci.com) will be used for the tests. A knowledge or Erlang is required.

Possible Mentors: Benoit Chesneau

### Idea #5: add windows support.

Provides a way to build a Barrel database node for supported Windows platforms.

Expected results: being able to use Barrel on windows.

Knowledge prerequisites: windows build, erlang build using erlang.mk or rebar 3.

Possible Mentors: Benoit Chesneau