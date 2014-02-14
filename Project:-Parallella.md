* Responsible: Erlang Solutions Ltd
* If you have any questions, send an e-mail to beam-community@googlegroups.com

### Project: Work Stealing Scheduling on the Parallella

Brief explanation:

The Parallella is a 16 or 64 core computer developed by Adapteva to be highly energy efficient. It was designed to execute parallel programs with high performance.

Somewhat ironically, programming parallel programs on the Parallella is an arduous task due to having to program the cores individually and at a low level of abstraction.

A concurrent model based on Cilk was developed in order to alleviate the task of writing parallel programs on the Parallella. Initially, a work stealing scheduler was implemented for run of the mill x86 multi core machines in order to ensure that the scheduler worked as expected and delivered high performance.

The project involves learning about the Parallella programming model and primitives, porting the scheduler to the board and developing some simple code examples in order to demonstrate its applicability to real world problems.

Expected results:

* Port of a Cilk based work stealing scheduler to the Parallella
* Unit tests which demonstrate that the functionality works as expected
* Examples of usage of the basic primitives in order to write parallel
 programs.

Knowledge prerequisites:

The student is expected to have some familiarity with concurrent abstractions 
(spawn / send / receive) and an advanced understanding of the C programming 
language. 

Mentors: Luca Favatella / Edward Tate
