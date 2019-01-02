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