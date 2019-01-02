Library design
==============

## Database

[[/technical-documentation/library/design/images/Library-DB-ER.png]]
[[/technical-documentation/library/design/images/Library-DB-Schema.png]]

### Sample queries

1. Get the root node (provides the initial title for the library activity)

        select *
        from LibraryNode
        where parentId is null;

1. Get the contents of the root node (provides the initial contents for the library activity)

        select LibraryItem.*
        from LibraryItem
        inner join LibraryNode on (LibraryItem.nodeId == LibraryNode._ID)
        where LibraryNode._ID = <ID of result from 1.>;

1. Get the next-level node after selecting a LibraryItem

        select *
        from LibraryNode
        where parentId = <ID of selected item>;

1. Get the next-level contents after selecting a LibraryItem

        select LibraryItem.*
        from LibraryItem
        inner join LibraryNode on (LibraryItem.nodeId == LibraryNode._ID)
        where LibraryNode._ID = <ID of result from 3.>
        and parentId = <ID of selected item>;

    These contents might be displayed differently if the ContentType of the
    result from 3. is "Track"

### Performance concerns

The existing design has a fair number of foreign keys (one column of one table *isn't* a key of some kind), and a correspondingly high number of table joins. These joins will probably perform better than in the old implementation that only used the metadata tables, but...

If there are problems, there are a number of denormalizations I can perform:

* Identify a LibraryNode's contentType *only* by ID, without joining to LibraryContentType. Or, remove LibraryContentType completely and use only an enum.
* Add a column "text" to LibraryNode, showing the value of the linked tag. This is displayed as (or in?) the library activity's title.
* Add a column "text" to LibraryItem. For tag items, this is the tag's value; for track items, this is the value of the "title" tag. In either case, this is the text that will be displayed in the list in the library activity.
* Add a column "titleText" to LibraryItem. This is the same as LibraryNode.text, described just above.