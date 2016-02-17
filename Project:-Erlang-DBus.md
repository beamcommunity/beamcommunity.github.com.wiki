* Website: https://github.com/lizenn/erlang-dbus
* Possible mentors: Jean Parpaillon
* If you have any questions, send an e-mail to beam-community AT googlegroups DOT com
A native erlang implementation of D-Bus.

D-Bus is now largely used in a lot of applications for language-independant, object-oriented RPC system.

The erlang platform needs an erlang native implementation.Ideally, we would like to propose this application as an OTP application.

Ideas are listed in no particular order. Students providing their own ideas are also welcome!

### Idea #1: Implements a D-Bus service behaviour

[D-Bus](https://dbus.freedesktop.org/doc/dbus-specification.html) is mostly used in a service provider/consumer style. The current implementation only allows consuming services. It should support exposing services.

At first, we could provide a `gen_dbus` behaviour that a module would implement for exposing services.
In a second step, a parse transform module would ease development of D-Bus service by simply annotating functions like, for instance, the [Python D-Bus implementation](https://dbus.freedesktop.org/doc/dbus-python/doc/tutorial.html).

#### Expected results: 

* functional `gen_dbus` behaviour 
* a parse transform allowing exposing erlang functions as D-Bus methods.

#### Knowledge prerequisites: 

* Linux, 
* Erlang, 
* service-oriented architectures

Possible Mentors: Jean Parpaillon