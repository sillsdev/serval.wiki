When a language tag is used in Serval for an engine or a corpus, it attempts to resolve to a fully compliant code of the form: {[ISO 639-3 Code](https://iso639-3.sil.org/code_tables/639/data)}_{[ISO 15924 code](https://en.wikipedia.org/wiki/ISO_15924)} so to have the optimal chance of matching a [FLORES-200 code](https://github.com/facebookresearch/flores/blob/main/nllb_seed/README.md) that NLLB-200 uses.
1) If the language tag is not a compliant [IETF language tag](https://en.wikipedia.org/wiki/IETF_language_tag), that is of the form {language code}_{script_code(optional)}, use as-is and don't try to map it to the FLORES-200 codes.
2) Parse out the language and script codes from the language tag
3) Attempt to map the language short name to a ISO 639-3 code in this order:
    1) Using the following mapping for some unique language codes
        * ar -> arb
        * ms -> zsm
        * lv -> lvs
        * ne -> npi
        * sw -> swh
        * cmn -> zh
    2) Using the mapping as determined by FieldWorks experience and recorded in SIL WritingSystems](https://github.com/sillsdev/libpalaso/blob/master/SIL.WritingSystems/Resources/TwoToThreeCodes.txt).
    3) If it is already a ISO 639-3 code, it will just work
4) Try to find the proper script as represented by a ISO 15924 code.
    1) if the script is specified use that
    2) If the script (or the back-mapping from FieldWorks experience above) is in [langtags.json](https://raw.githubusercontent.com/sillsdev/libpalaso/master/SIL.WritingSystems/Resources/langtags.json) by mapping from `tag` to `script`, use it.
    3) If there is no default or specified script, just use the original language tag entirely
5) Create the combined language tag: {ISO 639-3 Code}_{ISO 15924 code}.