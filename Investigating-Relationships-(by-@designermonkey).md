Over the last few months I have been investigating how relationships between sections and entries have been an are being handled in Symphony. This is all a precursor to how we need to handle relationships in the future.

After a discussion with Brendan (@brendo) about relationships, he said that he didn't understand why there was so much concern, as it works as expected. This puzzled me a little and set me on this road to try and understand why that was the case, why people were concerned and what the situation actually was.

Firstly, here's a little information about how a relational database works, using an article and comments scenario which many of us would create (for those of us who don't know)…

In a relational database, an article would be a 'parent' to comments, being 'children'. To make this relationship, the comment would need an ID of it's parent.

This type of relationship is called a one-to-one relationship, and when there are many comments, it would be a one-to-many relationship.

Now lets look into the past at how relationships used to be.

*Whooosh!* (time machine noises and crazy visual wibblyness).

##The Old Section Link Field

In Symphony 2 there was the Section Link field. This field allowed a developer to build relationships between sections.

The field would be added to what would be considered a child-section, and linked to one or many parent-sections.

###Section Links Scenario

With this field, we will build an Articles and Comments structure.

The developer would create the Articles section, with the Section Links in the Comments section, pointing to the Articles. This creates the relationships that Articles can have multiple Comments.

>**Note:** This is the correct way of handling one-to-one and one-to-many relationships in the context of a relational database, which is what Symphony is at it's core.

An author can now create an Article, and from the index view, create a Comment for that Article. If an author tries to directly create a Comment or Note, they will find that the 'Create New' button has disappeared.

###Findings from the Section Links Scenario

The Section Link was intrinsically linked to the core, as there was JavaScript involvement in how the field operated and affected the index views of sections. It also appears that using the Section Link field is quite limited, as an author can't create a Comment separately of an Article, and attach that Comment manually.

Although using the correct way to maintain relationships, the Section Link field was deprecated and removed from Symphony in favour of the SelectBox Link field. The way the Section Link used the index table in the publish area was also added to the core.

---

Now we can move forward to the future and look at the Selectbox Link field and how it implements relationships.

(no whooshes this time, unless you've wet yourself. In that case, go clean yourself off.)

##The Selectbox Link Field and it's Future

The Selectbox Link field became the defacto way of linking sections together, and is the big brother to the Section Link field. However, developers started to use it differently from it's intended use due to misunderstanding the nature of relational systems, which led to new relating fields springing up based on this incorrect usage, and a proliferated way of working that is the reverse of how entries and sections should relate to each other in Symphony. I can hear people already disagreeing with this comment, and so I will explain it in more detail.

The Selectbox Link field's intended usage is to be the child to parent link as described earlier, not the other way around, although in some edge case scenarios, it could be used that way. When used as intended, the core allows us to see these links in the index table view of the publish page. This workflow is very similar to how the Section Link used to work, however entries can be created in the child section and linked to the parent manually, without having to go via the parent section's index view, which releases the previous constraints on entry creation.

This 'freeing up' however, has had a detrimental effect on how developers have come to understand the workflow in Symphony, and this effect hasn't been helped by the severe lack of documentation on this workflow. This intended workflow is correct from a technical perspective, and we have a basic UI workflow to manage these relationships (being the index table view, inherited from the Section Link field), however the UI workflow isn't very intuitive, sufficient for ease of use, or user friendly, as has become apparent by how all of these newer relating fields have been designed and developed, and by how discussions have gone with many Symphony developers. We have to remember that because core level developers can understand relational logic, doesn't mean that the audience that Symphony is aimed at will also understand it; Our workflow is therefore broken.

During discussion about this, Nils Hoerrmann (@nilshoerrmann) recently said to me that:

>"From a UI and user point of view, this [parent containing relationships] is the most logical behaviour: I don't attach an article to my comment, I add my comment to an article"

He is right about this from a UI perspective, which shows where the UI workflow is failing developers and authors. It is perceived that the relationship logic should be from the parent to it's children, and not from the child to the parent, when in fact we are doing the opposite from a relational perspective, where the logic dictates that the child relate to it's parent. What we need is a method of visualising and managing the children from within the parent, like how the Subsection Manager and Selectbox Link Field Plus have implemented, albeit using the correct Symphony workflow of having the relation within the child section. This will satisfy both aspects of the relational logic, and the UI logic. 

To achieve this, we will still require the Selectbox Link to be in the child section, but a reference UI will be required in the parent section for each child section to display the entries from the child section, and also offer calls to action for creating, editing and deleting child entries. We should not be allowing detachment of entries as this would leave orphaned entries in the child sections, but that is just my opinion.

##Ideas For the Future

I have made progress on this by starting the development of a field type that interogates the sections association table to find relations of the section in which the field is being added. This field stores no data of it's own and adds the ability to use different 'views' to visualise the related entries. I'm not sure how long it will take to complete, or if it isn't just adding to the problem, but I do believe that it facilitates a more accurate workflow from a UI perspective for authors in Symphony.

However, I don't think this is a long term solution to our problem, although it will help facilitate a more user friendly UI for managing child related entries, it is still a problem that needs addressing at the core level.

Many Symphony users will have read the shambles of notes that I posted to the github wiki about this problem, and while still not in a great coherant state, they do start to address a core need to handle relationships better than we currently do. I am at an impasse when it comes to how we should move forward as I can see the benefits of leaving the core alone, apart from moving some more functionality from relating fields into the Section and SectionManager classes, but I can also see the benefit of adding specific Relationship and RelationshipManager classes into the core. The latter would be some serious work, as we would need to re-evaluate Fields and Sections to allow Relationships into the schema also… But I get too technical again here. This discussion needs to continue with minds more technical than mine.

For now, I hope this explanation sheds some light on why Symphony relates entries the way it does, and how developers and authors should be using Symphony to relate thier entries together. As for my 'Selectbox Reference Field', I hope to release a beta very soon, and allow some of our better known relation-field developers to create some views for it.