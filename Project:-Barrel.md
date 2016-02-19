* Website: https://barrel-db.org/
* Possible mentors: Benoit Chesneau
* If you have any questions, send an e-mail to beam-community AT googlegroups DOT com

[Barrel](https://barrel-db.org) is a modern document-oriented database in Erlang focusing on data locality (put/match the data next to you) and P2P with an effort to maintain a compatibility with the Apache CouchDB API.

Ideas are listed in no particular order. Students providing their own ideas are also welcome!

### Idea #1: Implement an elixir backend for indexing and extend the database

Barrel provides a simple way to extend the database with your own modules by hooking them to the database events (database creation/deletion/updates, connections...). Each modules can subscribe to the events and register a callable that may return/modify the results. Additionally, secondary indexes can be created using functions accepting doc and returning a Key/Value tuple.  

For now functions and callable can only be written in Erlang or Javascript. The addition of Elixir to the list of supported language would allow more developers to extend barrel using a concurrent language.


Expected results: a prototype of a barrel node showing the usage of Elixir to index the documents and to hook to the database event.

Knowledge prerequisites: A knowledge of elixir is required to start the project. Example in other supported languages will be provided.

Possible Mentors: Benoit Chesneau

### Idea #2: implement a rabbitmq plugin 

All changes in the databases and indexes (updates, creations and deletions) can be retrieved in Barrel using the HTTP API. There are many usages for such a log. The replication in barrel is based on it. Having a way to send these changes via rabbitmq would open it to more applications and usages.

Expected results: a prototype of a plugin sending the events to  remote application using rabbitmq.

Knowledge prerequisites: A knowledge of Erlang is required. 

Possible Mentors: Benoit Chesneau
