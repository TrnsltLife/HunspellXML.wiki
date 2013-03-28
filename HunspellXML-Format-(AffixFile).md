[HunspellXML Format](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format) &gt;
AffixFile

***

# `<affixFile>...</affixFile>` **(required)**
The `<affixFile>` element corresponds to the Hunspell .aff file. It contains information about:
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

# See the following sections:
* [Affixes](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Affixes%29)
* [Compounds](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Compounds%29)
* [Convert](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Convert%29)
* [Settings](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29)
* [Suggestions](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Suggestions%29)
