# `<affixFile>...</affixFile>` **(required)**
The `<affixFile>` element corresponds to the Hunspell .aff file. It contains information about:
* `<settings>` **(required)** - general settings
* [`<affixes>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-(Affixes)) **(optional)** - affix rules (e.g. for noun and verb morphology)
* `<compounds>` **(optional)** - compound word formation rules
* `<suggestions>` **(optional)** - information to help the spell checker make suggestions for a misspelled word
* `<convert>` **(optional)** - data input and output conversions

```
...
<affixFile>
	<settings> ... </settings>
	<convert> ... </convert>
	<suggestions> ... </suggestions>
	<compounds> ... </compounds>
	<affixes> ... </affixes>
</affixFile>
...
```