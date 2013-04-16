# Undocumented Hunspell Constraints

## Combining Prefixes and Suffixes
1. If a single suffix and a single prefix are combined, they can be combined in any order.
2. The affixation path may not bounce back and forth across the root word. That is to say, the following to affixation paths are invalid:
    1. WORD -> PREFIX -> SUFFIX -> PREFIX
    2. WORD -> SUFFIX -> PREFIX -> SUFFIX
3. As long as [`<needAffix...>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#needaffix-flagflag) and/or [`<circumfix.../>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#circumfix-flagflag) flags are not involved, two prefixes and one suffix, or two suffixes and one prefix, can be combined in any order, except for that in 2 above.
4. When starting with a prefix rule and crossing over to two suffix rules, or starting with a prefix rule and crossing over to two suffix rules, all of the rules must bear the `cross="true"` attribute.

### Summary of Valid Affixation Paths for Complex Suffixes
1. WORD -> PREFIX
2. WORD -> SUFFIX
3. WORD -> PREFIX -> SUFFIX
4. WORD -> SUFFIX -> PREFIX
5. WORD -> INNER-SUFFIX -> OUTER-SUFFIX -> PREFIX
6. WORD -> PREFIX -> INNER-SUFFIX -> OUTER-SUFFIX

### Summary of Valid Affixation Paths for Complex Prefixes
1. WORD -> PREFIX
2. WORD -> SUFFIX
3. WORD -> PREFIX -> SUFFIX
4. WORD -> SUFFIX -> PREFIX
5. WORD -> INNER-PREFIX -> OUTER-PREFIX -> SUFFIX
6. WORD -> SUFFIX -> INNER-PREFIX -> OUTER-PREFIX


## Combining Prefixes and Suffixes while using the [`<needAffix...>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#needaffix-flagflag) flag
1. If you want to apply three levels of [`<needAffix...>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#needaffix-flagflag) flags, there are only two valid paths:
    1. WORD -> INNER-SUFFIX -> OUTER-SUFFIX -> PREFIX
    2. WORD -> INNER-PREFIX -> OUTER-PREFIX -> SUFFIX (when using the [`<complexPrefixes/>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#complexprefixes) setting.)


## Use of the Circumfix Flag
1. The circumfix flag can be used with a prefix followed by a suffix, or with a suffix followed by a prefix.
2. Any use of additional suffixes or prefixes is invalid.
3. Any combination with the `<needAffix...>` flag is invalid.