* Website: http://luvv.ie/
* Responsible: Gordon Guthrie gordon@hypernumbers.com @gordonguthrie @luvviescript, Andy Till kittyburrito@googlemail.com
* If you have any questions, send an e-mail to beam-community@googlegroups.com.

Ideas are listed in no particular order. Students providing their own ideas are also welcome!

### Idea #1: Mailbox

Brief explanation: The LuvvieScript runtime requires a message passing paradigm written over Web Workers - with a controller process reading messages from web workers and routing messages back to them whilst maintaining the basic mailbox infrastructure. This should work like the Erlang mailbox but for low numbers (9 to 15ish processes).

Expected results: a javascript library that provides mailbox messaging for a pool or web workers and which can spawn new web workers on request.

Knowledge prerequisites: Working Javascript - an understanding of how Erlang processes work (basic Erlang, not OTP).

Mentor: Gordon Guthrie

### Idea #2: Network transparency

Brief explanation: The aim is to bring the Browser (loosely) into the server-sider Erlang/OTP span of control. In order to do this browser-side javascript libraries that talk to a server-side component implemented as a Cowboy handler need to implement a OTP-ish API that lets a server-side process 'send a message' to a web worker on a particular client - and vice versa.

Expected results: A javascript library with corresponding Erlang Cowboy handler (Cowboy is a framework for writing web servers)

Knowledge prerequisites: Working Javacript and some basic Erlang

Mentor: Gordon Guthrie

### Idea #3: Offline-first term storage

Brief explanation: The aim is that LuvvieScript should be able to persist data locally and sync that data with server-side persistent storage. This requires building local storage with an Erlang-ish API that could use Idea #2 to talk to persistent storage on the server.

Expected results: A javascript local storage library with an Erlang-like interface that has basic caching algorithms and synching backed in (can be built on top of existing JS library solutions).

Knowledge prerequisites: Working Javascript and a basic understanding of Erlang (not OTP necessarily).

Mentor: Gordon Guthrie
