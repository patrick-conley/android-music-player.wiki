In most music players, if an entry has multiple values than only the first is
retained. I'll only mention players which are an exception to this behaviour.

[Quod Libet](https://code.google.com/p/quodlibet/)
------------

Helpfully (/s), Quod Libet stores its library as a serialized list of
hashes. Entries with multiple values are stored in multiple lines
(\n-separated) in a single hash value. ID3 tags are converted to long form
(ie., "artist", not TPE1) in the library

[Rhythmbox](https://wiki.gnome.org/Apps/Rhythmbox)
-----------

Tracks are stored as a list of &lt;entry&gt; items in an XML file. The entries
contain the recognized tags: &lt;title&gt;, etc.

[gmusicbrowser](http://gmusicbrowser.org)
---------------

Stored in plain text in its rc file in a tab-delimited table (undefined tags
are set to 0). Entries with multiple values are separated by \x00.

[Banshee](http://banshee.fm)
---------

Stored in an SQLite DB. Important tables are CoreTracks (title, disc #, genre,
composer, conductor, grouping, FK artist, FK album), CoreArtists (name),
CoreAlbums (artist (albumartist?), title, year, FK artist). Each of these
tables has a 'rating' column, which is interesting.

[Clementine](https://www.clementine-player.org/)
------------

Stored in an SQLite DB. It uses a different table for each source (Ubuntu One,
Dropbox, Spotify, etc.). The table for local songs has columns title, album,
artist, disc, etc., with indexes on title, album, and artist.

[Audacious](http://audacious-media-player.org/)
-----------

Stored in a plain text file. Each tag is on a separate line as a key-value
pair; tracks appear to be delimited by the 'uri' line.

[Guayadeque](http://guayadeque.org/)
------------

Stored in an SQLite DB. Uses a single table of songs, with the typical
columns, and an separate index for almost every column.

[iTunes](http://www.apple.com/ca/itunes/)
--------

Stored in a proprietary binary format. It appears that each track's metadata
is stored as a chunk with several defined tags (title, album, artist,
composer, genre, string). This data corresponds to versions 1.12 to 3.0,
however.
[source](http://search.cpan.org/~bdfoy/Mac-iTunes/doc/file_format.pod)

[Turtle Player](http://www.turtle-player.co.uk/)
---------------

Stored in SQLite, with title, track #, artist, album, genre in one table,
indexed on everything but genre.

Amarok and Exaile
-----------------

IT was too much work to read their libraries. Amarok uses mySQL; Exaile uses BDB.
