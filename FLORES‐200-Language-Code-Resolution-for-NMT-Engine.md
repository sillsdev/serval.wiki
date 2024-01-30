The NMT engine in Serval is based on the [NLLB-200 model](https://arxiv.org/abs/2207.04672). In the NLLB model, languages are identified by a [FLORES-200 code](https://github.com/facebookresearch/flores/tree/main/flores200#languages-in-flores-200) of the form `{language}_{script}`, where the `language` is an [ISO 639-3 code](https://en.wikipedia.org/wiki/ISO_639-3) and the `script` is an [ISO 15924 code](https://en.wikipedia.org/wiki/ISO_15924). In order to have the best chance of matching a language code used in NLLB-200, Serval attempts to convert the [IETF language tags](https://en.wikipedia.org/wiki/IETF_language_tag) specified for an engine to a FLORES-200 code.

The language tag is converted to a FLORES-200 code using the following algorithm:
1) Extract the language and script subtags from the language tag.
3) Find the correct ISO 639-3 language code:
    1) If the language subtag is already an ISO 639-3 code, then use as-is.
    2) If the language subtag is a macrolanguage, then convert it to the closest ISO 639-3 code according to the following mapping:
        * `ar` -> `arb`
        * `ms` -> `zsm`
        * `lv` -> `lvs`
        * `ne` -> `npi`
        * `sw` -> `swh`
    3) If the language subtag is `cmn` (Mandarin Chinese), then convert to `zho`.
    4) If the language subtag is an [ISO-639-1 code](https://en.wikipedia.org/wiki/ISO_639-1), then convert it to the corresponding ISO 639-3 code. 
4) Find the correct ISO 15924 script code:
    1) If the script subtag is specified, then use as-is.
    2) Find the default script for a language tag by searching the SLDR [langtags.json](https://ldml.api.sil.org/index.html?query=langtags&ext=json) file. If the language tag or language subtag matches a tag in the `tags` field of a language entry, then use the corresponding `script` field.
    3) If the script is `Kore`, then convert to `Hang`.
4) If an ISO 639-3 code or ISO 15924 code cannot be found, then use the language tag as the FLORES-200 code.
5) Construct the FLORES-200 code from the ISO 639-3 language code and ISO 15924 script code: `{language}_{script}`.