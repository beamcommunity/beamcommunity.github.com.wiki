* Website: http://lasp-lang.org/
* Responsible: Christopher Meiklejohn
* If you have any questions, send an e-mail to beam-community AT googlegroups DOT com

Ideas are listed in no particular order. Students providing their own ideas are also welcome!

### Idea #1: Large-scale testing

Continue to grow our large-scale simulation framework in built around Kubernetes.  As you perform continued evaluations, identify areas where performance bottlenecks exist in the Erlang implementation and resolve these issues (if, time allows.)

We've already got a mechanized framework for running benchmarks, you just need to design the experiments, identify the issues, and propose solutions and present them to the team.

Expected results: 
* General improvements to Lasp and Partisan

Knowledge prerequisites: 
* Erlang
* CRDTs
* Kubernetes

### Idea #2: Improved documentation for Partisan

Help us document our partisan library (replacement for Distributed Erlang) in large-scale cloud applications.

Expected results: 
* Documentation

Knowledge prerequisites: 
* Erlang

### Idea #3: DHT on Partisan

Let's build a DHT library on Partisan that other libraries (such as Riak Core) can use to build upon.  Ideally, this DHT can be implemented on any of the Partisan backends, will be tested, and will be suited to replace many of the existing open-source implementations that are not complete or well-tested.

Expected results: 
* Design and implementation of DHT on the Partisan library

Knowledge prerequisites: 
* Erlang
* DHT (Chord, Dynamo, etc.)

### Idea #4: Scaling Riak Core

Help us evaluate our Partisan-enabled version of Riak Core (a widely used library used by the Riak database, Project FIFO, etc.), identify bottlenecks, and generally come up with designs and tests to scale Riak Core to infinity, and beyond!  

Expected results: 
* Tests that can identify and reproduce fixes for scalability bottlenecks.
* Proposed designs to work around these issues. (You'll work with Ph.D. students in the field to make these designs.)
* Implementation (if, time allows.)

Knowledge prerequisites: 
* Erlang
* Riak Core
* Distributed Systems