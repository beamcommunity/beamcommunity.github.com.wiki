* Website: http://zotonic.com
* If you have any questions, send an e-mail to beam-community@googlegroups.com.

List of preliminary ideas, to be sorted, extended and explained.


### Testability

Brief explanation: Make Zotonic more testable using meck and other techniques. 

Expected results: To have a substantial cover of the core using Travis-CI.

Knowledge prerequisites:

Mentor: Andreas Stenius (@kaos)


### Timezone support

Brief explanation: Add knowledge of timezones to the request context, make it possible to have timezones in calendars, and other date routines.

Expected results:

Knowledge prerequisites:

Mentor: Marc Worrell (@mworrell)


### Dropbox integration

Brief explanation: Allow import and export of texts, images, collections, and menu trees using Dropbox.

Expected results:

Knowledge prerequisites:

Mentor: Andreas Stenius (@kaos)


### Calendar synchronization

Brief explanation: Update mod_calendar to enable import/export of iCal events and synchronization with external calendars like Google Calendar.

Expected results:

Knowledge prerequisites:

Mentor:


### Markdown editor

Brief explanation: Add a choice of editor, currently we use TinyMCE for rich text and want to add an option to use markdown for input. This needs to be able to translate stored HTML to markdown if there is no markdown representation of the text.

Expected results: A plugable system which allows multiple input editors for the main content text.

Knowledge prerequisites:

Mentor: Arjan Scherpenisse (@acscherp)


### Cooperative editing

Brief explanation: We want to add cooperative editing of resources. This should use markdown for rich text editing. Currently, when multiple editors are editing the same page in the admin, unexpected results can happen. We'd like to see a collaborative editing feature for pages like `etherpad` and google docs offer.

Knowledge prerequisites: An understanding of various realtime protocols and some experience with the Zotonic admin interface

Mentor: Arjan Scherpenisse (@acscherp)


### Modules repository integration

Brief explanation: Admin interface to search/install/uninstall modules from http://modules.zotonic.com.

Expected results:

Knowledge prerequisites:

Mentor: Andreas Stenius (@kaos)
