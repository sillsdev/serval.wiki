When a language tag is used in Serval for an engine or a corpus, it attempts to resolve to a [FLORES-200 code](https://github.com/facebookresearch/flores/blob/main/nllb_seed/README.md) that NLLB-200 uses so that the existing language knowledge can be used directly.  However, languages codes are not often written in this way - so there is a tiered conversion process:
1) If the language is an [IETF language tag](https://en.wikipedia.org/wiki/IETF_language_tag) containing both a language and a script subtag, use the code as-is.
2) If the language is in the [IANA Subtag Registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) with both the language and script, use as is.  Else, grab the ....

and convert it to FLORES-200 if found.  Note: If the language code is any of the following, convert it using the mapping below before using the IANA Subtag Registry: 
* ar -> arb
* ms -> zsm
* lv -> lvs
* ne -> npi
* sw -> swh
* cmn -> zh
3) If the language  [SIL.WritingSystems's: langtags.json](https://github.com/sillsdev/libpalaso/blob/master/SIL.WritingSystems/Resources/langtags.json) in the following way:
* 
4) If the language code is in the [FLORES-200 code list](https://github.com/facebookresearch/flores/blob/main/nllb_seed/README.md), it will use it.



        if (!IetfLanguageTag.TryGetParts(languageTag, out string? language, out string? script, out _, out _))
            return languageTag;

        if (!StandardSubtags.RegisteredLanguages.TryGet(language, out LanguageSubtag languageSubtag))
            return languageTag;

        // Normalize to a standard language subtag
        if (StandardLanguages.TryGetValue(language, out string? standardLanguageCode))
            languageSubtag = StandardSubtags.RegisteredLanguages[standardLanguageCode];

        if (script is not null)
            return $"{languageSubtag.Iso3Code}_{script}";

        if (_defaultScripts.TryGetValue(languageTag, out script))
            return $"{languageSubtag.Iso3Code}_{script}";
