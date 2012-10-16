#Symphony Relationship Terminology

A good understanding of this section is a must for understanding relationships. The reader may have previously heard these terms, and heard their description in a different manner and context. The terms listed are described in the context of Symphony CMS.

###General Terminology

-	`ORM` means Object Relational Model/Modelling.


###Symphony Terminology

-	A `Manager` (plural `Managers`) is responsible for `Objects` of it's type throughout Symphony CMS.
-	An `Object` (plural `Objects`) is a generalisation of one of the following terms which denote it's type.
	-	A `Section` (plural `Sections`) is a schema of `Fields` and is a container of one or more `Entries`.
	-	An `Entry` (plural `Entries`) is comprised of one `Field` or more.
	-	A `Field` (plural `Fields`) is the container of granular data within an `Entry` and defined in the schema of a `Section`.


###Relationship Types

The first list is how relationships are seen by standard ORMs. The second list is defining how they will be seen by Symphony ([borrowing from Rails](http://guides.rubyonrails.org/association_basics.html)).

####Types of `Objects` in Relationships

-	A `sibling` (plural `siblings`) is an `Object` that has a `one-to-one` relationship with another `Object`.
-	A `parent` (plural `parents`) is an `Object` that has ownership in it's relation to other `Objects`.
-	A `child` (plural `children`) is an `Object` that is owned in it's relation to other `Objects`.

####ORM Relationship Types

-	`one-to-one` means one `Object` can relate to only one other `Object` as `siblings`.
-	`one-to-many` means one `Object` can relate to one or more other `Object`s as `parent` to many `children`.
-	`many-to-many` means many `Objects` can relate to many other `Objects`.
-	`uni-directional` means one `Object` is a container of another `Object` by it's relation as `parent` to `child` (`one-to-one`, `one-to-many`).
-	`bi-directional` means related `Object`s are `sibling`s of each other (`many-to-many`).

####Meaningful Relationship Types

-	`belongs-to` is a `one-to-one` relationship meaning that one `Object` is a child of another `Object`.
-	`has-one` is a `one-to-one` relationship and is an opposite side of the `belongs-to` relationship type.
-	`has-many` is a `one-to-many` relationship and is also an opposite side of the `belongs-to` relationship type.
-	`has-one-through` is a more complex `one-to-one` relationship type. It requires another relationship already set up that acts as a reference to filter this relationship.
-	`has-many-through` is a more complex `one-to-many` relationship type. It requires another relationship already set up that acts as a reference to filter this relationship.
-	`has-many-and-belongs-to-many` is a `many-to-many` relationship type and means that one `Object` can relate to many others, and have others relate to it separately.
