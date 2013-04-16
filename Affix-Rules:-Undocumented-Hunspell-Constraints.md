# Undocumented Hunspell Constraints

## Combining Prefixes and Suffixes
1. If a single suffix and a single prefix are combined, they can be combined in any order.
2. Two prefixes and one suffix, or two suffixes and one prefix, can be combined in any order, as long as [`<needAffix...>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#needaffix-flagflag) and/or [`<circumfix.../>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#circumfix-flagflag) flags are not involved.


## Combining Prefixes and Suffixes while using the [`<needAffix...>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#needaffix-flagflag) flag
1. If you want to apply three levels of [`<needAffix...>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#needaffix-flagflag) flags, there are only two valid paths:
    1. WORD -> INNER-SUFFIX -> OUTER-SUFFIX -> PREFIX
    2. WORD -> INNER-PREFIX -> OUTER-PREFIX -> SUFFIX (Using the [`<complexPrefixes/>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#complexprefixes) setting.)

## Use of the Circumfix Flag
1. The circumfix flag can be used with a prefix followed by a suffix, or with a suffix followed by a prefix.
2. Any use of additional suffixes or prefixes is invalid.
3. Any combination with the `<needAffix...>` flag is invalid.