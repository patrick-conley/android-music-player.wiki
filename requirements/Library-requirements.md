# Library configuration

1.  The structure of the library is configurable
2.  A library's configuration consists of "configuration nodes"
3.  A node must have a name
4.  A node must have a condition under which a track's tags can match it
5.  A node's match condition is not case-sensitive
6.  A node may have children
    * The children of a node are configuration nodes
7.  The library should by default have nodes for the traditional tags artist
    -> album -> title

## Node types

8.  A node can match according to a tag's key
    * eg, if the configuration has a condition "key = artist" and the track
      has a tag "artist = The Beatles", then that tag matches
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

# Library contents

1.  A library node must have a name
2.  A node usually has children
3.  The children of a node are library nodes
4.  If a node has no children, then it must have a link to a track
    * it is called a "track node"
5.  If a node has children, then it usually has a link to a tag
6.  A node with children must have a title
7.  A configuration node can be attached to a library node

## Library generation

8.  A new library node is created out of a track/tags if a tag matches all the
    configuration nodes attached the current library node and its ancestors

# Library presentation

1.  The library activity MUST show a "library node"
    * the node being shown is called the "current" node
2.  The names of the children of the current node are displayed in a list in
    the activity
3.  The title of the current node is the title of the activity

## Playing

6.  A node must have a button to "play" it
7.  Playing a track node must play only its track
8.  Playing a node with children is playing all the track nodes in its
    descendants

## Navigation

9.  The children of the current node must be selectable
10. Selecting a track node is playing it
11. Selecting a node with children IS making it the current node
