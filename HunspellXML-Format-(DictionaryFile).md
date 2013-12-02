<img src="https://hunspellxml.googlecode.com/files/HX.png" width="64" height="64" title="HunspellXML" alt="HunspellXML">&nbsp;&nbsp;
[HunspellXML Format](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format) &gt;
DictionaryFile

***

# `<dictionaryFile>...</dictionaryFile>`
The `<dictionaryFile>...</dictionayFile>` element contains lists of words with their affixation rules and/or links to files that contain lists of words with their affixation rules. The data from files and from the `<words>...</words>` elements combine to build the Hunspell .dic file.

# `<words>...</words>`
The `<words>...</words>` element contain a list of words in the language. The list is in plain text in Hunspell's .dic file format. The list contains one word per line.

1. the dictionary word (required)
2. a slash / followed by a list of affixation rule flags (optional)
   * Two letter flags are placed right next to each other, e.g. NA, SU, SF, IS, IF becomes NASUSFISIF
   * One letter flags are placed right next to each other, e.g. N, U, F, S, I becomes NUFSI
   * Numeric flags are separated by commas, e.g. 93,12,9
3. a tab followed by a list of morpheme rules (optional)

## Slashes in Words
> Note: If you need to put a slash / in a word (such as "either/or"), escape it using a backslash.
```
<words>
either\/or
</words>
```
> You need to specify that "/" is a word character too.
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