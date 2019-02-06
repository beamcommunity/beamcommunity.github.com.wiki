* Website: https://www.erlang-solutions.com/products/mongooseim.html
* GitHub: https://github.com/esl/mongooseim/
* Responsible: Piotr Nosek, Michal Piotrowski, Mateusz Bartkowiak

MongooseIM is a robust and efficient chat (or instant messaging) platform aimed at large installations.

If you have any questions or want to suggest your own idea, send an e-mail to beam-community AT googlegroups DOT com.

### Idea #1: MongooseIM Webhook

Through its event based architecture MongooseIM allows (third-party) modules to interface with various kinds of internal behaviour and processing of stanzas. By exposing those events to configurable REST APIs, MIM flexibility could be made accessible to web based services as well and thus encourage wide spread adoption of XMPP integrated services within the web community.

Expected result: A module that lets external web based services register at internal hooks and routes and exposes the internal API of those calls respectively to those registered URLs.

Knowledge prerequisites: Erlang or any other functional language, REST/HTTP

Possible Mentors: Piotr Nosek, Michal Piotrowski

### Idea #2: Personal Eventing Protocol

[XEP-0163](https://xmpp.org/extensions/xep-0163.html) defines a protocol to broadcast state change events associated with an account. It enables an XMPP user account to function as a virtual publish-subscribe service, easing handling notifications associated with such an account.

MongooseIM server implements XEP-0163 in the [mod_pubsub](https://github.com/esl/MongooseIM/tree/master/src/pubsub) module.

Expected results:

Knowledge prerequisites: Intermediate Erlang

Possible Mentors: Piotr Nosek, Michal Piotrowski