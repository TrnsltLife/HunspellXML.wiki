# `<affixFile>...</affixFile>` **(required)**
The `<affixFile>` element corresponds to the Hunspell .aff file. It contains information about:
* `<settings>` **(required)** - general settings
* `<affixes>` **(optional)** - affix rules (e.g. for noun and verb morphology)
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

## `<settings>...</settings>`
The settings element contains general settings that affect the Hunspell dictionary. `<languageCode>`, `<characterSet>` and `<flagType>` are required in HunspellXML.

```
<settings>
	<languageCode>xxx_XX</languageCode>
	<characterSet>UTF-8</characterSet>
	<flagType>long</flagType>
	<wordChars>- ' _</wordChars>
	<ignore>- ' _</ignore>
	<circumfix flag="CF"/>
	<forbiddenWord flag="FW"/>
	<keepCase flag="KC"/>
	<needAffix flag="NA"/>
	<substandard flag="ss"/>
	<checkSharpS flag="SS"/>
	<complexPrefixes/>
	<fullStrip/>
</settings>
```