* Website: http://nerves-project.org/
* Responsible: Frank Hunleth, Justin Schneck
* If you have any questions, send an e-mail to beam-community AT googlegroups DOT com

Ideas are listed in no particular order. Students providing their own ideas are also welcome!

### Idea #1: Hardware regression test harness 

Nerves runs on BeagleBones, Raspberry Pis, and many other embedded systems, but currently does not have a system in place to automatically run regression tests on those platforms. This project is to help design a system and implement it for at least one board. The test harness should run unattended and be triggered automatically when changes are committed to Nerves GitHub repositories. Interesting challenges include making the system robust against changes that create unbootable software images. Time permitting, the system should be constructed so as to make it easy for individuals and companies to contribute hardware that participates in the regression tests.

Hardware to be provided as necessary. Specific hardware platform to be determined based on student experience and interest.

Expected results: 

Hardware regression test harness documentation and code integrated into Nerves and at least one working test harness.

Knowledge prerequisites: Basic Elixir, Linux. Familiarity with Raspberry Pi, Beaglebone, etc. very helpful.

Possible Mentors: Frank Hunleth