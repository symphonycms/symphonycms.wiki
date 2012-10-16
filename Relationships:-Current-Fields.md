Symphony has relationship fields already. List them here and add what we like, don't like about each.

This should end up as a post-mortem to pull code from each field into the new concept.

###The Select Box Field

* Base core field for relationships.
* Uses field to field implementation.
* Does not relate on IDs but rather static text values.
* Can have static values and dynamic values, all saved as text not IDs.

###The Select Box Link Field

* Base core field for ID based relationships.
* Uses field to field implementation.
* Relates with IDs to maintain relationship if value changes.

###The Select Box Link Field Combo

We need the developer to comment here.

###The Select Box Link Field Plus

* Extends SBL with additional features.
* Uses field to field implementation.
* Adds limiting to parent created children.
* Better UI for new entries than SSM (@designermonkey's opinion).
* Very JS heavy, and still flawed in respect of implementation.

###The Reference Link Field
###The Pages Field (Page Select Box)
###The Bi-Link Field
###The Subsection Manager

* Broken in 2.3
* @nilshoerrmann wishes to deprecate ASAP as is very code heavy.