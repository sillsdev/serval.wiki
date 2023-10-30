When a `language_tag` is used in Serval for an engine or a corpus, it attempts to resolve to a fully compliant code of the form:
* {[ISO 639-3 Code](https://iso639-3.sil.org/code_tables/639/data)}_{[ISO 15924 code](https://en.wikipedia.org/wiki/ISO_15924)}

so to have the optimal chance of matching a [FLORES-200 code](https://github.com/facebookresearch/flores/blob/main/nllb_seed/README.md) that NLLB-200 uses and therefore take advantage of the model's knowledge of the language.

The proper language code is attempted to be constructed using the following process: 
1) Parse out the language and script codes from the language tag using the form `{language_code}_{script_code(optional)}`.  They conform to a subset of the [IETF language tags](https://en.wikipedia.org/wiki/IETF_language_tag).  If the `language_code` cannot be parsed out, just use the original `language_tag` as used as-is.
2) Attempt to map the `language_code` to a ISO 639-3 code in this order:
    1) Map from left to right for some unique language codes:
        * ar -> arb
        * ms -> zsm
        * lv -> lvs
        * ne -> npi
        * sw -> swh
        * cmn -> zh
    2) Use the 2 letter to 3 letter language code mapping as determined by FieldWorks experience and recorded in [SIL.WritingSystems](https://github.com/sillsdev/libpalaso/blob/master/SIL.WritingSystems/Resources/TwoToThreeCodes.txt).
    3) If it is already a ISO 639-3 code, use as is.
3) Try to find the correct script, that is, the ISO 15924 code.
    1) if the `script_code` is specified use that
    2) If the `language_code` is found in the `tag:` field in [langtags.json](https://raw.githubusercontent.com/sillsdev/libpalaso/master/SIL.WritingSystems/Resources/langtags.json), then use the corresponding `script:`.  Also, check for scripts using the back-mapping from the right to left using [SIL.WritingSystems](https://github.com/sillsdev/libpalaso/blob/master/SIL.WritingSystems/Resources/TwoToThreeCodes.txt) as above.
    3) If there is no default or specified script, just use the original `language_tag`.
4) Use the constructed `language_tag`: {ISO 639-3 Code}_{ISO 15924 code}.