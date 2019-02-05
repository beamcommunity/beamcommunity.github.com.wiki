* Website: http://erlang.org/
* Responsible: Brujo Benavides
* If you have any questions, send an e-mail to beam-community AT googlegroups DOT com

Ideas are listed in no particular order. Students providing their own ideas are also welcome!

### Idea #1: Erlang Code Formatter

> Implement a configurable code formatter in the style of the [Elixir Formatter](https://hexdocs.pm/mix/master/Mix.Tasks.Format.html) but for Erlang code.

**Expected results:** An Erlang application that formats code, published in [hex](http://hex.pm) and a rebar3 plugin that uses it to add a `rebar3 format` command that formats all the code in a project.

**Knowledge prerequisites:** Erlang. Knowledge about the Erlang AST and/or the modules `erl_syntax`, `erl_prettyptr`, etc… is a bonus.

**Possible Mentors:** Brujo Benavides


### Idea #2: Elvis Improvments

> [Elvis](https://github.com/inaka/elvis) is the Erlang linter (it's used through [rebar3 lint](https://github.com/project-fifo/rebar3_lint) and also on its own. There is an active developer community ([inaka](https://inaka.github.io) behind it, but there are 50 [open issues](https://github.com/inaka/elvis/issues). The project needs some grooming and several issues must be solved to finally get it to version 1.0.0.

**Expected results:** Elvis 1.0.0.

**Knowledge prerequisites:** Erlang. Knowledge about the Erlang AST is a plus.

**Possible Mentors:** Brujo Benavides and the Inaka community.