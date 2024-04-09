Serval seeks to mirror how Paratext parses and interprets USFM files, both by providing support for USFM as per the [documentation](https://ubsicap.github.io/usfm/) as well as seeking to be accommodating to some non-standard formats.

## Unique Identifiers in USFM
* A reference to a specific text segment in a scripture text. A verse reference is a the primary anchor point for each text segment. If the text segment is not in a verse, then a path is used to specify the location of the segment within the verse. A path element consists of the position with the parent and a name. The position is 1-based. The position 0 is used when a position is not specified or unknown. The reference is serialized in the following format: "[verse reference]/[path element 1]/[path element 2]/...". 
* A path element is serialized as "[position]:[name]". For example, the reference for the section header that occurs directly after MAT 1:1 would be represented as "MAT 1:1/1:s". 
* Introductory material that occurs at the beginning of a book before the first verse is referenced by the "1:0" verse reference. Some non-verse text segments can be nested in another element.  For example, a table cell might be represented as "MAT 1:1/1:tr/1:tc1".

## Translation of Scripture Texts
  When projects are read in, they are put in [original versification](https://github.com/sillsdev/serval/wiki/Versification-in-Serval). The source and target verse ranges are then merged with the other.  All text from the verse ranges (or ranges of segments) are put on the first verse or segment range.
  
## Translation of Non-Scripture Texts
  Non-scripture text within the USFM structure is also translated.  This includes:
* Section Headers (any USFM paragraph type)
* Footnotes, endnotes, etc.
* Tables (USFM cells)
* Note that tables and paragraphs will be stripped out when inside of a verse (segment) or a footnote.  Paragraph and table formatting will otherwise be preserved.