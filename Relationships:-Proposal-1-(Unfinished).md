##Proposal 1: Relationships Extension

An extension to manage relationships within Symphony CMS.

Relationships should be `Section` based in origin, not `Field` based as `Field` based relationships have too many points of failure and are limited in their abilities.

###The Proposal

Entries should relate to other entries, by `Sections`, using `RelationshipManager`, `Relationship` and `RelationshipUI` classes. These classes remove the need to manage relationships with `Fields`, although leaving `Fields` to handle relationships if they choose to.

The interface for this way of handling relationships will be drawer based to allow saving space, and having it out of the way until it is needed or even required.

####Relationship Workflow

While creating a `Section`, Click the 'Relationships' button in the actions area. The Drawer will slide in from the right and present options for creating relationships.

Click the 'New' button to show a panel containing options. Options are greyed out until the previous one is completed.

Options are:

1. Section - Pick a Section to relate to.
2. Type - Choose the type of relationship you wish to create.
   - *Explanations of types can be found in Relationships Terminology.*
   - Belongs To.
   - Has One.
   - Has Many.
   - Has One Through (visible when another relationship already exists).
   - Has Many Through (visible when another relationship already exists).
   - Has Many and Belongs To Many.
3. Fields - Choose the fields you want to be visible in the relationship.
   - *Like how the SBL currently shows a list of e.g. a 'Name' field.*
4. Relationship UI - Choose an installed UI to visualise the relationship at either end.
   - *A Relationship UI will have custom options available to it.*
  
While adding `Entries` to a `Section`, 

####Details



###Symphony Classes

####extension.driver functions

To add.

####RelationshipManager

	lib/class.relationshipmanager.php

A class to manage relationship objects


####Relationship

	lib/class.relationship.php
	
A class to create relationship objects


####RelationshipUI

	lib/class.relationshipui.php
	
A class to provide base for RelationshipUIs

This class will create a visual interface for displaying relationship data.


####fieldShowRelationship

	fields/field.showrelationship.php
	
A class to provide a Field like object to display relationships in Sections.

This Field like object will act as a wrapper for calling in and selecting a related Section's Entries.