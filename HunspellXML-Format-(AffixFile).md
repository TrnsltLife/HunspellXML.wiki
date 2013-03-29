<img src="https://hunspellxml.googlecode.com/files/HX.png" width="64" height="64" title="HunspellXML" alt="HunspellXML">&nbsp;&nbsp;
[HunspellXML Format](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format) &gt;
AffixFile

***

# `<affixFile>...</affixFile>` _required_
A Hunspell dictionary is valid as long as it has a .dic file giving a list of correctly spelled words. But Hunspell is much more powerful with the addition of the .aff file, which allows you to create rules for adding prefixes and suffixes to words, control what words can form compounds with other words, influence the algorithm that suggests words to the user for incorrect spellings, and so on.

The `<affixFile>` element in HunspellXML corresponds to the Hunspell .aff file. Although an .aff file is not required for Hunspell, HunspellXML requires it so that your assumptions about the character encoding, flag type, and language code are all recorded in the HunspellXML file. The `<affixFile>` element contains sub-elements that allow you to specify information about:

* [`<affixes>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Affixes%29) _optional_ - affix rules (e.g. for noun and verb morphology)
* [`<compounds>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Compounds%29) _optional_ - compound word formation rules
* [`<convert>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Convert%29) _optional_ - data input and output conversions
* [`<settings>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29) _required_ - general settings
* [`<suggestions>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Suggestions%29) _optional_ - information to help the spell checker make suggestions for a misspelled word

```
<affixFile>
	<affixes> ... </affixes>
	<compounds> ... </compounds>
	<convert> ... </convert>
	<settings> ... </settings>
	<suggestions> ... </suggestions>
</affixFile>
```

# See the following sections which detail the sub-elements of `<affixFile>`
* [Affixes](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Affixes%29)
* [Compounds](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Compounds%29)
* [Convert](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Convert%29)
* [Settings](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29)
* [Suggestions](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Suggestions%29)