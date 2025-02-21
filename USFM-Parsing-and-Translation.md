Serval seeks to mirror how Paratext parses USFM files, both by providing support for USFM as per the [documentation](https://ubsicap.github.io/usfm/) as well as seeking to be accommodating to some non-standard usages.

## USFM Automatically Assigned Unique Identifiers
* Unique Identifiers are generated to reference a specific text segment in a scripture text and act as a primary anchor point.
* The reference is serialized in the following format: `[verse reference]/[path element 1]/[path element 2]/...`. 
* Verse references follow the standard USFM identification and naming
* Non-verse paths are identified by `[localized instance #]:[USFM tag]`
  * For example, the reference for the section header that occurs directly after MAT 1:1 would be represented as `MAT 1:1/1:s`.
* Positions are 1-based (the position 0 is used when a position is not specified or unknown).
* Some non-verse text segments can be nested in another element.
  * For example, a table cell might be represented as `MAT 1:1/1:tr/1:tc1`.
* Introductory material that occurs at the beginning of a book before the first verse is referenced by the `1:0` verse reference.

## Catagorization of USFM markers
The USFM standard has multiple types of markers including: paragraph, character and note (among others).  These marker types do not always map to intended usage, especially when looking at translations.  This is how Serval (and the underlying machine library) interprets these markers:
* ID, Chapter, Verse
  * Examples: \id \c \v
  * These markers signify the change of a VerseRef, the basic biblical structure.  They form the frame that all other markers sit within. 
* Non-Verse
  * Examples: \s1, \mt2, \p, etc.
  * These are section headers, introductory material, etc.  They often sit outside of verses and are each translated separately.  The paragraph marker, if it occurs in a verse, is treated as a paragraph instead of a non-verse marker.
* Reference
  * Examples: \r, \rem
  * These markers are not translated as they will only contain references
* Paragraph
  * Examples: \q1, \q2, \p, 
  * 
* Embed
  * Examples: \f, \fe, \x, \fm
  * 
* EmbedPart
  * Examples: Any marker that begins with a f, x or z.
  * These occur within an Embed and demarcate a new part of the Embed.
* NoteText
  * Examples: \ft
  * This is the only part of an embed that will be translated.  All other EmbedParts (\fr, \xta, etc.) will be passed through.
* Nested
  * Examples: any EmbedPart marker within a NoteText that begins with a "\+", such as \+xt
  * This will be treated as an embed "nested" in an "embed"
* Style
  * Examples: 
  * 

## Translation of Scripture Texts
  When projects are read in, they are put in [original versification](https://github.com/sillsdev/serval/wiki/Versification-in-Serval). The source and target verse ranges are then merged with the other.  All text from the verse ranges (or ranges of segments) are put on the first verse or segment range.
  
## Translation of Non-Scripture Texts
  Non-scripture text within the USFM structure is also translated.  This includes:
* Section Headers (any USFM paragraph type)
* Footnotes, endnotes, etc.
* Tables (USFM cells)
* Note that tables and paragraphs will be stripped out when inside of a verse (segment) or a footnote.  Paragraph and table formatting will otherwise be preserved.