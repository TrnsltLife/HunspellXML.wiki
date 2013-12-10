UNDER CONSTRUCTION

# Getting Started Tutorial
This tutorial will try to get you off to a good start learning HunspellXML. It's not going to cover every aspect of HunspellXML, but it should teach you enough to get started. If you are willing to experiment, you should be able to figure the rest out as you go along by consulting the rest of the wiki.

## Getting Started
* Download the [latest version](https://code.google.com/p/hunspellxml/downloads/list) (Google Code) of [HunspellXML Converter](https://github.com/TrnsltLife/HunspellXMLConverter).
* Unzip the contents.
* Run the HunspellXML-Converter-[version].jar file. (You need to have Java installed. If you don't, download it from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html) and install it first.)


## Minimal HunspellXML File
* Create a new file called "HunspellXML-Minimal.xml".
* Open it with a simple text editor such as [Notepad++](http://notepad-plus-plus.org/).
* For this file, you'll want to save it as UTF-8 encoded. In Notepad++, you do this through the Encoding->Convert to UTF-8 without BOM menu item.
* Copy and paste the following HunspellXML definition into your file and save it.s

This is the minimal valid HunspellXML file. If you leave any of these elements out, the file won't validate. 
```
<hunspell>
	<affixFile>
		<settings>
			<languageCode>ebo_CG</languageCode>
			<characterSet>UTF-8</characterSet>
			<flagType>long</flagType>
		</settings>
	</affixFile>
	

	<dictionaryFile>
	</dictionaryFile>
</hunspell>
```

* You should change the language and country code values in `<languageCode>...</languageCode>` to match your language and country.
* You can change the value in `<characterSet>...</characterSet>` but "UTF-8" is the recommended value. (See info about [`<characterSet>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#charactersetoptioncharacterset-required).)
* You can change the value in `<flagType>...</flagType>` but "long" is the recommended value. (See [`<flagType>`](https://github.com/TrnsltLife/HunspellXML/wiki/HunspellXML-Format-%28Settings%29#flagtypeoptionflagtype-required).)