* Website: http://zotonic.com
* Responsible: Marc Worrell, David de Boer, Maas-Maarten Zeeman
* If you have any questions, send an e-mail to beam-community AT googlegroups DOT com

Zotonic is the Erlang web framework and CMS. 

Zotonic is efficient, flexible, and powers dynamic websites with many visitors. All this without big powered servers. It is written in Erlang and used PostgreSQL as storage.

Ideas are listed in no particular order. Students providing their own ideas are also welcome!

### Idea #1: Attack & DDoS detection with counter measures

An efficient way to analyze incoming traffic and requests on patterns that might indicate abuse. This could be DDoS, password guessing, and other activities.

The matching should be using constant space and minimal overhead. An idea is to use *Data Sketching*, see https://queue.acm.org/detail.cfm?id=3104030

This should be done in a separate Erlang application that can be reused by other projects.

Expected results: Erlang application

Knowledge prerequisites: Erlang

Possible Mentors: Marc Worrell, Maas-Maarten Zeeman


### Idea #2: Zotonic as Plug for Phoenix

Phoenix is often used to get project quickly up and running. Only later it is realized that having full CMS capabilities is useful. Examples are adding different types of editable content, localization etc.

The idea here is to create a Plug that redirects all requests underneath a certain prefix (e.g. `http://example.com/cms/...` to Zotonic. Zotonic will then take over the request and handle it completely.

This can be accomplished by creating a *Plug*. Prerequisite is to use Zotonic 1.0 (OTP compatible) and a Cowboy 2 compatible version of Phoenix.

Expected results: Zotonic accessible via a Phoenix website

Knowledge prerequisites: Erlang, Elixir

Possible Mentors: Marc Worrell, David de Boer


### Idea #3: Generic job queue, scheduling, and distributed processing

Zotonic has many periodic and scheduled tasks. Some of these tasks are periodic (cleanup, polling), some are delayed tasks (reindex request), and other tasks (for example ffmpeg rendering of movies).

Idea is to implement a generic task queue, ideally as a separate Erlang application so that it is reusable for other projects.

The task queue should be able to distribute tasks over other Zotonic/Erlang servers. Examples of a task to distribute could be CPU intensive, like processing images or movies.

Machines should cooperate in the consumption of each others task queues, matching their capabilities and the resources needed by the tasks.

Expected results: Erlang application for distributed task queue handling

Knowledge prerequisites: Erlang

Possible Mentors: Marc Worrell, David de Boer


### Idea #4: Restoring and managing backups

There is a module to make periodic backups of the database. These are full database and file system dumps.

Right now these can be downloaded by an administrator of a site.

Idea is to make this better and more useful:

 * Enable system administrators to restore a backup
 * Use incremental backups, restore to more specific point in time
 * Have better periods for backups (monthly, weekly, last N days)

This should then be accessible via the *Zotonic Status Site*.

Expected results: Control pages on Zotonic Status Site for managing backups and databases.

Knowledge prerequisites: PostgreSQL, Erlang.

Possible Mentors: Marc Worrell, Maas-Maarten Zeeman


