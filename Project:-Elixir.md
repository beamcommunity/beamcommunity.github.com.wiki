* Website: http://elixir-lang.org/
* Responsible: José Valim, Yurii Rashkovskii, Devin Torres
* If you have any questions, send an e-mail to beam-community@googlegroups.com.

Ideas are listed in no particular order. Students providing their own ideas are also welcome!

### Idea #1: Process monitoring

Brief explanation: Elixir is built on top of the Actor paradigm, which each Actor is called a Process in the Erlang VM parlance. Any Elixir software is made of many of those processes running concurrently exchanging messages between them. The goal of this project is to provide an application thats run in the browser that allows developers to inspect the processes running, their activity and trace the messages exchanged in between them.

Expected results: A web application that interacts with Elixir processes.

Knowledge prerequisites: Good knowledge with web development (HTML/JS), basic Elixir knowledge.

Mentor: José Valim, Yurii Rashkovskii.

### Idea #2: Windows support

Brief explanation: Many developers use Windows as their main Operating System and Elixir should provide proper support to those developers. The goal of this project is to ensure Elixir natively compiles on Windows and to provide a set of tools to developers who wish to precompile their projects on Windows. We should also provide conveniences to make it easy for Elixir developers to embed C code (via Erlang NIFs) into their mix projects.

Expected results: Elixir reliably running on Windows environment.

Knowledge prerequisites: Intermediate knowledge of build tools on Windows, basic Elixir knowledge.

Mentor: José Valim, Devin Torres, Alex Rønne Petersen, Dave Cottlehuber

### Idea #3: Calendar

Brief explanation: One important but difficult task developers around the world need to work with are related to times, dates and timezones. The goal of this project is to provide a set of functions that works against date and times, considering their timezones. We should be able to calculate dates, check their validity, calculate equivalency between timezones, add dates with time intervals and more. 

Expected results: A set of functions that work on date, time, datetime and timezones.

Knowledge prerequisites: Basic Elixir knowledge.

Mentor: José Valim, Devin Torres