* Website: http://elixir-lang.org/
* Responsible: José Valim, Andrea Leopardi, Michał Muskała
* If you have any questions, send an e-mail to beam-community AT googlegroups DOT com

Ideas are listed in no particular order. Students providing their own ideas are also welcome!

### Idea #1: Port ExDoc to Elm

[ExDoc](http://github.com/elixir-lang/ex_doc) is a tool that generates documentation for Elixir projects. It currently provides many features at the Javascript level which could be ported to [Elm](http://elm-lang.org/). The end goal is to remove markup concerns from the ExDoc backend and handle those as well as the existing JavaScript logic, directly from Elm.

Expected results: A branch of ExDoc which uses Elm instead of JavaScript for the dynamic features

Knowledge prerequisites: Basic Elixir, Intermediate Elm

Possible Mentors: José Valim

### Idea #2: Elixirbench

Implement a website that receives web-hook notifications from GitHub and run benchmarks against multiple Elixir and Erlang versions. Similar but much simpler in scope to [RubyBench](https://rubybench.org/).

Expected results: A deployed application that receives web-hook notifications and perform known benchmarks

Knowledge prerequisites: Intermediate Elixir, Intermediate web development

Possible Mentors: José Valim
