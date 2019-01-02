# Active requirements

## Library configuration

1.  The structure of the library is configurable
    * in AMP-322
2.  A library's configuration consists of "library nodes"
    * in AMP-322
3.  A node must have a name
    * in AMP-322
4.  A node must have a condition under which tags can match it
    * in AMP-322
5.  A node's match condition is not case-sensitive
    * in AMP-322
6.  A node may have children
    * The children of a node are library nodes
    * in AMP-322
7.  The library should by default have nodes for the traditional tags artist
    -> album -> title
    * in AMP-322

### Node types

8.  A node can match according to a tag's key
    * eg, if the configuration has a condition "key = artist" and the track
      has a tag "artist = The Beatles", then that tag matches
    * in AMP-322

## Library contents

1.  A library item must have a name
    * in AMP-322
2.  An item usually has children
    * in AMP-322
3.  The children of an item are library items
    * in AMP-322
4.  If a item has children, then it must have a link to a tag
    * in AMP-322
5.  If a item has no children, then it must have a link to a track
    * it is called a "track node"
    * in AMP-322
6.  An item with children must have a name
    * in AMP-322

### Library generation

7.  A track is added to the library if it has tags that match all of any path
    through the tree of library nodes.
8.  When a track is added to the library, library items are created for each of
    its tags that don't have an appropriate item.

# Planned requirements

## Library configuration

### Node types

9.  A node can match the first tag matching an ordered list of keys
    * eg, if the configuration has a condition "key = [albumartist, artist]"
      and the track has a tag "albumartist = The Beatles", then that tag
      matches; if it doesn't, bt has a tag "artist = The Beatles", then that
      tag matches
10. A node can match a tag's key and a set of values
    * eg, a condition "key = genre; value = [pop, rock]" matches a tag "genre
      = Rock" but not a tag "genre = Dance"
11. A node can match a tag's key and the inversion of a set of values
    * eg, a condition "key = genre; value != [pop, rock]" matches a tag "genre
      = Dance" but not a tag "genre = Rock"

## Library presentation

1.  The library activity MUST show a "library item"
    * the item being shown is called the "current" item
    * the current item is implicitly a tag item, per Navigation.10
2.  The names of the children of the current item are displayed in a list in
    the activity
3.  The title of the current item is the title of the activity

### Playing

4.  The current item must have a button to "play" it
6.  Playing a track item must play only its track
7.  Playing a item with children is playing all the track items in its
    descendants

### Navigation

9.  The children of the current item must be selectable
10. Selecting a track item is playing it
11. Selecting a item with children is making it the current item