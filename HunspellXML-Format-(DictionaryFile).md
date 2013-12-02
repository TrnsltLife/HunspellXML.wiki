<img src="https://hunspellxml.googlecode.com/files/HX.png" width="64" height="64" title="HunspellXML" alt="HunspellXML">&nbsp;&nbsp;
[HunspellXML Format](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format) &gt;
DictionaryFile

***

UNDER CONSTRUCTION

# `<dictionaryFile>...</dictionaryFile>`
The `<dictionaryFile>...</dictionayFile>` element contains lists of words with their affixation rules and/or links to files that contain lists of words with their affixation rules. The data from files and from the `<words>...</words>` elements combine to build the Hunspell .dic file.

# `<words>...</words>`
The `<words>...</words>` element contain a list of words in the language. The list is in plain text in Hunspell's .dic file format. The list contains one word per line. Each line consists of:

1. `[word]` the dictionary word (required)
2. `/[affixation-flags]` a slash / followed by a list of affixation rule flags (optional)
   * Two letter flags are placed right next to each other, e.g. NA, SU, SF, IS, IF becomes NASUSFISIF
   * One letter flags are placed right next to each other, e.g. N, U, F, S, I becomes NUFSI
   * Numeric flags are separated by commas, e.g. 93,12,9
3. `[tab][morpheme-codes]` a tab followed by a list of morpheme information (optional)
   * Morphological description fields should consist of a two-letter code followed by a colon : followed by a text label.
   * Multiple morphological description fields may be used. They are separated from each other by spaces.
   * Morphological information is used for parsing and is not needed for spell checking.
   * The morphological field codes that Hunspell defines are:
      * ph: Phonetic
      * st: Stem
      * al: Allomorph(s)
      * is: Inflectional suffix(es)
      * ts: Terminal suffix(es)
      * sp: Surface prefix
      * pa: Parts of the compound words
      * dp: Derivational prefix
      * ip: Inflectional prefix
      * tp: Terminal prefix

For example:
```
<words>
moose
fish
cat/s
dog/s
foot	is:singular
feet	st:foot is:plural
mice	st:mouse is:plural
sing/S	po:verb is:present al:sang al:sung
sang	st:sing
sung	st:sing
</words>
```

In the list above, "moose" and "fish" are dictionary entries with no affixation rules or morphology. "Cat" and "dog" have a single affix rule "s". "Foot", "feet", "mice", "sang", and "sung" all have morphology fields but no affixation rules. "Sing" has an affixation rule "S" and morphology fields.

## Slashes in Words
If you need to put a slash / in a word (such as "either/or"), escape it using a backslash.
```
<words>
either\/or
</words>
```
You'll also need to specify that "/" is a word character too.
```
<affixFile>
...
<settings>
<wordChars>- ' /</wordChars> 
...
</settings>
...
</affixFile>
```