# Undocumented Hunspell Constraints

## Combining Prefixes and Suffixes
1. If a single suffix and a single prefix are combined, they can be combined in any order.
2. Two prefixes and one suffix, or two suffixes and one prefix, can be combined in any order, as long as NEEDAFFIX and/or CIRCUMFIX flags are not involved.


## Combining Prefixes and Suffixes while using the NEEDAFFIX flag
1. If you want to apply three levels of NEEDAFFIX flags, there are only two valid paths:
```WORD -> INNER-PREFIX -> OUTER-PREFIX -> SUFFIX
WORD -> INNER-SUFFIX -> OUTER-SUFFIX -> PREFIX```
