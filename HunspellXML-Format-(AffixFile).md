[HunspellXML Format](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format) &gt;
AffixFile

***

# `<affixFile>...</affixFile>` **(required)**
The `<affixFile>` element corresponds to the Hunspell .aff file. It contains information about:
* [`<settings>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29) _required_ - general settings
* [`<affixes>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Affixes%29) _optional_ - affix rules (e.g. for noun and verb morphology)
* [`<compounds>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Compounds%29) _optional_ - compound word formation rules
* [`<suggestions>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Suggestions%29) _optional_ - information to help the spell checker make suggestions for a misspelled word
* [`<convert>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Convert%29) _optional_ - data input and output conversions

```
<affixFile>
	<affixes> ... </affixes>
	<comment>[text]</comment>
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

# `<comment>[text]</comment>`
Comments inside the `<comment>[text]</comment>` element can be placed anywhere _directly_ inside any of these elements:
* `<metadata>...</metadata>`
* `<customAttributes>...</customAttributes>`
* `<affixFile>...</affixFile>`
* `<compounds>...</compounds>`
* `<convert>...</convert>` (only right before the first `<input .../>` element and before the first `<output .../>` element)
* `<settings>...</settings>`
* `<suggestions>..</suggestions>`

The text inside the comment tags will be output into the dictionary .aff file at the place it occurs in the HunspellXML file, preceded by the # comment character.

# `<!-- Standard XML Comments -->`
Standard XML comments can go anywhere that XML allows. So you 