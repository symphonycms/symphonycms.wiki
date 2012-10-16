##Current Behaviour

1.	**Symphony's current handling is to allow fields to do all the relationship work.**
	
	There are lots of functions that have been redone in each field to allow for relationships between entries and sections. These functions need to be identified and moved into new over-arching classes.
	
2.	**Symphony's UI allows for creation of related entries already, I believe however that it is not really understood by the current relation fields.**
	
	Users can link through to related sections from index pages of sections. The related section is displayed filtered to only show the related entries.
	
	Creating an entry from this filtered view pre-populates the related fields within the entry. The UI for this is not great and not intuitive at the moment. Fixes are in place to better this a little, also issues are raised for other problems with the UI.

##The Underlying Problem

Currently Symphony CMS has a problem with `Object` Relationships in that there is no underlying logic to how relationships should work. Many of the developers have an understanding of `ORM`, but due to the way Symphony's architecture works, there is currently no way of handling this at a core level. There are of course many functions throughout the core and in many extensions which try and handle this problem, and do it adequatley to some degree, but still fail in the larger scale.

The main problem is not the core itself, but how the developers and users have had to interpret the terminology of the Symphony CMS Framework, and how it interacts with itself. It seems that the problem is being discussed with the viewpoint of using only the existing `Objects` available in the framework, with maybe the addition of another `Manager`.

When looking at `ORM` problems, or lack of `ORM` in a pre-existing framework, developers need to be aware of the limitations afforded by the technologies in use. A framework that is built on a tabular relational database will force developers to think within it's defined terms of what can and can't be done with relationships; One `Object` relates to another by a unique key. We have to surpass this thinking if we want to move Symphony CMS forward into a stronger system for `ORM`.


##How Do We Create This?

Some will think I've worded this wrong, and the title should be **How Do We Fix This?** Well, we won't be 'fixing' anything, we will be 'creating' the right way of doing it, in respect of Symphony CMS. Fixing things means changing the current way of working and causing possible breaking changes. I favour slow deprecation over breaking.

My interest in data and it's relationships has led me to looking at Graph Databases, albeit not in great detail. A graph database has a very interesting way of looking at relating `Objects`. Every relationship is a separate object in itself. The only way for us to adequately solve our dilemma here is to understand this simple thing. A `Relationship` is itself an `Object`.

Graph database relationships are distinguished by types, so a relationship would be an `Object` of type `Relationship` and subtype `FriendOf` for example. We already have the first layer of that typing, as `Object` of type `Relationship` and subtype of… That's where we currently stop with the new way of thinking.

But we don't have to! We've already discussed as a working group what we want to try and achieve with our work here, and that is to be able to have the underlying logic sorted by the core, and be able to apply different `RelationshipUI`s on top of the logic for visually handling the relationships, so we have our subtype there, the `RelationshipUI`.

So, first thing to do is update the **Symphony Terminology** to reflect this.

-	A `Manager` (plural `Managers`) is responsible for `Objects` of it's type throughout Symphony CMS.
-	An `Object` (plural `Objects`) is a generalisation of one of the following terms which denote it's type.
	-	A `Relationship` (plural `Relationships`) is a definition of a relationship type and it's rules for relating `Sections`.
	-	A `Section` (plural `Sections`) is a is a schema of `Fields` and is a container of one or more `Entries`.
	-	An `Entry` (plural `Entries`) is comprised of one `Field` or more.
	-	A `Field` (plural `Fields`) is the container of granular data within an `Entry` and defined in the schema of a `Section`.

-	A `Relationship` is an `Object` like a `Section`.
-	Each `Relationship` requires a `RelationshipUI`, to visually display the relationship.

There has been much discussion about what level we need to maintain these relationships. Currently Symphony CMS has few `Fields` which do this work via a core database table and some association logic in the `SectionManager`, using the following logic.

-	`Entries` relate to other `Entries` by way of `Fields`.
-	A `Field` in a `Section` relates to one or more `Sections` using a `Field` as a key to allow the relationship of `Entries` to other `Entries`.

As agreed by the majority of the working group, we must move away from this very limiting way of maintaining relationships. Each field does it slightly differently, with lots of repeated code.

So we need to start to implement this in the core, and allow for backwards compatibility of existing methods of relating `Entries`. We also need to follow the architecture of the framework, using `Managers` and `Objects`, so some new classes are required.

-	`RelationshipManager` like the existing `Managers`, will be responsible for all objects of it's type in Symphony.
-	`Relationship` like existing `Objects`, is a base of functions for relationships.
-	`RelationshipUI` is a base for how relationships will be displayed.

##Suggestions (for current core)

These are suggestions being made to the core (see this as a notes section for quick fixes and ideas).

-	To allow the current UI to be used for creation and editing of related entries, provide another url-param to prevent rendering the navigation, header and footer, and only display the entries table. Kind of how SBL+ works, but not using JS to strip out unwanted HTML (see Issue #1456 for reference).

-	When editing an entry from a filtered view, pre-populated fields should either be `disabled`, or be rendered with an extra class to allow easy targeting by css, `prefilled` for instance. This would allow control over creation of child entries.