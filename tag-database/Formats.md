[ID3v2](http://id3.org/id3v2.3.0)
-------

- ID3 tags (called "frames") are key-value pairs.
- Keys are four letter codes (eg., TIT2 is "title", TALB is "album", TPE1 is
  "lead performer/orchestra/soloists": effectively "artist"). I assume that
  for the most part only the 'T'-series frame IDs are relevant metadata.
- There are about 40 'T'-series frame IDs.
- Each frame must have a unique ID.
- A tag has at least one frame, at least one byte long. There are lots of
  frames that don't contain information I care about, however (eg. event
  timing codes, ETCO), so this doesn't guarantee any database rows exist.
- frame contents may be encoded in ISO-8859-1 or Unicode. Occasionally
  Shift-JIS, but ignore that…
- In v2.4, a text frame may have multiple, null-separated values (a 'null' value
  is encoding-dependent: \0 in ISO-8859-1; \0\0 in Unicodes); in v2.3, some
  fields may have multiple values separated by a '/'.
- refer to the documentation, especially [ID3v2.4 Native
  Frames](http://id3.org/id3v2.4.0-frames) for details on what each frame ID
  means. Be sure to include deprecated/replaced frames from
  [ID3v2.3](http://id3.org/id3v2.4.0-changes).

[Vorbis Comments](http://xiph.org/vorbis/doc/v-comment.html)
-----------------

- Vorbis tags ("comments") are key-value pairs.
- Field names are case-insensitive (usually stored as upper-case), containing 0x20
  through 0x7D, excluding 0x3D ('=').
- Values are UTF-8 encoded.
- Non-standard field names are permitted; a field may occur more than once.
- A comment need not contain any tags.
- The spec has a list of minimally-recommended fields; [the community has a
  more complete
  list](http://age.hobba.nl/audio/mirroredpages/ogg-tagging.html), which is
  interesting though likely not relevant to me (as compliant Ogg files may
  contain non-recommended tags). It does have a potentially useful suggestion
  regarding singleton tags (tags which are only expected to appear once, like
  "ALBUM"): if there is only space to display one instance of the tag, display
  the last one.
