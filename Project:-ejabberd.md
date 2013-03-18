ejabberd is one of the most known Erlang project, developed since 2002 by [ProcessOne](http://www.process-one.net).


1. A project that would excite me would be to implement the buddycloud protocol in ejabberd. Buddycloud is an XMPP extension for building social networks.
Having worked a lot on concept of federated social networks, I would be very interested in participating in such effort, adding another feature set that would be 
More details here:
- HTTP API:https://buddycloud.org/wiki/buddycloud_HTTP_API
- XMPP part: https://buddycloud.org/wiki/XMPP_XEP
Both elements could be implemented in ejabberd.

2. I am a big fan of elixir and I am a big believer that making ejabberd extensible more easily would be something very valuable. There is plenty of room for improvements. The first that comes to mind is allow writing extensions and plugin using elixir. We would work together to make an even better / clearer API and make it easy to write very powerful modules using elixir.
Another area were Elixir + ejabberd could make sense is building a DSL for ejabberd configuration that would replace the existing and difficult to grap configuration file.
Maybe mixing the two is even possible, making ejabberd directly extensible from the configuration file with a proper mix of DSL granting both access to configuration patterns and behaviour oriented hooks.


3. Another project that would interest me very much is the ability to offer access to ejabberd feature through HTTP. It is possible to map a lot of the operation, semantic of XMPP on top of HTTP. You could for example browser chat rooms, pubsub nodes, etc using a rest interface. A lot could be done that way and it would open up a whole new range of use case of ejabberd to traditional web developers or to environnement where using XMPP directly is difficult.

4. We can also have a look at new XMPP Extension that are not yet in ejabberd but that would make sense to add. Something like federated Multi-User Chat Room might be interesting.
